# MCP 服务器配置

<cite>
**本文引用的文件**
- [mcp_types.rs](file://codex-rs/config/src/mcp_types.rs)
- [config_toml.rs](file://codex-rs/config/src/config_toml.rs)
- [lib.rs](file://codex-rs/codex-mcp/src/lib.rs)
- [model_provider_requirements.rs](file://codex-rs/config/src/model_provider_requirements.rs)
- [config_requirements.rs](file://codex-rs/config/src/config_requirements.rs)
- [config_manager_service.rs](file://codex-rs/app-server/src/config_manager_service.rs)
- [config_manager.rs](file://codex-rs/app-server/src/config_manager.rs)
- [model_catalog.rs](file://codex-rs/app-server/src/model_catalog.rs)
- [config_errors.rs](file://codex-rs/app-server/src/request_processors/config_errors.rs)
- [initialize.rs](file://codex-rs/app-server/tests/suite/v2/initialize.rs)
- [config_rpc.rs](file://codex-rs/app-server/tests/suite/v2/config_rpc.rs)
- [config_model_provider_requirements_tests.rs](file://codex-rs/app-server/tests/suite/v2/config_model_provider_requirements_tests.rs)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与超时](#性能与超时)
8. [调试与故障排查](#调试与故障排查)
9. [结论](#结论)
10. [附录：常见 MCP 服务器配置示例](#附录常见-mcp-服务器配置示例)

## 简介
本文档说明本仓库中 Model Context Protocol 客户端运行时如何发现、配置和连接 MCP 服务器，以及托管 `requirements.toml` 对模型提供方、配置写入与本地会话启动的限制。覆盖的主题包括：
- 协议传输类型：stdio 与 Streamable HTTP；WebSocket 未在公开配置枚举中暴露为独立传输。
- 认证方式：OAuth、ChatGPT 会话、企业令牌交换等。
- 超时设置：启动超时、工具调用超时、可选服务启动宽限。
- 服务器发现与注册：插件声明、Agent Plugins 规范、运行时解析与生效。
- 工具定义、资源访问、消息格式、错误处理。
- 托管推理提供方 allowlist、配置值显式校验与 `allow_local = false` 场景下的初始化拒绝行为。
- 调试与性能监控：合规测试、诊断指标、连接状态、日志提示。

## 项目结构
MCP 相关实现集中在两个位置：
- `codex-rs/config`：集中定义 MCP 配置模型、传输枚举、认证字段、校验与反序列化逻辑，同时保存模型提供方需求（allowlist、精确 pin、managed definition 约束）及 `ConfigRequirementsToml` / `ConfigRequirements` 的读取与导出。
- `codex-rs/codex-mcp`：实现 MCP 运行时、连接管理、RMCP 客户端生命周期、工具目录、权限、沙箱元数据、事件流与绑定接口。
- `codex-rs/app-server`：对外提供配置读写 RPC，负责按托管 requirements 检查可写路径、显式 feature 冲突、provider 选择与线程路由。

```mermaid
graph TB
    Config["配置层<br/>MCP 类型、传输、认证、校验"] --> Runtime["MCP 运行时<br/>连接聚合、工具目录、权限"]
    Runtime --> RMCP["RMCP 客户端生命周期<br/>stdio/HTTP 握手、工具发现"]
    Runtime --> Binding["绑定接口<br/>对外暴露工具、资源、调用"]
    Runtime --> Events["事件与诊断<br/>启动状态、指标、日志"]
    Requirements["托管 requirements.toml<br/>allowed_model_providers / local_allowed / exact provider"] --> WriteValidator["app-server 写校验<br/>显式 feature 与 managed 冲突检查"]
    Requirements --> ThreadRouter["线程路由<br/>check_thread_model_provider / model_catalog"]
```

**图表来源**
- [mcp_types.rs:1-200](file://codex-rs/config/src/mcp_types.rs#L1-L200)
- [model_provider_requirements.rs:1-112](file://codex-rs/config/src/model_provider_requirements.rs#L1-L112)
- [config_manager_service.rs:296-577](file://codex-rs/app-server/src/config_manager_service.rs#L296-L577)
- [config_manager.rs:434-500](file://codex-rs/app-server/src/config_manager.rs#L434-L500)

**章节来源**
- [lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

## 核心组件
- 配置模型：定义 MCP 服务器的传输、认证、启动策略、工具白名单/黑名单、超时、批准策略等。
- 运行时入口：导出 `McpRuntime`、`McpBinding`、工具快照、事件流、OAuth、认证状态、沙箱元数据等。
- 连接管理器：聚合多个 MCP 服务器的连接、启动状态、工具目录缓存、资源列表与通知刷新。
- RMCP 客户端：负责 stdio 或 Streamable HTTP 的握手、初始化、工具发现、分页、重试与断开恢复。
- 绑定层：将运行时的工具目录与连接封装成可被上层采样步骤使用的不可变句柄。
- 托管需求校验：`ConfigRequirementsToml::check_model_provider` 根据 `allowed_model_providers` 决定允许值、默认值与缺失 managed definition 的错误；`validate_feature_requirements_for_config_toml` 仅对被显式写入的 feature 值进行冲突校验。
- app-server 写入口：`apply_edits` → `persist_user_edits` 在持久化前只校验当前请求提交的 `features.*` 显式值与 managed requirement 的冲突，不扫描磁盘上其余相同 feature 键是否存在 stale 值。

**章节来源**
- [lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [model_provider_requirements.rs:1-112](file://codex-rs/config/src/model_provider_requirements.rs#L1-L112)
- [config_manager_service.rs:296-577](file://codex-rs/app-server/src/config_manager_service.rs#L296-L577)
- [config_manager_service.rs:790-830](file://codex-rs/app-server/src/config_manager_service.rs#L790-L830)

## 架构总览
下图展示从用户配置到托管限制再到连接的端到端流程。托管 requirements 会参与读回的有效值、RPC 写校验与已加载线程的 provider 路由检查；当 `allowed_model_providers` 为空时，任何推理提供方均被禁止。

```mermaid
sequenceDiagram
    participant User as "用户配置"
    participant Req as "requirements.toml"
    participant Write as "app-server 写校验"
    participant Runtime as "MCP 运行时"
    participant Manager as "连接管理器"
    participant Catalog as "ModelCatalog"
    participant Server as "MCP 服务器"

    User->>Req: 提供 allowed_model_providers / allow_local
    Req-->>Write: 提供 exact_requirement_for_config_path、feature requirements
    Write->>User: 对显式写入的 feature 执行 managed 冲突校验
    User->>Runtime: 构建有效服务器与启动策略
    Runtime->>Manager: 选择传输并启动握手
    Manager->>Server: 初始化 / listTools / listResources
    Server-->>Manager: 返回能力、工具、资源
    Catalog->>Req: check_thread_model_provider
    Catalog-->>User: 允许路由或拒绝未允许的 provider
```

**图表来源**
- [model_provider_requirements.rs:1-112](file://codex-rs/config/src/model_provider_requirements.rs#L1-L112)
- [config_manager_service.rs:296-577](file://codex-rs/app-server/src/config_manager_service.rs#L296-L577)
- [config_manager.rs:434-500](file://codex-rs/app-server/src/config_manager.rs#L434-L500)
- [model_catalog.rs:1-196](file://codex-rs/app-server/src/model_catalog.rs#L1-L196)

## 详细组件分析

### 配置模型与传输类型
配置模型使用统一的 `McpServerConfig` 表达一个 MCP 服务器。它包含：
- 传输：`Stdio` 或 `StreamableHttp`。
- 认证：`oauth`、`chatgpt`、`ema_auth`。
- 启动策略：是否启用、是否必需、启动就绪模式、启动超时。
- 工具控制：默认审批模式、启用/禁用工具列表、每工具预算。
- OAuth 参数：客户端标识、回调地址、作用域、企业授权发行者等。

```mermaid
classDiagram
    class McpServerConfig {
        +transport
        +auth
        +environment_id
        +enabled
        +required
        +startup_readiness
        +supports_parallel_tool_calls
        +tool_input_schema_max_bytes
        +omit_tools_from
        +startup_timeout_sec
        +tool_timeout_sec
        +default_tools_approval_mode
        +enabled_tools
        +disabled_tools
        +scopes
        +oauth
        +oauth_resource
        +tools
    }

    class McpServerTransportConfig {
        <<enum>>
        +Stdio
        +StreamableHttp
    }

    class McpServerAuth {
        <<enum>>
        +OAuth
        +ChatGpt
        +EmaAuth
    }

    McpServerConfig --> McpServerTransportConfig : "使用"
    McpServerConfig --> McpServerAuth : "使用"
```

**图表来源**
- [mcp_types.rs:200-500](file://codex-rs/config/src/mcp_types.rs#L200-L500)
- [mcp_types.rs:500-720](file://codex-rs/config/src/mcp_types.rs#L500-L720)

#### 传输类型说明
- **stdio**：通过命令、参数、环境变量和工作目录启动本地子进程。适合文件系统、Git、数据库 CLI 等集成。
- **Streamable HTTP**：通过 URL 发起请求，支持 bearer token 环境变量、静态 HTTP 头、从环境变量解析的 HTTP 头、以及本地仅用的动态头部生成器。
- **WebSocket**：当前公开配置中未出现 WebSocket 传输枚举；合规脚本提及“localhost HTTP”，但未在配置模型中将 WebSocket 作为独立传输类型暴露。

**章节来源**
- [mcp_types.rs:500-720](file://codex-rs/config/src/mcp_types.rs#L500-L720)

### 认证方式
配置中的 `auth` 字段决定认证策略：
- `oauth`：使用 MCP OAuth 登录流程，可配置客户端标识、密钥、回调端口、回调 URL、作用域、企业授权发行者等。
- `chatgpt`：优先使用当前 ChatGPT 会话；若不可用，则回退到已存储的 OAuth 凭据。
- `ema_auth`：与企业身份提供商进行令牌交换；不允许普通 OAuth 回退或替代凭据。

此外，HTTP 传输可通过 `bearer_token_env_var` 注入 Bearer Token，或通过 `http_headers`、`env_http_headers`、`http_headers_helper` 传递认证头。

```mermaid
flowchart TD
    Start["解析 McpServerConfig.auth"] --> CheckAuth{"认证类型"}
    CheckAuth -->|oauth| OAuthFlow["执行 MCP OAuth 登录或读取已存储凭据"]
    CheckAuth -->|chatgpt| ChatGptFlow["尝试 ChatGPT 会话，否则回退 OAuth"]
    CheckAuth -->|ema_auth| EmaFlow["企业令牌交换，禁止 OAuth 回退"]
    OAuthFlow --> Ready["完成认证并建立连接"]
    ChatGptFlow --> Ready
    EmaFlow --> Ready
```

**图表来源**
- [mcp_types.rs:200-500](file://codex-rs/config/src/mcp_types.rs#L200-L500)

**章节来源**
- [mcp_types.rs:1-200](file://codex-rs/config/src/mcp_types.rs#L1-L200)
- [mcp_types.rs:200-500](file://codex-rs/config/src/mcp_types.rs#L200-L500)

### 超时与启动策略
- `startup_timeout_sec`：用于启动 MCP 客户端、握手、初始工具发现；默认值为 30 秒。
- `tool_timeout_sec`：每个 MCP 工具调用的超时时间；默认值也为 300 秒。
- `optional_mcp_startup_grace`：运行时对可选 MCP 服务器的共享等待宽限；零表示不共享宽限，按各服务器配置处理。
- `startup_readiness`：
  - `connection`：需要活连接才能视为就绪。
  - `catalog`：允许使用有效缓存的工具目录启动，但实际工具调用仍需连接。

```mermaid
flowchart TD
    Enter["开始启动 MCP 服务器"] --> ReadTimeout["读取 startup_timeout_sec"]
    ReadTimeout --> Default{"是否配置超时？"}
    Default -->|否| UseDefault["使用默认 30 秒"]
    Default -->|是| UseCustom["使用自定义超时"]
    UseDefault --> Handshake["建立传输连接并初始化"]
    UseCustom --> Handshake
    Handshake --> ListTools["列出工具与资源"]
    ListTools --> Success{"成功？"}
    Success -->|是| Publish["发布就绪事件"]
    Success -->|否| Error["记录失败原因并输出提示"]
```

**图表来源**
- [mcp_types.rs:200-500](file://codex-rs/config/src/mcp_types.rs#L200-L500)

**章节来源**
- [mcp_types.rs:200-500](file://codex-rs/config/src/mcp_types.rs#L200-L500)

### 托管推理提供方 Allowlist 与受管 Definition
`requirements.toml` 中的 `allowed_model_providers` 构成受管推理提供方 allowlist，并由 `CodexRequirementsToml::check_model_provider` 统一强制执行：

| 配置情形 | 行为 |
|---|---|
| 未声明 `allowed_model_providers` | 不阻止任何 provider；`default_allowed_model_provider()` 返回 `None`。 |
| `allowed_model_providers` 非空但未指定 `model_provider` | 以列表中第一个 ID 作为无用户选择时的默认值。 |
| 指定 `model_provider = <pin>` | 该 ID 必须位于 allowlist 中，且不是空列表；否则校验失败。 |
| `allowed_model_providers = []` | 所有推理提供方均被拒绝，错误信息提示“no inference provider is permitted”。 |
| 列表中的 ID 不是 `openai`，但 `requirements.toml` 缺少对应 `[model_providers.<id>]` | 拒绝使用并提示需补充受管定义。 |
| `openai` 未被 pin 且出现在 allowlist 中 | gateway 仍可作为 fallback default；云侧可继续设置 `default`。 |

读回时，`ConfigManagerService::config_read_response` 会在 `apply_exact_to_config` 之后把有效 provider 及其受管定义合并进 `response.config.additional.model_providers`；若存在 exact requirement，相关 `origins` 条目会被剔除。`dotted_managed_provider_id_hides_exact_origins` 测试证明命名空间形如 `corp.gateway` 的点号 key 仍能隐藏 exact origins，而 `corp.name` 等普通路径不被隐藏。

线程路由侧，`ConfigManager::check_thread_model_provider` 会重新加载托管 requirements 并调用 `check_model_provider(&current.model_provider_id)`，随后针对 Amazon Bedrock、Bedrock Runtime、GCP 与 OpenAI 应用内置 default；若受管定义或 ChatGPT base URL 发生改变，还会触发新的 provider 合并与路由变更检查。

```mermaid
flowchart TD
    Check["check_model_provider(id)"] --> HasAllowlist{"存在 allowed_model_providers ?"}
    HasAllowlist -->|否| Allow["直接允许"]
    HasAllowlist -->|是| IsEmpty{"列表为空 ?"}
    IsEmpty -->|是| RejectAll["拒绝：不允许任何推理提供方"]
    IsEmpty -->|否| PinOrAllowed{"等于 model_provider<br/>或在 allowlist 中 ?"}
    PinOrAllowed -->|否| RejectNotPermitted["拒绝：'{id}' not permitted by requirements.toml"]
    PinOrAllowed -->|是| IsOpenAI{"is OPENAI_PROVIDER_ID ?"}
    IsOpenAI -->|是| Allow
    IsOpenAI -->|否| HasDefinition{"requirements 含 [model_providers.{id}] ?"}
    HasDefinition -->|是| Allow
    HasDefinition -->|否| RejectMissingDef["拒绝：缺少受管 definition"]
```

**图表来源**
- [model_provider_requirements.rs:1-112](file://codex-rs/config/src/model_provider_requirements.rs#L1-L112)
- [config_manager.rs:434-500](file://codex-rs/app-server/src/config_manager.rs#L434-L500)

**章节来源**
- [config_manager_service.rs:200-296](file://codex-rs/app-server/src/config_manager_service.rs#L200-L296)
- [config_model_provider_requirements_tests.rs:1-277](file://codex-rs/app-server/tests/suite/v2/config_model_provider_requirements_tests.rs#L1-L277)

### 配置写入时对受管 Feature Value 的冲突校验
app-server 写入口 `apply_edits` → `persist_user_edits` 现在遵循更严格的显式校验规则：

- 不再因为磁盘上其他相同 `features.*` 键已被托管需求覆盖而拒绝整个批量写入；只有本次请求显式提交的 feature 值才会接受 managed requirement 检查。
- `written_features` 由解析后的 segments 推导：`features.<name>` 根插入名称，`features` 表格 upsert 展开所有键；顶层布尔字段如果解析为布尔值也会被加入显式集合。
- `validate_feature_requirements_for_config_toml(cfg, explicit_settings, requirements)` 首先解析 runtime auth mode，再调用 `managed_features::validate_explicit_feature_settings_in_config_toml(written_settings, requirements)` 只对提交部分检查冲突，最后再校验完整 candidate 的 normalized features。
- 无论显式特征值是否发生冲突，仍然会继续进行 `credential_provider_edits.validate_remapping`、runtime auth mode normalization 与其他有效性检查。

这意味着管理员可以修改除受管 exact 路径以外的无关字段，即使某些 feature 键在磁盘上仍持有 stale managed value。对于受管 exact 路径本身，`writable_key_path` 依然返回 `configRequirementReadonly`；`profile`、`profiles` 等遗留字段也被明确拒绝。

```mermaid
flowchart TD
    Edit["收到批处理编辑"] --> Parse["解析 segments 与 parsed_value"]
    Parse --> Track["收集 written_features / toggle_fields"]
    Track --> Credential["应用 credential provider edits"]
    Credential --> Split["拆分 hooks.state.trusted_hash"]
    Split --> ValidateCfg["validate_config(candidate)"]
    ValidateCfg --> BuildExplicit["构造仅包含提交字段的 explicit settings"]
    BuildExplicit --> ValidateFeatures["validate_feature_requirements_for_config_toml"]
    ValidateFeatures --> Remap["credential remapping validate"]
    Remap --> Persist["写出 config.toml 并报告 status/version"]
```

**图表来源**
- [config_manager_service.rs:296-577](file://codex-rs/app-server/src/config_manager_service.rs#L296-L577)
- [config_manager_service.rs:790-830](file://codex-rs/app-server/src/config_manager_service.rs#L790-L830)

**章节来源**
- [config_rpc.rs:1-300](file://codex-rs/app-server/tests/suite/v2/config_rpc.rs#L1-L300)

### 拒绝未授权的 Provider 与 Thread 路由
除了配置写校验，线程路由也会持续校验当前 provider 是否符合托管要求。`check_thread_model_provider` 每次通过模型目录、turn、thread start/resume、account 等操作前检查当前线程选定的 `model_provider_id`，并在 provider 定义、ChatGPT routing 发生变化时重新合并 providers。

`ModelCatalog::list_models_from_snapshot` 也会在快照查询时调用同样的校验，保证即使 catalog 处于热缓存状态也不会因一次纯 policy edit 让保留 provider 被悄悄允许。

**章节来源**
- [config_manager.rs:434-500](file://codex-rs/app-server/src/config_manager.rs#L434-L500)
- [model_catalog.rs:160-196](file://codex-rs/app-server/src/model_catalog.rs#L160-L196)
- [config_model_provider_requirements_tests.rs:200-277](file://codex-rs/app-server/tests/suite/v2/config_model_provider_requirements_tests.rs#L200-L277)

### 当 `allow_local = false` 时拒绝会话初始化
`ConfigRequirements::local_allowed` 规定：省略 `allow_local` 默认允许本地；显式设为 `false` 时禁止本地会话启动，`true` 时允许。该值通过 `configRequirements/read` 的 `allowLocal` 字段对外暴露。

当 `allow_local = false` 时，会话初始化被拒绝，错误类型为 `InvalidRequest`，消息为“Local sessions are not allowed on this device.”。测试用例确认了这一拒绝行为适用于常规本地会话启动路径。文档中的约定是：`allow_local = false` 会阻断包括远程 executor 在内的新 session 初始化；仍在运行的已加载 session 可以继续工作，但后续 `thread/start` 与 `thread/resume` 等会话级操作同样受到该要求约束。客户端仍可继续使用 `thread/read` 并配合 `includeTurns: true` 读取已保存历史记录。

```mermaid
flowchart TD
    Init["thread/start 或初始化"] --> CheckLocal{"requirements.allow_local 是否为 false ?"}
    CheckLocal -->|否| Proceed["进入正常会话启动流程"]
    CheckLocal -->|是| Reject["拒绝：'Local sessions are not allowed on this device.'"]
    Existing["已有 loaded session"] --> Continue["现有 session 可继续运行"]
    Continue --> ReadOnly["thread/read + includeTurns=true 可读取历史"]
    Existing --> StopStart{"thread/start 或 thread/resume ?"}
    StopStart -->|是| RequireCheck["再次检查 local_allowed / model provider requirement"]
```

**图表来源**
- [config_requirements.rs:275-290](file://codex-rs/config/src/config_requirements.rs#L275-L290)
- [initialize.rs:1-383](file://codex-rs/app-server/tests/suite/v2/initialize.rs#L1-L383)
- [config_rpc.rs:256-290](file://codex-rs/app-server/tests/suite/v2/config_rpc.rs#L256-L290)

### 服务器发现与注册
Codex 支持多种 MCP 服务器来源：
- 主机配置：`config` 模块解析 TOML/JSON 配置，生成 `McpServerConfig`。
- 插件声明：通用插件 MCP 文件支持两种形状，分别解析为服务器映射。
- Agent Plugins 规范：从 `mcp.json` 读取 `stdio` 与 `streamable-http`，忽略不支持的 SSE 类型，并做路径、环境变量与保留变量校验。
- 执行器环境：可在执行器上下文中规范化相对工作目录与环境变量绑定。

```mermaid
flowchart TD
    Source["配置来源"] --> HostConfig["主机配置"]
    Source --> PluginDecl["通用插件声明"]
    Source --> AgentPlugin["Agent Plugins mcp.json"]
    HostConfig --> Normalize["解析为 McpServerConfig"]
    PluginDecl --> Normalize
    AgentPlugin --> Validate["校验 schema、命令、环境变量"]
    Validate --> Normalize
    Normalize --> Effective["构造 EffectiveMcpServer"]
    Effective --> Runtime["加入运行时连接集"]
```

**图表来源**
- [lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

### 工具定义、消息格式与错误处理
- 工具定义：通过 RMCP 客户端的 `listTools` 获取，并按服务器名称、工具名称、模型可见性过滤与重命名。
- 资源访问：通过 `listResources`、`listResourceTemplates`、`readResource` 暴露资源能力；部分服务器可能跳过模板列举。
- 消息格式：使用 `rmcp::model` 中的 `InitializeRequestParams`、`Tool`、`Resource`、`ReadResourceRequestParams` 等类型。
- 错误处理：启动失败会分类为认证要求、重新认证、超时、未知错误；同时生成面向用户的恢复提示，包括 GitHub MCP 的特定建议。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Binding as "McpBinding"
    participant Manager as "连接管理器"
    participant Client as "RMCP 客户端"
    participant Server as "MCP 服务器"

    Caller->>Binding: 调用工具
    Binding->>Manager: 查找服务器与 PreparedMcpCall
    Manager->>Client: 发起工具调用
    Client->>Server: 发送工具请求
    Server-->>Client: 返回结果或错误
    Client-->>Manager: 包装为 CallToolResult
    Manager-->>Binding: 返回结果
    Binding-->>Caller: 返回工具响应
```

**图表来源**
- [lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

### 沙箱元数据与执行上下文
MCP 服务器可以声明 `codex/sandbox-state` 能力以接收调用级沙箱策略。Codex 会在请求 `_meta` 中提供：
- `codex/sandbox-state`：传递给 `codex sandbox --sandbox-state-json` 的不透明策略。
- `codex/sandbox-launcher`：仅在本地 stdio 可用时提供验证过的 Codex CLI 路径。
- 迁移字段 `codex/sandbox-state-meta` 仍兼容，但新实现应优先使用前者。

该机制确保工具调用不会把模型输入当作执行权威，并在长期子进程或缓存中保持策略一致性。

**章节来源**
- [lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

## 依赖关系分析
- 配置层依赖 `codex_protocol`、`codex_utils_path_uri`、`schemars`、`serde` 等，用于生成 JSON Schema 与类型安全反序列化。
- 运行时依赖 `codex-rmcp-client`、`rmcp`、`tokio`、`tracing`、`futures` 等，用于异步连接、工具发现、遥测与日志。
- app-server 写路径额外依赖 `codex_config` 的 `validate_feature_requirements_for_config_toml`、`config_layer_stack::get_active_user_layer` 与 `credentials_provider_edits`，并将托管 requirements 与 exact path 检查纳入 `apply_edits`。
- `ModelCatalog` 与 `ConfigManager::check_thread_model_provider` 共同保证模型目录与线程路由始终与最新托管 provider requirement 对齐。

```mermaid
graph LR
    Cargo["Cargo.toml 依赖"] --> Protocol["codex-protocol"]
    Cargo --> RMCP["codex-rmcp-client"]
    Cargo --> Tokio["tokio"]
    Cargo --> Tracing["tracing"]
    Cargo --> Fmt["serde / schemars"]
    Service["config_manager_service"] --> CoreConfig["config/validate_feature_requirements"]
    Service --> Requirements["requirements/allowed_model_providers"]
    Catalog["model_catalog"] --> Manager["config_manager.check_thread_model_provider"]
    Manager --> Requirements
```

**图表来源**
- [config_manager_service.rs:296-577](file://codex-rs/app-server/src/config_manager_service.rs#L296-L577)
- [config_manager.rs:434-500](file://codex-rs/app-server/src/config_manager.rs#L434-L500)
- [model_catalog.rs:1-196](file://codex-rs/app-server/src/model_catalog.rs#L1-L196)

## 性能与超时
- 默认启动超时：30 秒。
- 默认工具调用超时：300 秒。
- 可选服务启动宽限：由运行时配置中的 `optional_mcp_startup_grace` 控制；为零则不使用共享宽限。
- 工具目录缓存：Codex Apps 服务器支持非阻塞发现与缓存；其他服务器可按 `startup_readiness = catalog` 允许缓存目录参与启动就绪判断。
- 连接复用与回退：连接管理器会尽量复用已有连接，并在必要时保留旧连接作为回退，避免重复启动。
- 指标与遥测：启动耗时、工具列表耗时、Apps 刷新耗时等指标通过 `emit_duration` 上报。

**章节来源**
- [mcp_types.rs:200-500](file://codex-rs/config/src/mcp_types.rs#L200-L500)

## 调试与故障排查
常见问题与建议：
- 认证缺失：
  - 对于 OAuth 服务器，提示运行相应登录流程。
  - 对于 EMA 服务器，提示在企业提供者处登录后新建线程。
  - 对于 HTTP 服务器，提示添加个人访问令牌环境变量并配置 `bearer_token_env_var`。
- 启动超时：
  - 如果错误信息包含 handshake 或 client startup timeout，应调整对应服务器的 `startup_timeout_sec`。
- 工具目录加载缓慢：
  - 考虑将可选服务器设为非必需，或使用 `startup_readiness = catalog` 允许缓存目录。
- 托管 Allowlist 与受管 Definition：
  - 若写入或线程启动报出 provider not permitted，检查 `requirements.toml` 的 `allowed_model_providers` 与 `model_providers.<id>` 是否同时存在；空列表会禁止全部推理提供方。
- 配置写入被拒绝：
  - exact requirement 路径仍然返回 `configRequirementReadonly`；其余无关字段可在显式 feature 无冲突的情况下继续写入。
- `allow_local = false` 导致会话启动失败：
  - 错误信息为 Local sessions are not allowed on this device；可使用 `thread/read` 与 `includeTurns: true` 读取历史，但不要期望新的 `thread/start` 或 `thread/resume` 能够成功。
- 合规测试：
  - 使用 scripts/mcp_conformance/run_codex_compliance.py 运行官方 MCP 客户端合规测试。
  - 使用 scripts/mcp_conformance/review_regressions.py 运行生产审查回归矩阵。

```mermaid
flowchart TD
    Issue["连接或启动问题"] --> AuthCheck{"是否认证失败？"}
    AuthCheck -->|是| FixAuth["检查 OAuth、ChatGPT 会话或企业令牌"]
    AuthCheck -->|否| TimeoutCheck{"是否启动超时？"}
    TimeoutCheck -->|是| FixTimeout["增大 startup_timeout_sec"]
    TimeoutCheck -->|否| CatalogCheck{"是否工具目录慢？"}
    CatalogCheck -->|是| FixCatalog["使用 catalog 就绪模式或缓存"]
    CatalogCheck -->|否| PolicyCheck{"托管 provider 或 allow_local 是否受限？"}
    PolicyCheck -->|是| FixPolicy["调整 allowed_model_providers 或 requirements allow_local"]
    PolicyCheck -->|否| Conformance["运行合规与回归测试定位问题"]
```

**图表来源**
- [config_manager_service.rs:296-577](file://codex-rs/app-server/src/config_manager_service.rs#L296-L577)
- [config_errors.rs:1-53](file://codex-rs/app-server/src/request_processors/config_errors.rs#L1-L53)

## 结论
本项目的 MCP 客户端运行时围绕统一配置模型、连接管理与 RMCP 客户端生命周期展开，并通过托管 `requirements.toml` 将推理提供方 allowlist、exact provider pin 与 required managed definition 纳入一致校验。app-server 写入口现在只在提交路径上检查显式 feature 值与 managed requirement 的冲突，从而允许在持有 stale managed feature value 时继续写入其他不受管配置。`allowed_model_providers` 既决定默认 provider，也控制线程路由；空列表禁止所有推理提供方，非 openai 的 listed provider 还必须提供受管 definition。当 `allow_local = false` 时，新的本地会话初始化被拒绝，而已加载 session 仍可运行，客户端可通过 `thread/read` 与 `includeTurns: true` 读取历史。这些限制与标准超时会话策略一起，使 MCP 工具能够在更严格的托管环境中可靠运行。

## 附录：常见 MCP 服务器配置示例
以下为基于代码模型的常见配置方向，便于理解而非直接复制粘贴具体配置内容：

- 文件系统 MCP（stdio）
  - 传输：`stdio`
  - 关键字段：`command`、可选 `args`、可选 `env`、可选 `cwd`
  - 适用场景：本地文件系统访问、命令行工具集成

- Git MCP（stdio 或 HTTP）
  - 传输：`stdio` 或 `StreamableHttp`
  - 关键字段：`command`（stdio）、`url`、`bearer_token_env_var`（HTTP）
  - 适用场景：仓库操作、提交历史、分支管理

- 数据库 MCP（HTTP）
  - 传输：`StreamableHttp`
  - 关键字段：`url`、`bearer_token_env_var`、可选 `http_headers`
  - 适用场景：远程数据库查询、只读数据探索

- 企业集成 MCP（EMA）
  - 认证：`ema_auth`
  - 关键字段：`oauth.token_endpoint_auth_method`、`oauth.client_secret`、`oauth.authorization_server_issuer`
  - 适用场景：企业身份提供商令牌交换

- 本地开发 MCP（stdio）
  - 传输：`stdio`
  - 关键字段：`startup_timeout_sec`、`tool_timeout_sec`、`startup_readiness = catalog`
  - 适用场景：快速开发、本地工具链、可接受较慢启动

以上示例字段均来源于 `McpServerTransportConfig`、`McpServerAuth`、`McpServerOAuthConfig`、`RawMcpServerConfig` 等配置类型定义。

**章节来源**
- [mcp_types.rs:200-720](file://codex-rs/config/src/mcp_types.rs#L200-L720)