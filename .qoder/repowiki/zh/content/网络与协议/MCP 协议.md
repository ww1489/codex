# MCP 协议

<cite>
**本文引用的文件**   
- [codex-rs/codex-mcp/src/lib.rs](file://codex-rs/codex-mcp/src/lib.rs)
- [codex-rs/codex-mcp/README.md](file://codex-rs/codex-mcp/README.md)
- [scripts/mcp_conformance/README.md](file://scripts/mcp_conformance/README.md)
- [codex-rs/codex-mcp/src/runtime.rs](file://codex-rs/codex-mcp/src/runtime.rs)
- [codex-rs/codex-mcp/src/connection_manager.rs](file://codex-rs/codex-mcp/src/connection_manager.rs)
- [codex-rs/codex-mcp/src/rmcp_client.rs](file://codex-rs/codex-mcp/src/rmcp_client.rs)
- [codex-rs/codex-mcp/src/server.rs](file://codex-rs/codex-mcp/src/server.rs)
- [codex-rs/codex-mcp/src/binding.rs](file://codex-rs/codex-mcp/src/binding.rs)
- [codex-rs/codex-mcp/src/mcp/mod.rs](file://codex-rs/codex-mcp/src/mcp/mod.rs)
- [codex-rs/codex-mcp/src/auth_elicitation.rs](file://codex-rs/codex-mcp/src/auth_elicitation.rs)
- [codex-rs/codex-mcp/src/elicitation.rs](file://codex-rs/codex-mcp/src/elicitation.rs)
- [codex-rs/codex-mcp/src/sandbox_metadata.rs](file://codex-rs/codex-mcp/src/sandbox_metadata.rs)
- [codex-rs/codex-mcp/src/tool_request_meta.rs](file://codex-rs/codex-mcp/src/tool_request_meta.rs)
- [codex-rs/codex-mcp/src/trusted_access.rs](file://codex-rs/codex-mcp/src/trusted_access.rs)
- [codex-rs/rmcp-client/src/oauth_discovery.rs](file://codex-rs/rmcp-client/src/oauth_discovery.rs)
- [codex-rs/rmcp-client/src/oauth_discovery_tests.rs](file://codex-rs/rmcp-client/src/oauth_discovery_tests.rs)
- [codex-rs/rmcp-client/src/ema_identity.rs](file://codex-rs/rmcp-client/src/ema_identity.rs)
- [codex-rs/rmcp-client/src/ema_exchange.rs](file://codex-rs/rmcp-client/src/ema_exchange.rs)
- [codex-rs/rmcp-client/src/ema_auth.rs](file://codex-rs/rmcp-client/src/ema_auth.rs)
- [codex-rs/rmcp-client/src/http_headers.rs](file://codex-rs/rmcp-client/src/http_headers.rs)
- [codex-rs/rmcp-client/src/http_headers_tests.rs](file://codex-rs/rmcp-client/src/http_headers_tests.rs)
- [codex-rs/rmcp-client/src/oauth.rs](file://codex-rs/rmcp-client/src/oauth.rs)
- [codex-rs/rmcp-client/src/oauth/credential_store.rs](file://codex-rs/rmcp-client/src/oauth/credential_store.rs)
- [codex-rs/rmcp-client/src/oauth/runtime.rs](file://codex-rs/rmcp-client/src/oauth/runtime.rs)
- [codex-rs/rmcp-client/src/oauth/resolved_store.rs](file://codex-rs/rmcp-client/src/oauth/resolved_store.rs)
- [codex-rs/rmcp-client/src/oauth/store_lock.rs](file://codex-rs/rmcp-client/src/oauth/store_lock.rs)
- [codex-rs/rmcp-client/src/oauth/test_support.rs](file://codex-rs/rmcp-client/src/oauth/test_support.rs)
- [codex-rs/rmcp-client/src/oauth/transport.rs](file://codex-rs/rmcp-client/src/oauth/transport.rs)
- [codex-rs/rmcp-client/src/enterprise_oauth_login.rs](file://codex-rs/rmcp-client/src/enterprise_oauth_login.rs)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [远端 MCP 连接、OAuth 与企业身份](#远端-mcp-连接-oauth-与企业身份)
7. [依赖关系分析](#依赖关系分析)
8. [性能与可观测性](#性能与可观测性)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)
11. [附录：MCP 服务器开发指南](#附录mcp-服务器开发指南)

## 简介
本文件面向在 Codex 中集成和扩展 Model Context Protocol（MCP）的开发者，系统性说明 Codex 如何通过 `codex-mcp` crate 管理 MCP 服务器的发现、能力协商、工具注册与调用、资源访问、审批元数据、权限与安全边界，并给出 MCP 服务器开发与调试建议。

Codex 中的 MCP 集成围绕以下目标展开：
- 将外部 MCP 服务器抽象为模型可见的工具和资源。
- 通过会话级策略、沙箱策略与审计元数据，隔离不同来源的外部执行能力。
- 支持多种传输（stdio、HTTP）、认证（OAuth、EMA、ChatGPT 托管）与协议版本模式。
- 提供一致性测试与回归基线，确保对官方 MCP 客户端合规性的持续验证。
- 在企业环境中处理 OIDC 元数据发现、Enterprise Identity（EMA）与自定义出站 HTTP 头注入。

## 项目结构
`codex-mcp` 是 Codex 内部实现 MCP 集成的 Rust crate，其职责包括：
- 运行时生命周期：创建、启动、复用和销毁 MCP 连接。
- 连接聚合：汇总多个 MCP 服务器的工具目录、资源列表和状态。
- 协议适配：使用 RMCP 客户端封装底层 JSON-RPC/MCP 消息。
- 安全策略：绑定权限源、注入沙箱策略与可信访问上下文。
- 用户交互：处理 MCP elicitation 请求与连接器认证提示。
- 配置解析：从全局配置推导有效服务器集合与认证策略。

```mermaid
graph TB
    A["应用或核心流程<br/>调用 McpRuntime / McpBinding"] --> B["连接管理器<br/>McpConnectionSet"]
    B --> C["RMCP 客户端生命周期<br/>ManagedClient"]
    C --> D["传输层<br/>stdio / HTTP / OAuth"]
    B --> E["工具目录与资源客户端"]
    B --> F["事件流与状态快照"]
    A --> G["策略与权限<br/>McpConfig / PermissionProfile"]
    A --> H["Elicitation 路由<br/>ElicitationRequestRouter"]
    A --> I["沙箱策略与可信访问<br/>SandboxState / TrustedAccessContext"]
```

**图表来源**
- [codex-rs/codex-mcp/src/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [codex-rs/codex-mcp/src/runtime.rs:1-200](file://codex-rs/codex-mcp/src/runtime.rs#L1-L200)
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-200](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L200)

**章节来源**
- [codex-rs/codex-mcp/src/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

## 核心组件
- **McpRuntime**：线程级 MCP 运行时入口，负责根据输入构建已发布运行时、管理连接集合、事件流、工具目录缓存、认证上下文和 elicitation 路由器。
- **McpConnectionSet**：聚合所有 MCP 服务器连接，维护启动状态、工具目录、资源清单、网络策略元数据和连接共享。
- **ManagedClient**：单个 RMCP 客户端的生命周期包装器，负责握手、初始化、能力协商、工具列表获取、超时与重试。
- **McpBinding**：不可变绑定，包含模型可见工具目录、已准备调用的缓存以及资源访问代理。
- **PreparedMcpCall**：绑定到具体客户端、目录快照、权限来源和超时的工具调用句柄。
- **EffectiveMcpServer**：结合配置、凭据策略与插件标记后的“有效”服务器描述。
- **McpConfig**：从全局配置派生的运行时设置，决定协议模式、启用策略、权限源、OAuth 存储与审批策略。
- **ElicitationRequestRouter**：路由 MCP elicitation 请求，决定是否自动接受、拒绝、转交人工审查或向用户展示表单。
- **TrustedAccessContext**：为受信任主机插件工具附加可信访问上下文，用于审计与授权信息传递。
- **SandboxState**：以不透明方式传递给 MCP 服务器的沙箱策略对象，并与可选 launcher 元数据分离。

**章节来源**
- [codex-rs/codex-mcp/src/runtime.rs:1-200](file://codex-rs/codex-mcp/src/runtime.rs#L1-L200)
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-200](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L200)
- [codex-rs/codex-mcp/src/binding.rs:1-200](file://codex-rs/codex-mcp/src/binding.rs#L1-L200)
- [codex-rs/codex-mcp/src/server.rs:1-200](file://codex-rs/codex-mcp/src/server.rs#L1-L200)
- [codex-rs/codex-mcp/src/mcp/mod.rs:1-200](file://codex-rs/codex-mcp/src/mcp/mod.rs#L1-L200)
- [codex-rs/codex-mcp/src/elicitation.rs:1-200](file://codex-rs/codex-mcp/src/elicitation.rs#L1-L200)
- [codex-rs/codex-mcp/src/trusted_access.rs:1-200](file://codex-rs/codex-mcp/src/trusted_access.rs#L1-L200)
- [codex-rs/codex-mcp/src/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)

## 架构总览
Codex 的 MCP 集成采用分层设计：
- 顶层暴露 `McpRuntime` 和 `McpBinding`，供核心调度与采样流程使用。
- 中间层由 `McpConnectionSet` 管理连接、目录、资源和事件。
- 底层通过 `rmcp_client` 与 RMCP 库交互，完成传输建立、初始化、工具枚举、调用和错误处理。
- 策略层由 `McpConfig`、权限源和审计元数据共同控制。
- 用户交互层通过 `ElicitationRequestRouter` 与上层事件通道协作。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Runtime as "McpRuntime"
    participant Binding as "McpBinding"
    participant ConnSet as "McpConnectionSet"
    participant Client as "ManagedClient"
    participant Server as "MCP 服务器"

    Caller->>Runtime: "创建运行时"
    Runtime->>ConnSet: "构建连接集合"
    Runtime-->>Binding: "生成不可变绑定"
    Caller->>Binding: "列出工具或资源"
    Binding->>ConnSet: "转发资源或目录请求"
    ConnSet->>Client: "初始化或复用客户端"
    Client->>Server: "initialize / tools/list"
    Server-->>Client: "能力、工具、资源"
    Caller->>Binding: "准备并执行工具调用"
    Binding->>ConnSet: "注入沙箱与可信访问上下文"
    ConnSet->>Client: "tools/call"
    Client->>Server: "JSON-RPC 方法调用"
    Server-->>Client: "结果或通知"
    Client-->>Binding: "标准化 CallToolResult"
    Binding-->>Caller: "返回工具结果"
```

**图表来源**
- [codex-rs/codex-mcp/src/runtime.rs:1-200](file://codex-rs/codex-mcp/src/runtime.rs#L1-L200)
- [codex-rs/codex-mcp/src/binding.rs:200-537](file://codex-rs/codex-mcp/src/binding.rs#L200-L537)
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-200](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L200)

## 详细组件分析

### 服务器发现与能力协商
Codex 在连接启动阶段完成以下工作：
- 根据传输类型选择 stdio 或 HTTP 启动策略。
- 使用 RMCP 客户端发送 `initialize`，协商协议版本、客户端能力与服务端能力。
- 读取服务端能力，决定是否启用 sandbox-state、tool-catalog-cache、network-policy-meta 等实验特性。
- 获取工具列表，并按 per-server 过滤器与模型可见性规则裁剪。
- 对 `codex_apps` 等托管服务器做特殊处理：非阻塞目录刷新、共享启动重试、与 ChatGPT 后端认证绑定。

关键实现要点：
- `ManagedClient` 负责传输构建、初始化、工具列表与超时控制。
- `McpConnectionSet` 聚合多个客户端，并在初始启动失败时保留 legacy fallback。
- `EffectiveMcpServer::can_discover_local_stdio` 限制某些需要会话认证的服务器的本地探测。
- `McpProtocolMode` 支持 legacy、intermediate、modern 三种协议模式，配合 conformance 测试覆盖。

```mermaid
flowchart TD
    Start["启动 MCP 服务器"] --> Transport["选择传输<br/>stdio 或 HTTP"]
    Transport --> Init["发送 initialize 并协商能力"]
    Init --> Capabilities{"是否支持<br/>sandbox-state 或 catalog cache?"}
    Capabilities -->|是| EnableFeatures["启用实验能力"]
    Capabilities -->|否| UseDefaults["使用默认行为"]
    EnableFeatures --> ListTools["tools/list 获取工具目录"]
    UseDefaults --> ListTools
    ListTools --> Filter["按 per-server 规则过滤"]
    Filter --> Ready["连接就绪并可调用"]
```

**图表来源**
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-200](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L200)
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-rs/codex-mcp/src/server.rs:1-200](file://codex-rs/codex-mcp/src/server.rs#L1-L200)

**章节来源**
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-200](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L200)
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-rs/codex-mcp/src/server.rs:1-200](file://codex-rs/codex-mcp/src/server.rs#L1-L200)

### 工具注册机制
工具注册不是静态声明，而是运行时从 MCP 服务器拉取：
- `McpBinding` 持有不可变的工具目录快照，避免并发修改导致的竞争条件。
- `PreparedMcpCall` 将工具名、服务端元数据、目录快照、权限来源与客户端绑定在一起。
- 工具名称可通过前缀规范化为模型可见命名空间；`codex_apps` 工具还会进行规范化与插件归属映射。
- 对于只读工具，可在服务端进行 read-only 过滤与调用检查。

```mermaid
classDiagram
    class McpBinding {
        +tools()
        +prepare_call(server, tool)
        +list_resources(server, params)
        +read_resource(server, params)
    }
    class PreparedMcpCall {
        +tool_info()
        +permission_source()
        +augment_sandbox_metadata(meta, state)
        +call(arguments, meta, timeout)
    }
    class ToolInfo {
        +server_name
        +tool
        +annotations
    }
    class ManagedClient {
        +call_tool(name, arguments, meta, timeout)
    }
    McpBinding --> ToolInfo : "持有目录快照"
    McpBinding --> PreparedMcpCall : "创建已准备调用"
    PreparedMcpCall --> ManagedClient : "执行远程工具"
```

**图表来源**
- [codex-rs/codex-mcp/src/binding.rs:1-200](file://codex-rs/codex-mcp/src/binding.rs#L1-L200)
- [codex-rs/codex-mcp/src/binding.rs:200-537](file://codex-rs/codex-mcp/src/binding.rs#L200-L537)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-200](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L200)

**章节来源**
- [codex-rs/codex-mcp/src/binding.rs:1-200](file://codex-rs/codex-mcp/src/binding.rs#L1-L200)
- [codex-rs/codex-mcp/src/binding.rs:200-537](file://codex-rs/codex-mcp/src/binding.rs#L200-L537)

### MCP 消息格式与协议扩展
Codex 通过 RMCP 客户端处理 MCP 消息，底层仍基于 JSON-RPC 2.0 扩展：
- 方法调用：例如 `tools/call`、`resources/list`、`resources/read`、`tools/list`、`initialize`。
- 通知：例如 `notifications/cancelled`、`notifications/message`、`notifications/logMessage`。
- 能力协商：`clientCapabilities` 与 `serverCapabilities` 控制功能开关。
- Codex 自定义扩展：
  - `codex/network-policy-meta`：在调用中携带网络策略元数据。
  - `codex/tool-catalog-cache`：工具目录缓存能力，默认关闭跨连接共享。
  - `codex/sandbox-state` 与 `codex/sandbox-state-meta`：沙箱策略别名。
  - `codex/sandbox-launcher`：仅对本地 stdio 且具备可验证 CLI 路径的场景提供。

注意：
- Codex 文档强调不应把 `_meta` 中的工具参数视为 authority；authority 来自沙箱策略、权限文件和可信访问上下文。
- Launcher 元数据缺失不代表允许 PATH 搜索或无沙箱回退。

**章节来源**
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-200](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L200)
- [codex-rs/codex-mcp/README.md:1-37](file://codex-rs/codex-mcp/README.md#L1-L37)
- [codex-rs/codex-mcp/src/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)

### MCP 策略控制系统
Codex 将权限分为两层：
- **配置层**：`McpConfig` 决定哪些服务器生效、使用哪种协议模式、OAuth 存储方式、审批策略、是否要求只读工具等。
- **调用层**：`McpPermissionSource` 决定当前调用使用线程权限还是环境沙箱权限。

关键规则：
- 托管 `codex_apps` 服务器使用线程权限。
- 其他服务器若关联环境沙箱，则使用环境的 `PermissionProfile`。
- 本地环境或未明确绑定环境的服务器可能回退到线程权限。
- `effective_mcp_servers_from_configured` 会根据 ChatGPT 托管规则将部分 `ChatGpt` 认证降级为 `OAuth`。
- `has_explicit_http_authorization` 检测 HTTP 头中是否存在显式 Authorization，从而判断凭据策略。

```mermaid
flowchart TD
    Config["McpConfig"] --> EffectiveServers["计算有效服务器"]
    EffectiveServers --> Permissions["绑定权限源"]
    Permissions --> ThreadRule["线程权限"]
    Permissions --> EnvRule["环境沙箱权限"]
    EffectiveServers --> AuthPolicy["认证策略<br/>OAuth / EMA / ChatGpt"]
    EffectiveServers --> ReadOnly["只读工具过滤"]
```

**图表来源**
- [codex-rs/codex-mcp/src/mcp/mod.rs:200-607](file://codex-rs/codex-mcp/src/mcp/mod.rs#L200-L607)
- [codex-rs/codex-mcp/src/server.rs:1-200](file://codex-rs/codex-mcp/src/server.rs#L1-L200)
- [codex-rs/codex-mcp/src/binding.rs:200-537](file://codex-rs/codex-mcp/src/binding.rs#L200-L537)

**章节来源**
- [codex-rs/codex-mcp/src/mcp/mod.rs:200-607](file://codex-rs/codex-mcp/src/mcp/mod.rs#L200-L607)
- [codex-rs/codex-mcp/src/server.rs:1-200](file://codex-rs/codex-mcp/src/server.rs#L1-L200)
- [codex-rs/codex-mcp/src/binding.rs:200-537](file://codex-rs/codex-mcp/src/binding.rs#L200-L537)

### 审批元数据处理流程
MCP 审批涉及三类场景：
1. **MCP 工具调用审批**：由 `AskForApproval`、`PermissionProfile` 与 `AppToolApproval` 共同决定是否需要用户确认。
2. **MCP elicitation 请求**：由 `ElicitationRequestRouter` 决定是否自动接受、拒绝、走严格自动审查、或提交给用户。
3. **连接器认证失败提示**：当 `codex_apps` 连接器返回认证失败时，构造认证提示计划，引导用户完成登录或安装。

流程图如下：

```mermaid
flowchart TD
    A["收到 MCP 调用或 elicitation"] --> B{"是否属于连接器认证失败?"}
    B -->|是| C["构造认证提示计划"]
    C --> D["向用户展示登录或安装链接"]
    B -->|否| E{"是否启用严格自动审查?"}
    E -->|是| F["交由 ElicitationReviewer 决策"]
    E -->|否| G{"是否可自动批准?"}
    G -->|是| H["自动接受或跳过表单"]
    G -->|否| I["向用户展示审批表单"]
    I --> J["等待用户响应"]
    J --> K["返回 ElicitationResponse"]
```

**图表来源**
- [codex-rs/codex-mcp/src/elicitation.rs:1-591](file://codex-rs/codex-mcp/src/elicitation.rs#L1-L591)
- [codex-rs/codex-mcp/src/auth_elicitation.rs:1-200](file://codex-rs/codex-mcp/src/auth_elicitation.rs#L1-L200)
- [codex-rs/codex-mcp/src/mcp/mod.rs:1-200](file://codex-rs/codex-mcp/src/mcp/mod.rs#L1-L200)

**章节来源**
- [codex-rs/codex-mcp/src/elicitation.rs:1-591](file://codex-rs/codex-mcp/src/elicitation.rs#L1-L591)
- [codex-rs/codex-mcp/src/auth_elicitation.rs:1-200](file://codex-rs/codex-mcp/src/auth_elicitation.rs#L1-L200)
- [codex-rs/codex-mcp/src/mcp/mod.rs:1-200](file://codex-rs/codex-mcp/src/mcp/mod.rs#L1-L200)

### 沙箱策略与可信访问
沙箱策略与可信访问是两个互补的安全维度：
- **沙箱策略**：通过 `SandboxState` 以不透明形式传给 MCP 服务器，包含权限文件、工作目录、Linux Landlock 标志、MXC 标志等。Launcher 作为独立元数据存在，仅适用于本地 stdio。
- **可信访问上下文**：在特定条件下为受信任插件工具附加 `openai/entitlementContext`，用于审计和授权证明。

```mermaid
flowchart TD
    Call["工具调用"] --> MetaCheck{"是否请求可信访问上下文?"}
    MetaCheck -->|是| Trust["添加可信访问上下文"]
    MetaCheck -->|否| SkipTrust["跳过"]
    Call --> Sandbox["注入 SandboxState"]
    Sandbox --> Launcher{"是否提供可信 CLI 路径?"}
    Launcher -->|是| AddLauncher["写入 codex/sandbox-launcher"]
    Launcher -->|否| NoLauncher["不写入 launcher"]
```

**图表来源**
- [codex-rs/codex-mcp/src/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)
- [codex-rs/codex-mcp/src/trusted_access.rs:1-200](file://codex-rs/codex-mcp/src/trusted_access.rs#L1-L200)
- [codex-rs/codex-mcp/src/binding.rs:200-537](file://codex-rs/codex-mcp/src/binding.rs#L200-L537)

**章节来源**
- [codex-rs/codex-mcp/src/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)
- [codex-rs/codex-mcp/src/trusted_access.rs:1-200](file://codex-rs/codex-mcp/src/trusted_access.rs#L1-L200)
- [codex-rs/codex-mcp/src/binding.rs:200-537](file://codex-rs/codex-mcp/src/binding.rs#L200-L537)

## 远端 MCP 连接、OAuth 与企业身份

本节聚焦 `codex-rs/rmcp-client` 中与远端 MCP 服务器进行 HTTP/OAuth 连接的实现更新。它补充了传统 MCP 协议之外的身份发现、企业 OIDC 交换、出站请求头增强与持久化凭证管理。

### 公开 OAuth 元数据发现
`oauth_discovery.rs` 提供 `discover_authorization_metadata`，用于通过 RMCP 的网络适配器与 MCP 资源发现发布的 OIDC/OpenID Connect 元数据：
- 通过 `.well-known/oauth-authorization-server` 或相关受保护资源元数据定位授权服务器。
- 返回结构化 `AuthorizationMetadata`，包含 `authorization_endpoint`、`token_endpoint` 及 `additional_fields`。
- 对未发布、租户不匹配、服务不可用等情况区分处理：没有可用文档返回 `Ok(None)`，其余错误向上抛出。
- 所有出站请求不带 application 凭据，便于独立验证受保护资源与授权服务器元数据的连通性。

测试覆盖：
- 仅在规范端点发布时才返回授权端点与令牌端点。
- 无法访问或返回不一致 issuer 时会传播发现错误。
- 可以从受保护资源元数据跳转到独立授权服务器，并保证首次请求不含敏感 Header。

**章节来源**
- [codex-rs/rmcp-client/src/oauth_discovery.rs:1-43](file://codex-rs/rmcp-client/src/oauth_discovery.rs#L1-L43)
- [codex-rs/rmcp-client/src/oauth_discovery_tests.rs:1-142](file://codex-rs/rmcp-client/src/oauth_discovery_tests.rs#L1-L142)

### EMA 身份解析与 ID-to-JAG Token 交换
企业 MCP 连接由三部分组成：**身份解析**、**令牌交换** 与 **资源授权**。

#### 身份解析
`ema_identity.rs` 负责根据账户配置的 enterprise IdP，校验 ID token 并解析企业 IdP 的 `token_endpoint` 与客户端认证方式：
- 有 refresh token 时使用 refresh token 作为交换 subject。
- 如果没有 refresh token，说明需要重新登录；`resolve_ema_account_idp_identity` 返回需重新认证的错误。
- 支持仅基于 ID token 的 enterprise OAuth flow：在未返回 `offline_access` 时回退到 ID token。
- ID token 过期或被替换不会自动视为 grant 失效；只有实际交换失败才会触发重新认证。
- `stored_ema_identity_is_usable` 和 `account_oidc_identity_is_usable` 分别用于验证持久化主体与账户绑定是否仍有效。

```mermaid
flowchart TD
    Start["账户记录<br/>issuer / client_id / id_token / refresh_token"] --> ValidateId{"是否有 refresh token?"}
    ValidateId -->|否| Reauth["返回企业重新认证错误"]
    ValidateId -->|是| ValidateClaims["校验 ID token 与 issuer/client_id 绑定"]
    ValidateClaims --> Discover["发现企业 IdP OIDC 元数据"]
    Discover --> ResolveEndpoint["解析 token_endpoint 与客户端认证方式"]
    ResolveEndpoint --> Subject{"subject 使用什么?"}
    Subject -->|有 refresh token| RT["RefreshToken"]
    Subject -->|无 refresh token| ID["IdToken"]
    RT --> Exchange["进入 EMA ID-JAG 交换"]
    ID --> Exchange
```

**图表来源**
- [codex-rs/rmcp-client/src/ema_identity.rs:1-283](file://codex-rs/rmcp-client/src/ema_identity.rs#L1-L283)

#### 令牌交换
`ema_exchange.rs` 实现两个阶段的 EMA 交换：
1. 向企业 IdP 交换 resource-bound assertion。
2. 向 MCP 授权服务器换取 access token。

关键特性：
- 使用 `urn:ietf:params:oauth:grant-type:token-exchange` 的 token-exchange 与 JWT bearer 语义。
- subject token 可能是 refresh token 或 ID token。
- IdP 凭据 lease 必须在资源侧 I/O 之前释放，防止异步刷新泄漏。
- 交换结果包装为 `EmaAccessToken`，含 `expires_in` 与交换完成时间。
- SDK 抛出的 `EmaError` 会映射为 Codex 的可诊断 `EmaAuthFailure`，明确区分 IdP 与资源授权服务器阶段。

```mermaid
sequenceDiagram
    participant Client as "Codex EMA 客户端"
    participant IdP as "企业 IdP"
    participant AS as "MCP 授权服务器"

    Client->>IdP: "交换 identity provider 凭证"
    IdP-->>Client: "resource-bound assertion"
    Client->>AS: "交换为 MCP access token"
    AS-->>Client: "access_token / expires_in"
    Note over Client: "释放 IdP 凭据 lease"
```

**图表来源**
- [codex-rs/rmcp-client/src/ema_exchange.rs:1-171](file://codex-rs/rmcp-client/src/ema_exchange.rs#L1-L171)

#### 资源与授权元数据校验
`ema_auth.rs` 在交换前对 MCP 资源 URL、授权服务器 URL 与公开元数据进行校验：
- 支持可选 resource 与 mcp client id/secret。
- 如果配置了 confidential client secret，必须同时配置 expected authorization server issuer。
- 依次尝试 `/.well-known/oauth-authorization-server` 与 `/.well-known/openid-configuration`，并对多个 advertised issuers 逐个验证。
- token endpoint 必须与企业期望 origin 一致。

**章节来源**
- [codex-rs/rmcp-client/src/ema_auth.rs:1-235](file://codex-rs/rmcp-client/src/ema_auth.rs#L1-L235)
- [codex-rs/rmcp-client/src/ema_identity.rs:1-283](file://codex-rs/rmcp-client/src/ema_identity.rs#L1-L283)
- [codex-rs/rmcp-client/src/ema_exchange.rs:1-171](file://codex-rs/rmcp-client/src/ema_exchange.rs#L1-L171)

### 出站 HTTP 请求头注入
`http_headers.rs` 提供 `with_http_headers_helper`，在 same-origin 出站请求上注入辅助进程提供的自定义 Header：

- Helper 由命令和工作目录驱动，通常输出 `headers.json`。
- 结果缓存到进程内共享 future，取消后仍保持 helper 清理顺序。
- 默认禁止跟随重定向，避免后续跳转泄露 helper 头。
- 如果请求已经带有显式 `Authorization` 头，或使用 MCP OAuth 与 token-endpoint client authentication，helper 头让位于这些显式凭据。
- same-origin POST 返回 401/403 时，最多刷新一次 helper；刷新失败不会丢弃此前已缓存的头。
- reserved header（例如 `Host`）会被直接报错，而不是回显。

测试覆盖：
- 保留异常路径的错误内容，但隐藏 secrets。
- helper 被取消后仍可单独完成，随后被后续请求复用。
- 非零退出码错误缓存，不重复执行 helper。
- failed refresh 会共享上一次成功值，而不是立即替换。

```mermaid
flowchart TD
    Request["同域 MCP HTTP 请求"] --> CheckAuth{"已有显式凭据?"}
    CheckAuth -->|是| UseExisting["保留现有 Authorization"]
    CheckAuth -->|否| Helper["运行 Headers Helper"]
    Helper --> Cached["缓存 helper 响应"]
    Helper --> Error["缓存错误"]
    Cached --> Apply["应用辅助 Header"]
    Error --> Reject["拒绝请求"]
    Apply --> Post{"POST 返回 401/403?"}
    Post -->|是| MaybeRefresh["仅当 refresh epoch 相同则重试"]
    Post -->|否| Ok["正常返回"]
```

**图表来源**
- [codex-rs/rmcp-client/src/http_headers.rs:1-395](file://codex-rs/rmcp-client/src/http_headers.rs#L1-L395)
- [codex-rs/rmcp-client/src/http_headers_tests.rs:1-587](file://codex-rs/rmcp-client/src/http_headers_tests.rs#L1-L587)

**章节来源**
- [codex-rs/rmcp-client/src/http_headers.rs:1-395](file://codex-rs/rmcp-client/src/http_headers.rs#L1-L395)
- [codex-rs/rmcp-client/src/http_headers_tests.rs:1-587](file://codex-rs/rmcp-client/src/http_headers_tests.rs#L1-L587)

### OAuth 凭证存储、事务锁与 Telemetry
`oauth.rs` 是 MCP OAuth 凭证管理的集中位置，新增/调整的内容集中在凭证解耦、store lock 与遥测方面：

#### 凭证存储与运行时
- `StoredOAuthTokens` 保留服务器名、URL、issuer、client_id、令牌响应与过期时间。
- `refresh_expires_in_from_timestamp` 与 `token_needs_refresh` 控制是否需要主动刷新。
- `OAuthRuntime` 统一 Legacy 与 Coordinated 两种刷新持久化模式：
  - Legacy：沿用旧 persistor。
  - Coordinated：拥有独立 `AuthorizationManager`，由外部线程任务主动预刷新。
- 两种模式都遵循 RMCP 锁顺序：先持有 manager 再读取凭证，避免刷新与存取之间产生竞态。

```mermaid
stateDiagram-v2
    [*] --> Unauthenticated
    Unauthenticated --> AccessTokenAvailable : 获取 access_token
    Unauthenticated --> AuthorizationRequired : 缺少凭证或已被拒绝
    AccessTokenAvailable --> AuthorizationRequired : TokenRefreshRejected
    AuthorizationRequired --> Refreshing : 刷新
    Refreshing --> AccessTokenAvailable : 新令牌
    Refreshing --> AuthorizationRequired : 刷新失败或凭证不匹配
```

**图表来源**
- [codex-rs/rmcp-client/src/oauth/runtime.rs:1-186](file://codex-rs/rmcp-client/src/oauth/runtime.rs#L1-L186)
- [codex-rs/rmcp-client/src/oauth/credential_store.rs:1-474](file://codex-rs/rmcp-client/src/oauth/credential_store.rs#L1-L474)

#### OPAQUE、refresh transaction 与 store lock
- 凭证刷新不再直接使用原始 refresh token 字符串；通过 `RefreshCredentialLock` 和 `install_tokens_in_manager` 等机制把 refresh transaction 交给 RMCP `AuthorizationManager`，降低多连接间的刷新冲突。
- `ResolvedOAuthCredentialStore` 固定某个客户端生命周期内的存储后端，禁止在 mid-lifecycle 期间静默切换到另一个后端。
- `store_lock.rs` 为 File 与 Secrets aggregate store 提供跨进程互斥锁，支持 shared read lock 与 exclusive write lock。
- telemetry 记录 load/save/refresh-persist 等操作的 originator、store 与 hold 时长，但不改变锁策略。

**章节来源**
- [codex-rs/rmcp-client/src/oauth.rs:1-2060](file://codex-rs/rmcp-client/src/oauth.rs#L1-L2060)
- [codex-rs/rmcp-client/src/oauth/credential_store.rs:1-474](file://codex-rs/rmcp-client/src/oauth/credential_store.rs#L1-L474)
- [codex-rs/rmcp-client/src/oauth/runtime.rs:1-186](file://codex-rs/rmcp-client/src/oauth/runtime.rs#L1-L186)
- [codex-rs/rmcp-client/src/oauth/resolved_store.rs:1-508](file://codex-rs/rmcp-client/src/oauth/resolved_store.rs#L1-L508)
- [codex-rs/rmcp-client/src/oauth/store_lock.rs:1-313](file://codex-rs/rmcp-client/src/oauth/store_lock.rs#L1-L313)
- [codex-rs/rmcp-client/src/oauth/test_support.rs:1-157](file://codex-rs/rmcp-client/src/oauth/test_support.rs#L1-L157)

### Streamable HTTP OAuth 传输抽象
`oauth/transport.rs` 定义 `OAuthStreamableHttpClient`，将 streamable HTTP 传输与 `OAuthRuntime` 解耦：
- 每个 post_message/get_stream 调用根据是否有 auth_token 触发初次获取或刷新。
- 首次请求成功后，如果返回 AuthRequired，会拿刚发过的 token 去刷新；刷新得到新 token 后才重试请求。
- delete_session 使用 cached access token 清理会话，不会主动刷新或旋转 refresh token。
- 该接口屏蔽了具体 `AuthorizationManager` 的内部实现，使上游只需要关心认证失败语义。

```mermaid
flowchart LR
    Call["post_message / get_stream"] --> HasToken{"是否已有 auth_token?"}
    HasToken -->|否| GetToken["runtime.get_access_token()"]
    HasToken -->|是| Send["发送请求"]
    GetToken --> Authorized{"是否取得访问令牌?"}
    Authorized -->|否| RequireAuth["AuthRequired"]
    Authorized -->|是| Send
    Send --> Response{"是否 AuthRequired?"}
    Response -->|否| Result["返回结果"]
    Response -->|是| Refresh["runtime.refresh_access_token(rejected_token)"]
    Refresh --> NewToken{"是否获得新 token?"}
    NewToken -->|是| Retry["用新 token 重试"]
    NewToken -->|否| RequireAuth
```

**图表来源**
- [codex-rs/rmcp-client/src/oauth/transport.rs:1-131](file://codex-rs/rmcp-client/src/oauth/transport.rs#L1-L131)

**章节来源**
- [codex-rs/rmcp-client/src/oauth/transport.rs:1-131](file://codex-rs/rmcp-client/src/oauth/transport.rs#L1-L131)

### 企业级 OAuth 登录
`enterprise_oauth_login.rs` 提供浏览器驱动的 enterprise OAuth 登录流程，重点在于“浏览器回调完成”和“凭据持久化”之间的时序安全：
- `EnterpriseOAuthCredentialGuard` 在删除或提交凭据前取得同一 server+issuer 的 exclusive lock。
- `delete_enterprise_oauth_tokens` 会撤销先前企业登录 attempt，并删除已存储凭证。
- `EnterpriseOAuthLoginHandle.wait()` 完成浏览器流程后不直接保存凭证，而是产出 `EnterpriseOAuthCredentials`。
- `EnterpriseOAuthCredentials.commit_if` 在当前尝试未被注销、active account/configuration 仍然匹配时，以无 await 方式落盘。
- 这避免了 logout 与 login 之间出现竞态：即使 callback 已完成，也只有在 guard 验证通过后才持久化。

```mermaid
flowchart TD
    Login["发起企业浏览器登录"] --> Handle["获取 EnterpriseOAuthLoginHandle"]
    Handle --> Complete["complete 并得到未持久化的 EnterpriseOAuthCredentials"]
    Complete --> Guard["acquire Exclusive Credential Lock"]
    Guard --> Validate{"账号和配置仍匹配?"}
    Validate -->|否| Invalidate["撤销 previous enterprise sign-in"]
    Validate -->|是| Commit["持久化到 Keyring"]
    Commit --> Notify["通知客户端刷新 runtimes"]
```

**图表来源**
- [codex-rs/rmcp-client/src/enterprise_oauth_login.rs:1-443](file://codex-rs/rmcp-client/src/enterprise_oauth_login.rs#L1-L443)

**章节来源**
- [codex-rs/rmcp-client/src/enterprise_oauth_login.rs:1-443](file://codex-rs/rmcp-client/src/enterprise_oauth_login.rs#L1-L443)

## 依赖关系分析
`codex-mcp` 对外暴露大量类型，但内部模块耦合清晰：
- `lib.rs` 集中导出公共 API。
- `runtime.rs` 组合连接、缓存、事件、认证和 elicitation。
- `connection_manager.rs` 管理连接集合与遥测。
- `rmcp_client.rs` 专注 RMCP 客户端生命周期。
- `binding.rs` 提供不可变绑定与工具调用入口。
- `mcp/mod.rs` 解析配置、计算有效服务器、构建快照。
- `server.rs` 定义有效服务器与连接身份。
- `elicitation.rs` 与 `auth_elicitation.rs` 分别处理通用 elicitation 与 `codex_apps` 认证提示。
- `sandbox_metadata.rs` 与 `trusted_access.rs` 提供安全元数据。
- `tool_request_meta.rs` 提供针对特定工具的请求元数据钩子。

```mermaid
graph LR
    Lib["lib.rs"] --> Runtime["runtime.rs"]
    Lib --> Connection["connection_manager.rs"]
    Lib --> Rmcp["rmcp_client.rs"]
    Lib --> Binding["binding.rs"]
    Lib --> Mcp["mcp/mod.rs"]
    Lib --> Server["server.rs"]
    Lib --> Elicit["elicitation.rs"]
    Lib --> AuthElic["auth_elicitation.rs"]
    Lib --> Sandbox["sandbox_metadata.rs"]
    Lib --> Trusted["trusted_access.rs"]
    Lib --> MetaHook["tool_request_meta.rs"]
```

**图表来源**
- [codex-rs/codex-mcp/src/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

**章节来源**
- [codex-rs/codex-mcp/src/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

## 性能与可观测性
- **连接复用**：`reusable_client` 与 `Shared` future 减少重复启动开销。
- **工具目录缓存**：通过 `McpToolCatalogCache` 和可选 `codex/tool-catalog-cache` 能力降低频繁枚举成本。
- **超时控制**：启动超时、工具调用超时与剩余超时计算防止长时间阻塞。
- **指标**：工具列表耗时、未命中缓存的工具获取耗时、`codex.apps.refresh.duration_ms` 等指标便于定位瓶颈。
- **连接数监控**：`LIVE_CONNECTIONS` 暴露当前活跃 MCP 连接数量。

远端连接方面的新增可观测点包括：
- MCP OAuth 存储操作的 load/save/refresh-persist telemetry。
- OAuth store lock 的 contention 与 hold duration。
- EMA 身份解析与令牌交换的详细 failure mapping。
- Headers helper 的执行状态与错误缓存。

优化建议：
- 对稳定 MCP 服务器启用工具目录缓存。
- 合理设置 `optional_mcp_startup_grace`，避免 Optional 服务器拖慢整体启动。
- 对高频工具调用复用 `PreparedMcpCall`，避免重新准备。
- 使用只读工具与只读过滤减少副作用。
- 对需要 EMA 的企业服务器，确保 OIDC metadata 可被发现，减少多次 `.well-known` 试探。
- 对 HTTP 头注入，尽量让 helper 返回稳定头，避免不必要的 401/403 刷新循环。

**章节来源**
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-200](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L200)
- [codex-rs/codex-mcp/src/binding.rs:200-537](file://codex-rs/codex-mcp/src/binding.rs#L200-L537)
- [codex-rs/rmcp-client/src/oauth/resolved_store.rs:1-508](file://codex-rs/rmcp-client/src/oauth/resolved_store.rs#L1-L508)
- [codex-rs/rmcp-client/src/oauth/store_lock.rs:1-313](file://codex-rs/rmcp-client/src/oauth/store_lock.rs#L1-L313)
- [codex-rs/rmcp-client/src/http_headers.rs:1-395](file://codex-rs/rmcp-client/src/http_headers.rs#L1-L395)

## 故障排查指南
常见问题与定位方式：
- **服务器无法启动**：查看 `StartupOutcomeError`、`McpStartupFailure` 与连接失败原因；必要时检查 `can_discover_local_stdio` 与凭据策略。
- **认证失败**：区分 OAuth、EMA、ChatGpt 托管认证；对 `codex_apps` 连接器失败，使用 `connector_auth_failure_from_tool_result` 提取认证失败元数据。
- **工具调用超时**：检查 server-level `tool_timeout` 与调用层 `requested_timeout` 的最小值。
- **权限被拒绝**：确认 `McpPermissionSource` 使用的是线程权限还是环境沙箱权限，并检查 `PermissionProfile`。
- **Elicitation 未出现**：确认 `client_mcp_extensions` 是否启用相应扩展，以及 `ElicitationRequestRouter` 是否处于开放状态。
- **沙箱策略未生效**：确认服务器是否声明 `codex/sandbox-state` 能力，以及本地 stdio 是否具备可信 CLI 路径。
- **企业 OAuth 元数据不可用**：检查 `.well-known/oauth-authorization-server` 或 `/.well-known/openid-configuration` 是否返回匹配的 issuer 与端点。
- **EMA 身份刷新无效**：确认是否有 refresh token；若无，应重新登录；若有但反复 InvalidGrant，需检查 IdP 与资源授权服务器阶段的区别。
- **HTTP 头注入失败**：检查 helper 输出是否为合法 JSON、是否包含 reserved header，以及请求是否是 same-origin POST。

参考文件：
- 认证与连接器失败处理：[codex-rs/codex-mcp/src/auth_elicitation.rs:1-200](file://codex-rs/codex-mcp/src/auth_elicitation.rs#L1-L200)
- Elicitation 路由与拒绝逻辑：[codex-rs/codex-mcp/src/elicitation.rs:200-591](file://codex-rs/codex-mcp/src/elicitation.rs#L200-L591)
- 沙箱策略与 launcher：[codex-rs/codex-mcp/src/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)
- 连接与启动错误：[codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- EMA 身份与交换：[codex-rs/rmcp-client/src/ema_identity.rs:1-283](file://codex-rs/rmcp-client/src/ema_identity.rs#L1-L283)、[codex-rs/rmcp-client/src/ema_exchange.rs:1-171](file://codex-rs/rmcp-client/src/ema_exchange.rs#L1-L171)、[codex-rs/rmcp-client/src/ema_auth.rs:1-235](file://codex-rs/rmcp-client/src/ema_auth.rs#L1-L235)
- OAuth 发现与 HTTP 头：[codex-rs/rmcp-client/src/oauth_discovery.rs:1-43](file://codex-rs/rmcp-client/src/oauth_discovery.rs#L1-L43)、[codex-rs/rmcp-client/src/http_headers.rs:1-395](file://codex-rs/rmcp-client/src/http_headers.rs#L1-L395)
- Enterprise 登录与凭据锁：[codex-rs/rmcp-client/src/enterprise_oauth_login.rs:1-443](file://codex-rs/rmcp-client/src/enterprise_oauth_login.rs#L1-L443)、[codex-rs/rmcp-client/src/oauth/store_lock.rs:1-313](file://codex-rs/rmcp-client/src/oauth/store_lock.rs#L1-L313)

**章节来源**
- [codex-rs/codex-mcp/src/auth_elicitation.rs:1-200](file://codex-rs/codex-mcp/src/auth_elicitation.rs#L1-L200)
- [codex-rs/codex-mcp/src/elicitation.rs:200-591](file://codex-rs/codex-mcp/src/elicitation.rs#L200-L591)
- [codex-rs/codex-mcp/src/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-rs/rmcp-client/src/oauth_discovery.rs:1-43](file://codex-rs/rmcp-client/src/oauth_discovery.rs#L1-L43)
- [codex-rs/rmcp-client/src/ema_identity.rs:1-283](file://codex-rs/rmcp-client/src/ema_identity.rs#L1-L283)
- [codex-rs/rmcp-client/src/ema_exchange.rs:1-171](file://codex-rs/rmcp-client/src/ema_exchange.rs#L1-L171)
- [codex-rs/rmcp-client/src/http_headers.rs:1-395](file://codex-rs/rmcp-client/src/http_headers.rs#L1-L395)
- [codex-rs/rmcp-client/src/enterprise_oauth_login.rs:1-443](file://codex-rs/rmcp-client/src/enterprise_oauth_login.rs#L1-L443)

## 结论
Codex 的 MCP 集成并非简单 JSON-RPC 封装，而是一个包含连接管理、能力协商、工具目录缓存、权限绑定、沙箱策略、可信访问、认证提示、OIDC/EMA 企业身份、出站 HTTP 头增强与凭证持久化的完整子系统。对使用者而言，最重要的原则是：
- 将 MCP 服务器视为受限外部执行能力。
- 通过 `McpConfig` 和 `McpPermissionSource` 控制权限范围。
- 使用 `SandboxState` 与可信访问上下文记录调用上下文。
- 借助 elicitation 机制处理交互式审批与认证。
- 在企业环境中依赖 OIDC 元数据发现、EMA 身份交换与 store lock，避免凭据与登录状态的竞态。
- 通过 conformance 测试保证协议兼容性与稳定性。

## 附录：MCP 服务器开发指南

### 最佳实践
- **明确能力声明**：如需接收沙箱策略，声明 `codex/sandbox-state`；不要依赖已弃用别名作为唯一入口。
- **正确处理 `_meta`**：只读取 `codex/sandbox-state`、`codex/sandbox-state-meta`、`codex/sandbox-launcher`；保留未知字段，不要反序列化后重建策略。
- **不要假设 launcher 可用**：launcher 缺失时不得回退到 PATH 搜索或无沙箱执行。
- **避免将模型参数当作 authority**：只有策略、权限文件和可信访问上下文代表授权。
- **谨慎使用只读工具**：如果工具无副作用，标注只读提示有助于服务端过滤与安全评估。
- **关注超时与取消**：长任务应支持取消令牌，避免阻塞上游调用链。

### 错误处理建议
- 对认证失败返回结构化错误，并通过 connector metadata 暴露认证原因、链接 ID 和错误动作。
- 对网络或 IO 错误区分瞬时失败与永久失败，以便上层重试或提示用户。
- 对 elicitation 请求返回明确的 `Accept`、`Decline`、`Cancel` 语义，并提供必要元数据。

### 调试技巧
- 使用 conformance 脚本运行官方 MCP 客户端合规测试，验证传输、认证、分页、SSE 帧与 keepalive。
- 查看工具目录缓存命中率与工具列表耗时指标。
- 在本地 stdio 服务器上打印收到的 `_meta`，确认 sandbox-state 与 launcher 是否按预期注入。
- 对 `codex_apps` 连接器失败，检查返回的 `is_auth_failure` 与 `error_action`，确保提示链路可恢复。
- 对企业 OAuth 服务器，使用 OIDC/WKD 元数据断言授权端点与 issuer 是否与配置一致。
- 对 HTTP 头注入类问题，先验证 helper 输出 JSON 是否包含 reserved header，再检查 same-origin 与重定向行为。

**章节来源**
- [codex-rs/codex-mcp/README.md:1-37](file://codex-rs/codex-mcp/README.md#L1-L37)
- [scripts/mcp_conformance/README.md:1-121](file://scripts/mcp_conformance/README.md#L1-L121)
- [codex-rs/codex-mcp/src/auth_elicitation.rs:1-200](file://codex-rs/codex-mcp/src/auth_elicitation.rs#L1-L200)
- [codex-rs/codex-mcp/src/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)