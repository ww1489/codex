# Search MCP 连接器与 web_run 安全策略

<cite>
**本文引用的文件**
- [search_mcp.rs](file://codex-rs/core/src/search_mcp.rs)
- [required.rs](file://codex-rs/codex-mcp/src/connection_manager/required.rs)
- [scenarios_web_search.rs](file://codex-rs/core/tests/suite/scenarios_web_search.rs)
- [tool_catalog.rs](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs)
- [mcp_tool_exposure.rs](file://codex-rs/core/src/mcp_tool_exposure.rs)
- [hook_mcp_executor.rs](file://codex-rs/core/src/hook_mcp_executor.rs)
- [lib.rs](file://codex-rs/codex-api/src/lib.rs)
- [search.rs](file://codex-rs/codex-api/src/search.rs)
- [extension.rs](file://codex-rs/ext/web-search/src/extension.rs)
- [catalog_persistence.rs](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs)
- [mod.rs](file://codex-rs/connectors/src/connector_runtime/mod.rs)
</cite>

## 目录

1. [文档目标与范围](#文档目标与范围)
2. [整体定位](#整体定位)
3. [项目结构](#项目结构)
4. [核心组件](#core-components)
5. [架构概览](#architecture-overview)
6. [详细组件分析](#detailed-component-analysis)
7. [依赖关系分析](#dependency-analysis)
8. [性能考虑](#performance-considerations)
9. [故障排查指南](#troubleshooting-guide)
10. [结论](#conclusion)

## 文档目标与范围

本说明重点解释 Search MCP 连接器的注册识别、`web_run` 工具准入判定、搜索模式与管理员策略校验，以及连接级目录缓存持久化机制。它不代替完整系统文档，而是把以下职责边界清晰呈现：

| 责任 | 负责代码 | 主要行为 |
|---|---|---|
| Search MCP 标识与路由识别 | `codex-rs/core/src/search_mcp.rs` | 识别受信任连接、匹配 `web_run` 资源或命名空间，并拒绝未配置调用 |
| 搜索策略校验 | 同上 | 根据管理员策略、客户端选择、功能标志和步骤上下文决定允许性 |
| 模型工具暴露过滤 | `codex-rs/core/src/mcp_tool_exposure.rs` | 隐藏未经策略允许的 Search MCP `web_run` 工具 |
| Hook 与直接调用前置检查 | `codex-rs/core/src/hook_mcp_executor.rs` | 在真正建立连接前拒绝非法 `web_run` 调用 |
| 必需服务器就绪检查 | `codex-rs/codex-mcp/src/connection_manager/required.rs` | 初始化期间等待必需 MCP 服务器，支持可接受缓存的跳过逻辑 |
| 目录预取与保存 | `codex-rs/connectors/src/connector_runtime/catalog_persistence.rs` | 定义连接级目录预取、初始加载和 live listing 结果存储接口 |
| Search 协议常量与动作解析 | `codex-rs/codex-api/src/search.rs` | 声明连接器 ID 与资源 URI 到 action 的解析规则 |
| 扩展侧元数据装配 | `codex-rs/ext/web-search/src/extension.rs` | 校验来源、保留已知策略字段并注入搜索会话上下文 |
| 端到端验证 | `codex-rs/core/tests/suite/scenarios_web_search.rs` | 覆盖 Search MCP 选择、策略继承和路由拒绝场景 |

**节内来源**
- [search_mcp.rs:1-113](file://codex-rs/core/src/search_mcp.rs#L1-L113)
- [required.rs:1-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L1-L71)
- [scenarios_web_search.rs:1-200](file://codex-rs/core/tests/suite/scenarios_web_search.rs#L1-L200)

## 整体定位

Search MCP 不是普通工具插件入口，而是受“受信任连接器”约束的受限通道。只有同时满足以下条件的 `web_run` 请求才可能进入 Search 工作流：

1. 来自 `CODEX_APPS_MCP_SERVER_NAME` 服务；
2. 使用连接器 ID `connector_openai_search_service`；
3. 工具名末尾为 `web_run`；
4. 资源 URI 或命名空间明确指向 `web_run`；
5. 管理员策略允许非完全禁用的网络搜索；
6. 当配置要求使用 Search MCP 时，当前模型步骤拥有 Apps 能力；
7. 必要时满足 `StandaloneWebSearch` 功能标志或原生搜索设置的一致性条件；
8. 通过 `AppsCatalogPersistence` 完成目录读取时的身份与 revision 一致校验。

```mermaid
flowchart TD
    A["外部工具调用<br/>或模型规划阶段"] --> B{"是否匹配 Search MCP"}
    B -->|否| C["按普通 MCP 工具处理"]
    B -->|是| D{"admin 策略是否禁用全部 WebSearchMode"}
    D -->|是| E["记录执行拒绝并拒绝调用"]
    D -->|否| F{"use_search_mcp 是否为 true"}
    F -->|否且明确要求 MCP| G["强制使用原生搜索或拒绝"]
    F -->|是| H{"步骤上下文是否启用 Apps"}
    H -->|否| I["拒绝 Search MCP 路由"]
    H -->|是| J{"是否需要 StandaloneWebSearch 功能"}
    J -->|缺少| K["搜索设置与功能不一致"]
    J -->|满足| L["允许 Search MCP 路由"]
```

**图表来源**
- [search_mcp.rs:22-86](file://codex-rs/core/src/search_mcp.rs#L22-L86)
- [extension.rs:200-340](file://codex-rs/ext/web-search/src/extension.rs#L200-L340)

**节内来源**
- [search_mcp.rs:1-113](file://codex-rs/core/src/search_mcp.rs#L1-L113)

## 项目结构

Search MCP 安全策略涉及四个协作层：

| 层级 | 文件 | 角色 |
|---|---|---|
| API 契约层 | `codex-rs/codex-api/src/search.rs` | 定义 `SEARCH_MCP_CONNECTOR_ID` 和资源动作解析器 |
| Core 策略层 | `codex-rs/core/src/search_mcp.rs` | 实现注册识别、策略校验、资源 URI 提取和接入判定 |
| 工具暴露层 | `codex-rs/core/src/mcp_tool_exposure.rs` | 控制模型可见性与 host-owned app 判断 |
| 调用执行层 | `codex-rs/core/src/hook_mcp_executor.rs` | 在执行 Hook MCP 前再次拦截 `web_run` |
| MCP 运行时层 | `codex-rs/codex-mcp/src/connection_manager/{required,tool_catalog}.rs` | 管理必需服务器启动与目录可用性 |
| 连接器持久化层 | `codex-rs/connectors/src/connector_runtime/catalog_persistence.rs` | 提供连接级目录预取与保存抽象 |
| 搜索扩展层 | `codex-rs/ext/web-search/src/extension.rs` | 构造发给下游搜索服务的会话上下文 |
| 测试层 | `codex-rs/core/tests/suite/scenarios_web_search.rs` | 验证模型调用策略、路由拒绝和元数据转发 |

```mermaid
graph TB
    API["API 契约<br/>连接器 ID 与资源动作"] --> STRATEGY["Core 策略<br/>is_registered_web_run"]
    STRATEGY --> EXPOSURE["工具暴露<br/>隐藏未授权 web_run"]
    STRATEGY --> EXECUTION["Hook 执行前拦截"]
    EXECUTION --> RUNTIME["MCP 运行时<br/>必需服务器验证"]
    RUNTIME --> CATALOG["工具目录<br/>稳定版本与缓存"]
    CATALOG --> PERSISTENCE["连接器持久化<br/>prefetch、load、store"]
    STRATEGY --> EXTENSION["搜索扩展<br/>上下文装配"]
    TEST["Web Search 场景测试"] --> STRATEGY
    TEST --> EXECUTION
    TEST --> EXTENSION
```

**图表来源**
- [search_mcp.rs:22-113](file://codex-rs/core/src/search_mcp.rs#L22-L113)
- [required.rs:13-67](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L13-L67)
- [catalog_persistence.rs:24-80](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L24-L80)
- [extension.rs:200-340](file://codex-rs/ext/web-search/src/extension.rs#L200-L340)
- [scenarios_web_search.rs:1-200](file://codex-rs/core/tests/suite/scenarios_web_search.rs#L1-L200)

**节内来源**
- [search_mcp.rs:1-113](file://codex-rs/core/src/search_mcp.rs#L1-L113)
- [required.rs:1-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L1-L71)
- [catalog_persistence.rs:1-81](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L1-L81)

## 核心组件

### Search MCP 标识识别

`is_registered_web_run` 是受信任 `web_run` 的第一层过滤器。它要求三点同时成立：

- 服务名为 `CODEX_APPS_MCP_SERVER_NAME`；
- 连接器 ID 等于 `SEARCH_MCP_CONNECTOR_ID`；
- 工具名称以 `web_run` 结尾。

这意味着仅凭同名工具不足以上链；连接器必须被标记为 OpenAI Search 专用连接器。

**节内来源**
- [search_mcp.rs:22-30](file://codex-rs/core/src/search_mcp.rs#L22-L30)
- [search.rs:13-15](file://codex-rs/codex-api/src/search.rs#L13-L15)

### 受信任路由识别

`registered_route_can_run_web_search` 返回一个“能否路由到 Search 式 `web_run`”的宽松信号，其判断顺序为：

1. 先尝试 `is_registered_web_run`；
2. 若失败，再调用 `can_route_to_web_run`，检查服务名、工具名及资源 URI。

`can_route_to_web_run` 还支持两种传统命名空间形状：

- `search_service.web_run`；
- `search_service__serviceN.web_run`。

只要这些命名之一与资源 URI 中的 `web_run` 动作匹配，路由就可能进入 Search 路径。

```mermaid
flowchart TD
    Start["收到 ToolInfo"] --> CheckRegistered{"注册为 Search MCP？"}
    CheckRegistered -->|是| AllowRoute["允许路由"]
    CheckRegistered -->|否| CheckResource{"资源 URI 是否为 web_run？"}
    CheckResource -->|是| AllowRoute
    CheckResource -->|否| CheckNamespace{"命名空间为 search_service 系列？"}
    CheckNamespace -->|是| AllowRoute
    CheckNamespace -->|否| DenyRoute["不允许路由"]
```

**图表来源**
- [search_mcp.rs:59-86](file://codex-rs/core/src/search_mcp.rs#L59-L86)

**节内来源**
- [search_mcp.rs:59-86](file://codex-rs/core/src/search_mcp.rs#L59-L86)
- [mcp_tool_exposure.rs:269-285](file://codex-rs/core/src/mcp_tool_exposure.rs#L269-L285)

### 资源 URI 解析

`request_resource_uri` 从工具的 `_codex_apps` 元数据中取出 `resource_uri`。它是模型可见性与路由决策之间的桥梁，使 Search MCP 不仅依赖公开工具名，还能依靠 App 服务端下发的资源路径判定真实动作。

`search_mcp_resource_action` 进一步把 `/connector/target/action` 形式的 URI 解析为字符串动作。只有当连接器段等于 `connector_openai_search_service`、目标与动作均非空且没有后续片段时，才返回对应 action。

**节内来源**
- [search_mcp.rs:37-43](file://codex-rs/core/src/search_mcp.rs#L37-L43)
- [search.rs:17-27](file://codex-rs/codex-api/src/search.rs#L17-L27)

### 搜索策略校验

`check_web_run_policy` 是唯一负责策略合性的函数，被多个调用路径复用：

1. 禁止管理员策略将 `allowed_web_search_modes` 设为全禁用；
2. 若 `use_search_mcp` 为 `false`，表示当前应使用原生搜索；
3. 若 `use_search_mcp` 为 `true`，则要求搜索模式不为禁用，且不冲突开启 `StandaloneWebSearch`。

这体现一条基本设计原则：Search MCP 与原生搜索不能在语义上互相欺骗。显式要求 MCP 时，必须同时具备合法模式和必要功能。

**节内来源**
- [search_mcp.rs:32-56](file://codex-rs/core/src/search_mcp.rs#L32-L56)
- [mcp_tool_exposure.rs:287-293](file://codex-rs/core/src/mcp_tool_exposure.rs#L287-L293)

### 模型调用接入点

`admit_model_call` 决定工具规划阶段是否需要 Core 补充 Search 元数据，返回值含义如下：

- `Ok(false)`：不是 Search MCP 路由，由常规流程处理；
- `Ok(true)`：是 Search MCP 路由，且需要 Managed 搜索流程。

它先检查注册路由，再通过 `check_web_run_policy`，最后确认 `use_search_mcp == Some(true)` 时当前步骤已启用 Apps。

**节内来源**
- [search_mcp.rs:88-101](file://codex-rs/core/src/search_mcp.rs#L88-L101)

### 直接调用前置校验

`check_raw_web_run` 保护没有正常经过模型步骤上下文的路径。它同样检查策略，并要求 `use_search_mcp` 为 `None`——因为真正的使用者应是“正在执行的模型步骤”，而不是任意外层调用。

如果校验失败，会通过 `record_execution_denied` 上报 `codex.search_mcp.execution_denied` 计数器，便于观测被拦截的误用流量。

**节内来源**
- [search_mcp.rs:103-113](file://codex-rs/core/src/search_mcp.rs#L103-L113)

### 工具暴露过滤

`filter_codex_apps_mcp_tools` 只处理 `CODEX_APPS_MCP_SERVER_NAME` 的工具，并在以下情况排除：

- 不可模型可见；
- 无连接器 ID；
- 是 Search MCP 且 `should_expose_web_run` 失败。

其中 `is_search_web_run` 要求连接器已经注册为 Search MCP，并且该服务器 source 被识别为 host-owned apps。这使得用户无法通过普通工具发现绕过策略的 `web_run` 路径。

**节内来源**
- [mcp_tool_exposure.rs:256-293](file://codex-rs/core/src/mcp_tool_exposure.rs#L256-L293)

### 必需服务器验证

`validate_required_servers` 保证启动期间能够访问必需的 MCP 服务器。它的语义是：

- 若服务器未初始化，加入启动失败列表；
- 若服务器接受缓存目录，并且已有可用缓存，则跳过实时检测；
- 否则尝试获取底层连接；
- 最终汇总所有失败服务器信息并产生错误。

这种“允许缓存”的判断与工具目录层的 `allows_cached_startup`、`cached_startup_tools` 配合，避免在没有网络能力的上下文中阻断启动。

```mermaid
sequenceDiagram
    participant Manager as "连接管理器"
    participant View as "服务器视图"
    participant Client as "底层客户端"
    Manager->>Manager: 记录必需服务器数量
    loop 遍历 required_servers
        Manager->>View: 查询已注册视图
        alt 未注册
            Manager->>Manager: 收集 McpStartupFailure
        else 已注册
            View-->>Manager: allows_cached_startup 与缓存状态
            alt 可跳过实时启动
                Note over Manager: 直接使用有效缓存
            else 需要验证
                Manager->>Client: 获取连接
                Client-->>Manager: Ok 或 StartupOutcomeError
            end
        end
    end
    Manager->>Manager: 汇总失败并决定是否报错
```

**图表来源**
- [required.rs:14-67](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L14-L67)

**节内来源**
- [required.rs:1-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L1-L71)

### 目录预取与保存接口

`AppsCatalogPersistence<T>` 描述了一个连接级别的目录持久化后端。对外暴露的六个关键点包括：

| 方法 | 用途 |
|---|---|
| `discovery_revision` | 捕获 discovery 输入，固定目的地可返回默认 revision |
| `prefetch` | 在 MCP 启动前开始有界读取 |
| `load` | 返回初始快照，多个读者共享同一个 load 结果 |
| `load_server_info` | 独立于工具快照的服务状态信息 |
| `store` | 提交 live listing 成功后的目录快照 |
| trait 泛型 | 承载具体 connector payload |

`ConnectorRuntime::with_persistence` 让调用方注入实现，而磁盘或空实现作为可选实现供 ConnectorRuntime 使用。这个抽象确保 Search MCP 的 catalog 不是只在内存中存在，而是在合适时机落盘并由 revision 唯一标识。

```mermaid
classDiagram
    class AppsCatalogPersistence {
        +discovery_revision(identity, mcp)
        +prefetch(identity, mcp, revision)
        +load(identity, mcp, revision)
        +load_server_info(identity, mcp)
        +store(identity, mcp, revision, server_info, snapshot)
    }

    class ConnectorRuntime {
        +with_persistence(persistence)
        -persistence
    }

    class NoopPersistence {
        +prefetch(...)
        +load(...)
        +store(...)
    }

    class DiskPersistence {
        +load(...)
        +store(...)
    }

    ConnectorRuntime --> AppsCatalogPersistence : "持有"
    NoopPersistence ..|> AppsCatalogPersistence
    DiskPersistence ..|> AppsCatalogPersistence
```

**图表来源**
- [catalog_persistence.rs:24-80](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L24-L80)
- [mod.rs:164-194](file://codex-rs/connectors/src/connector_runtime/mod.rs#L164-L194)

**节内来源**
- [catalog_persistence.rs:1-81](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L1-L81)
- [mod.rs:164-194](file://codex-rs/connectors/src/connector_runtime/mod.rs#L164-L194)

### 搜索扩展中的上下文装配

`search_mcp_context` 负责把调用侧传入的受信任信息转换为下游搜索服务的会话上下文。它保留的受控关键字包括：

- `mode`；
- `is_web_access_restricted`；
- `session_persistent`；
- `require_durable_session`；
- 可选的 `session_ttl_seconds`、`session_expires_at`、`blocked_domains`；
- 合并后的 `allowed_domains`。

域名来源优先级遵循一项重要语义：若调用方显式传入空列表，则明确表示拒绝任何域；否则优先采用 Core 的配置项，再回退到上游传入值。

工具参数进入此处之前，`WebSearchExtension` 会校验三件事：

1. 服务名必须是 `CODEX_APPS_MCP_SERVER_NAME`；
2. 连接器 ID 必须为 `SEARCH_MCP_CONNECTOR_ID`；
3. 工具名必须以 `web_run` 结尾；
4. 可选的 `_codex_apps.resource_uri` 动作必须仍为 `web_run`。

这一双重校验防止上游工具伪装成受信任的 Search MCP 工具。

**节内来源**
- [extension.rs:200-340](file://codex-rs/ext/web-search/src/extension.rs#L200-L340)
- [search.rs:17-27](file://codex-rs/codex-api/src/search.rs#L17-L27)

### 测试场景覆盖

`scenarios_web_search.rs` 验证的关键行为包括：

| 场景 | 断言目标 |
|---|---|
| 文献搜索与打开 | 模型可在 Standalone Web Search 模式下编排查询与页面操作 |
| Search MCP 选择 | 可通过 `use_search_mcp = true` 切换 MCP 搜索 |
| 发出步骤策略继承 | 子线程继承父线程的权限与搜索配置，但不继承不受限的网络访问 |
| 路由拒绝 | 非预期 action 的 Search MCP 调用不应发送实际请求并记录拒绝指标 |
| 模型工具 schema 一致性 | `web.run` 参数的 schema 使用快照断言保持一致 |

其中 `search_mcp_builder` 固定了以下状态：

- `use_search_mcp` 为 `true`；
- `web_search_mode` 为 `Cached`；
- `web_search_config` 包含 allowed domains；
- `StandaloneWebSearch` 被禁用。

这保证 Search MCP 测试不会被原生搜索路径污染。

**节内来源**
- [scenarios_web_search.rs:1-200](file://codex-rs/core/tests/suite/scenarios_web_search.rs#L1-L200)

## 架构概览

下图展示一次模型驱动的 Search MCP `web_run` 请求所经过的主要边界。

```mermaid
sequenceDiagram
    participant Model as "模型工具规划"
    participant Exposure as "MCP 工具暴露"
    participant Strategy as "Search MCP 策略"
    participant Executor as "Hook MCP 执行器"
    participant MCP as "MCP 运行时与连接"
    participant Catalog as "工具目录"
    participant Persistence as "AppsCatalogPersistence"

    Model->>Exposure: 收集模型可见工具
    Exposure->>Strategy: 判断是否暴露 web_run
    Strategy-->>Exposure: 允许或隐藏
    Model->>Executor: 调度 web_run
    Executor->>Executor: can_route_to_web_run 判断
    Executor->>Strategy: check_raw_web_run 前置校验
    Executor->>MCP: 准备并执行调用
    MCP->>Catalog: 获取稳定目录版本
    Catalog->>Persistence: load 或 prefetch
    Persistence-->>Catalog: 已存在的目录快照
    Catalog-->>MCP: 可用于执行的工具
    MCP-->>Model: web_run 结果
```

**图表来源**
- [mcp_tool_exposure.rs:256-293](file://codex-rs/core/src/mcp_tool_exposure.rs#L256-L293)
- [hook_mcp_executor.rs:22-120](file://codex-rs/core/src/hook_mcp_executor.rs#L22-L120)
- [required.rs:14-67](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L14-L67)
- [tool_catalog.rs:110-200](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L110-L200)
- [catalog_persistence.rs:24-80](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L24-L80)

## 详细组件分析

### 组件一：Search MCP 准入与拒绝判定

#### 判定流程

`admit_model_call` 是最贴近模型规划的核心入口。它返回的是 Core “是否应当供应搜索元数据”的开关，而不是简单的 allow/deny。

```mermaid
flowchart TD
    Input["admit_model_call(turn, tool)"] --> Match{"registered_route_can_run_web_search"}
    Match -->|否| ReturnFalse["返回 false"]
    Match -->|是| Policy["check_web_run_policy"]
    Policy --> Managed{"use_search_mcp == true"}
    Managed -->|是| AppsEnabled{"apps_enabled"}
    AppsEnabled -->|否| Error["报错：Apps MCP 已禁用"]
    AppsEnabled -->|是| ReturnManaged["返回 true"]
    Managed -->|否| ReturnManaged
```

**图表来源**
- [search_mcp.rs:88-101](file://codex-rs/core/src/search_mcp.rs#L88-L101)

#### 判定维度

| 判定维度 | 数据来源 | 违规后果 |
|---|---|---|
| 连接器身份 | `ToolInfo.server_name`、`connector_id`、工具名 | 不进入 Search 策略分支 |
| 资源动作 | `resource_uri` 或命名空间 | 视为普通工具或拒绝 |
| 管理员策略 | `allowed_web_search_modes` | 报告 Web search is disabled by admin policy |
| 客户端模式选择 | `use_search_mcp` | 要求原生搜索或继续检查模式 |
| 搜索模式 | `web_search_mode.value()` | 报告 Web search is disabled |
| 功能一致性 | `Feature::StandaloneWebSearch` | 报告搜索设置要求原生搜索 |
| Steps 能力 | `apps_enabled()` | 报告 Apps MCP is disabled |
| 直接调用合法性 | `use_search_mcp.is_none()` | 报告 Search MCP requires an executing model step |

**节内来源**
- [search_mcp.rs:22-113](file://codex-rs/core/src/search_mcp.rs#L22-L113)

### 组件二：MCP 连接管理器中的必需服务器验证

`validate_required_servers` 的职责是防止缺失关键 MCP 服务导致会话处于不完整状态。它对每个 `required_servers` 条目依次执行：

1. 检查视图是否存在；
2. 如存在且接受缓存目录且有可用缓存，则跳过连接探测；
3. 否则尝试获取连接并记录错误；
4. 最终汇总所有失败原因。

错误消息会拼接所有服务器的名称与具体错误文本，便于定位是哪一部分 MCP 初始化失败。

```mermaid
flowchart TD
    Start["validate_required_servers"] --> Init["记录必需服务器数"]
    Init --> Loop{"还有 required_servers？"}
    Loop -->|无| FailCheck{"failures 是否为空？"}
    Loop -->|有| GetView["查找服务器视图"]
    GetView --> Found{"找到？"}
    Found -->|否| AddFailure["添加缺失 MCP 错误"]
    Found -->|是| CachedCheck{"allows_cached_startup<br/>且有缓存？"}
    CachedCheck -->|是| NextServer["处理下一个"]
    CachedCheck -->|否| GetConn["获取底层连接"]
    GetConn --> ConnResult{"连接成功？"}
    ConnResult -->|否| AddFailure
    ConnResult -->|是| NextServer
    NextServer --> Loop
    FailCheck -->|是| Ok["返回成功"]
    FailCheck -->|否| Err["组装错误并返回"]
```

**图表来源**
- [required.rs:14-67](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L14-L67)

**节内来源**
- [required.rs:1-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L1-L71)

### 组件三：工具目录稳定版本与缓存

`stable_catalog_revisions` 在连接启动过程中决定是否可以跳过不稳定状态，并收集可发布的目录修订。它与 `record_startup_readiness` 共同构成可观测性基础，输出以下关键字段：

- 服务器名；
- 阶段；
- startup_pending；
- cache_eligible；
- required；
- explicitly_required。

当某个非 `codex_apps` 的连接处于关闭或未就绪状态，且不属于必需服务器或必需插件时，它会跳过该服务器，避免因无关连接阻塞稳定目录发布。

**节内来源**
- [tool_catalog.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L1-L200)

### 组件四：Hook MCP 执行器中的二次安全检查

Hook MCP 执行器会在调用真正建立之前再次确认路由安全性，这一点非常重要。即使工具已被上层暴露，它也执行：

1. `can_route_to_web_run` 校验 server、tool 和 metadata 资源 URI；
2. `check_raw_web_run` 校验策略和步骤上下文；
3. 若 prepared 工具仍然命中 Search MCP 路由，再重复一次 `registered_route_can_run_web_search` 和 `check_raw_web_run`。

这样做的防御目的是防止工具清单刷新后，prepare 结果发生变化，造成策略与调用对象不再同步。

**节内来源**
- [hook_mcp_executor.rs:22-120](file://codex-rs/core/src/hook_mcp_executor.rs#L22-L120)

### 组件五：搜索扩展中的元数据安全

`search_mcp_context` 不接受整个 incoming map，而是显式构建 policy object，再白名单拷贝少量受控字段。这种“先白名单、再合并”的方式降低了恶意上游篡改搜索策略的可能性。

`allowed_domains` 的处理尤为关键：

| 场景 | 期望行为 |
|---|---|
| Core 未配置 domain | 沿用上游允许域 |
| Core 配置为空列表 | 仍沿用上游允许域 |
| 上游传入空列表 | 显式拒绝所有域 |
| 上游传入非空列表 | 使用该列表覆盖 |
| 两者都有 | 上游显式列表优先 |

**节内来源**
- [extension.rs:200-340](file://codex-rs/ext/web-search/src/extension.rs#L200-L340)

## 依赖关系分析

Search MCP 策略对 API 层、Core 策略层、Hook 执行层、MCP 运行层和连接器持久化层均有依赖。

```mermaid
graph LR
    SEARCH_RS["search_mcp.rs"] --> CONNECTORS["connector runtime"]
    SEARCH_RS --> PROTOCOL["web_search_mode"]
    SEARCH_RS --> FEATURE["StandaloneWebSearch"]
    SEARCH_RS --> CONFIG["Config"]
    SEARCH_RS --> TURN["TurnContext"]
    EXPOSURE["mcp_tool_exposure.rs"] --> SEARCH_RS
    EXECUTOR["hook_mcp_executor.rs"] --> SEARCH_RS
    REQUIRED["required.rs"] --> RUNTIME["MCP Runtime"]
    REQUIRED --> CATALOG["tool_catalog.rs"]
    EXTENSION["ext/web-search/extension.rs"] --> SEARCH_API["codex-api/search.rs"]
    EXTENSION --> SEARCH_RS
```

**图表来源**
- [search_mcp.rs:1-113](file://codex-rs/core/src/search_mcp.rs#L1-L113)
- [mcp_tool_exposure.rs:256-293](file://codex-rs/core/src/mcp_tool_exposure.rs#L256-L293)
- [hook_mcp_executor.rs:22-120](file://codex-rs/core/src/hook_mcp_executor.rs#L22-L120)
- [required.rs:1-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L1-L71)
- [extension.rs:200-340](file://codex-rs/ext/web-search/src/extension.rs#L200-L340)

### 主要依赖与耦合特征

| 方向 | 耦合性质 | 风险与建议 |
|---|---|---|
| `search_mcp.rs` → `Config` | 配置读取 | 应保持策略函数的纯检查风格，新增条件时也应在 `check_web_run_policy` 中集中表达 |
| `search_mcp.rs` → ToolInfo | 强类型输入 | 避免通过工具名猜测业务；应继续依赖 `connector_id` 和 `resource_uri` |
| `mcp_tool_exposure.rs` → `search_mcp.rs` | 工具可见性耦合 | 策略变更后需重新审视模型可见工具集合 |
| `hook_mcp_executor.rs` → `search_mcp.rs` | 执行前安全复验 | 保持 prepare 后再校验，避免动态刷新引入时序差异 |
| `extension.rs` → codex-api/search.rs | 协议绑定 | 资源 URI 解析应始终使用 `search_mcp_resource_action` |
| `required.rs` → connection_manager | 启动阶段耦合 | 不要因缓存存在而忽略必需服务语义 |
| `catalog_persistence.rs` → connectors | 持久化抽象 | 新增后端时应同时实现 `discovery_revision`、`prefetch`、`load`、`store` |

**节内来源**
- [search_mcp.rs:1-113](file://codex-rs/core/src/search_mcp.rs#L1-L113)
- [mcp_tool_exposure.rs:256-293](file://codex-rs/core/src/mcp_tool_exposure.rs#L256-L293)
- [hook_mcp_executor.rs:22-120](file://codex-rs/core/src/hook_mcp_executor.rs#L22-L120)
- [required.rs:1-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L1-L71)
- [catalog_persistence.rs:1-81](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L1-L81)

## 性能考虑

Search MCP 路径的性能敏感点不在策略计算本身，而在目录获取与连接稳定性：

1. **策略开销低**  
   `is_registered_web_run`、`check_web_run_policy` 和 `request_resource_uri` 只做轻量比较和 JSON 元数据访问，不构成显著热点。

2. **工具列表刷新具有通知判断**  
   `stable_catalog_revisions` 会区分是否需要实时刷新，并在非 `codex_apps` 且处于失败态时跳过相关服务器，有助于减少不必要重试。

3. **缓存可降低启动延迟**  
   `validate_required_servers` 与 `allows_cached_startup` 合作，使已有可信目录的情况不再阻塞必需服务验证。

4. **目录预取可并行化**  
   `prefetch` 在 MCP 启动前触发，`load` 可共享同一异步任务，从而避免多个读者重复拉取相同目录。

5. **写入应保持发布顺序**  
   `store` 的设计明确说明 Core 会按发布顺序加锁提交远程写入，这是保证 revision 一致性的关键前提。

建议后续优化方向：

- 在 `stale or closing` 连接下提前返回，减少无效 `stable_catalog_revisions` 等待；
- 对拒绝的 `web_run` 直接早返回，不调用后端目录；
- 扩展 `AppsCatalogPersistence` 指标，追踪 `prefetch` miss、`store` 耗时和网络错误；
- 在测试中继续保留 schema 与请求历史快照，避免工具定义变更破坏 Search MCP 行为。

**节内来源**
- [required.rs:14-67](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L14-L67)
- [tool_catalog.rs:110-200](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L110-L200)
- [catalog_persistence.rs:24-80](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L24-L80)

## 故障排查指南

### Search MCP 被管理员策略拒绝

现象：请求在未到达 MCP 之前就失败，或显示 Web search 相关错误。

排查步骤：

1. 检查管理员配置的 `allowed_web_search_modes`；
2. 确认没有被全部设置为 `Disabled`；
3. 检查 `use_search_mcp` 是否与 `web_search_mode` 一致；
4. 如果启用了 `StandaloneWebSearch`，确认 Search MCP 模式不被认为与其冲突；
5. 查看是否有 `codex.search_mcp.execution_denied` 遥测计数上升。

关键入口：`check_web_run_policy` 与 `record_execution_denied`。

**节内来源**
- [search_mcp.rs:32-56](file://codex-rs/core/src/search_mcp.rs#L32-L56)
- [search_mcp.rs:103-113](file://codex-rs/core/src/search_mcp.rs#L103-L113)

### 模型步骤未启用 Apps 能力

现象：Search MCP 路由未被接受，报告 Apps MCP 已禁用。

原因：`use_search_mcp == Some(true)` 时，`admit_model_call` 要求当前步骤通过 `apps_enabled()`。

修复方式：

- 确保当前模型步骤属于已启用 Apps 的执行上下文；
- 检查会话创建时是否正确安装 Search 扩展；
- 不要在非必要路径强行设置 `use_search_mcp = true`。

**节内来源**
- [search_mcp.rs:88-101](file://codex-rs/core/src/search_mcp.rs#L88-L101)

### 路由与 resource URI 不匹配

现象：Search MCP 工具未被模型发现，或 hook 调用被拒绝。

原因：

- 工具名不以 `web_run` 结尾；
- 资源 URI 中的 action 不是 `web_run`；
- 命名空间不符合 `search_service` 或 `search_service__service*` 格式；
- `resource_uri` 解析器无法获得三段 URL。

排查建议：

- 使用 `search_mcp_resource_action` 统一解析 URI；
- 检查 `_codex_apps.resource_uri` 是否包含正确 action；
- 参考 `scenarios_web_search.rs` 中 mount_search_mcp 的挂载方式。

**节内来源**
- [search_mcp.rs:59-86](file://codex-rs/core/src/search_mcp.rs#L59-L86)
- [search.rs:17-27](file://codex-rs/codex-api/src/search.rs#L17-L27)
- [scenarios_web_search.rs:180-230](file://codex-rs/core/tests/suite/scenarios_web_search.rs#L180-L230)

### 必需 MCP 服务器启动失败

现象：会话初始化失败，消息包含 required MCP servers failed to initialize。

原因：

- 服务器未在连接集中注册；
- 底层客户端未就绪；
- `allows_cached_startup` 为假，但无缓存可用；
- 启动过程被取消或报出 `StartupOutcomeError`。

排查建议：

- 增加 session_init.required_mcp_wait span 的可观测标签；
- 检查缓存目录是否在 `accepts_cached_tools` 判定下有效；
- 对比 `validate_required_servers` 汇总的错误详情。

**节内来源**
- [required.rs:14-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L14-L71)

### Domain allowlist 行为异常

现象：`allowed_domains` 未按预期继承或被清空。

核心规则回顾：

- 上游显式传入空列表会彻底拒绝所有域；
- Core 配置的 domain 仅在未被显式空列表阻止时使用；
- 两者都存在时，上游显式非空列表优先。

排查步骤：

- 检查 upstream incoming 的 `allowed_domains` 是否是空数组；
- 检查 Search MCP 设置的 `allowed_domains` 是否为空列表；
- 对比 `search_mcp_context` 的策略输出。

**节内来源**
- [extension.rs:234-300](file://codex-rs/ext/web-search/src/extension.rs#L234-L300)

### 目录预取未生效

现象：首次会话较慢，或 live listing 后目录未持久化。

原因：

- 未通过 `with_persistence` 注入后端；
- `discovery_revision` 返回 `None` 使当前请求跳过持久化；
- `load` 返回 None 被视为miss；
- `store` 尚未被调用，或 publication order 中尚未轮转写操作。

排查建议：

- 确认持久化后端实现了 `load` 和 `store`；
- 对固定目的地后端使用默认 revision；
- 在 store 中记录 `server_info`、revision 和快照大小；
- 使用单元测试验证 `AppsCatalogPersistence` 的行为，如 `core/tests/suite/apps_catalog_persistence.rs` 所采用的方式。

**节内来源**
- [catalog_persistence.rs:24-80](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L24-L80)
- [mod.rs:164-194](file://codex-rs/connectors/src/connector_runtime/mod.rs#L164-L194)

## 结论

Search MCP 是一个以“受信任连接器 + 受限路由 + 多阶段策略”为核心的安全通道。仓库当前的证据支持以下事实：

1. Search MCP 通过连接器名、连接器 ID 和工具名组合进行严格识别；
2. `web_run` 路由既可以来自注册过的 Search MCP 连接器，也可以来自特定命名空间与资源 URI；
3. `check_web_run_policy` 是管理员策略、客户端模式选择和功能标志的统一校验点；
4. `admit_model_call` 返回的是模型侧元数据供给开关，而非单纯放行；
5. `check_raw_web_run` 对未走正常模型步骤上下文的路径进行兜底保护，并通过计数器记录拒绝事件；
6. 工具暴露层只对 host-owned apps 且策略允许的 Search MCP `web_run` 暴露；
7. Hook MCP 执行器在 prepare 之后重新校验 Search MCP 路由，避免目录刷新引发的状态漂移；
8. 必需服务器验证支持缓存目录跳过，并以集合错误形式报告初始化失败；
9. `AppsCatalogPersistence` 提供了连接级目录预取、读取与服务信息和快照保存接口；
10. 搜索扩展以白名单方式装配下游上下文，并将上游显式空域名列表解释为明确拒绝。

如果要扩展该安全面，建议新增的每个条件都集中在 `check_web_run_policy` 中评估，保持 Resource URI 和行为判定与 `search_mcp_resource_action` 保持一致，并为新的目录持久化后端补充单元测试。

**节内来源**
- [search_mcp.rs:1-113](file://codex-rs/core/src/search_mcp.rs#L1-L113)
- [mcp_tool_exposure.rs:256-293](file://codex-rs/core/src/mcp_tool_exposure.rs#L256-L293)
- [hook_mcp_executor.rs:22-120](file://codex-rs/core/src/hook_mcp_executor.rs#L22-L120)
- [required.rs:1-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L1-L71)
- [extension.rs:200-340](file://codex-rs/ext/web-search/src/extension.rs#L200-L340)
- [catalog_persistence.rs:1-81](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L1-L81)
- [scenarios_web_search.rs:1-200](file://codex-rs/core/tests/suite/scenarios_web_search.rs#L1-L200)