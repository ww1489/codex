# MCP 协议规范

<cite>
**本文引用的文件**   
- [codex-rs/codex-mcp/src/lib.rs](file://codex-rs/codex-mcp/src/lib.rs)
- [codex-rs/codex-mcp/src/connection_manager.rs](file://codex-rs/codex-mcp/src/connection_manager.rs)
- [codex-rs/codex-mcp/src/connection_manager/required.rs](file://codex-rs/codex-mcp/src/connection_manager/required.rs)
- [codex-rs/codex-mcp/src/connection_manager/catalog_telemetry.rs](file://codex-rs/codex-mcp/src/connection_manager/catalog_telemetry.rs)
- [codex-rs/codex-mcp/src/client_capabilities.rs](file://codex-rs/codex-mcp/src/client_capabilities.rs)
- [codex-rs/codex-mcp/src/rmcp_client.rs](file://codex-rs/codex-mcp/src/rmcp_client.rs)
- [codex-rs/codex-mcp/src/binding.rs](file://codex-rs/codex-mcp/src/binding.rs)
- [codex-rs/codex-mcp/src/tools.rs](file://codex-rs/codex-mcp/src/tools.rs)
- [codex-rs/core/src/search_mcp.rs](file://codex-rs/core/src/search_mcp.rs)
- [codex-rs/core/src/mcp_tool_exposure.rs](file://codex-rs/core/src/mcp_tool_exposure.rs)
- [codex-rs/core/src/mcp_tool_call.rs](file://codex-rs/core/src/mcp_tool_call.rs)
- [codex-rs/connectors/src/connector_runtime/mod.rs](file://codex-rs/connectors/src/connector_runtime/mod.rs)
- [codex-rs/connectors/src/connector_runtime/catalog_persistence.rs](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs)
- [codex-rs/codex-api/src/search.rs](file://codex-rs/codex-api/src/search.rs)
- [codex-rs/core/tests/suite/scenarios_web_search.rs](file://codex-rs/core/tests/suite/scenarios_web_search.rs)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [Web Search 工具准入控制](#web-search-工具准入控制)
7. [连接级 Catalog 预取与 Discovery Revision](#连接级-catalog-预取与-discovery-revision)
8. [依赖关系分析](#依赖关系分析)
9. [性能与资源特性](#性能与资源特性)
10. [故障排查指南](#故障排查指南)
11. [版本兼容性与迁移指南](#版本兼容性与迁移指南)
12. [结论](#结论)

## 简介
本仓库中的 `codex-rs/codex-mcp` 是 Codex 对 Model Context Protocol（MCP）的客户端运行时实现。它负责：
- 管理一个或多个 MCP 服务器的连接生命周期；
- 协商协议模式、能力与扩展；
- 列出工具与资源，并调用工具；
- 提供事件订阅流；
- 为模型暴露经过命名规范化、权限过滤和沙箱元数据增强的工具定义；
- 在失败时进行重试、回退与资源清理；
- 通过一致性测试覆盖官方 MCP 客户端规约；
- 以 connector 标识和资源 URI 约束限定受信任的 Web Search 工具调用入口。

该实现不直接定义 MCP 协议消息格式，而是基于上游 `rmcp` 库和 `codex_rmcp_client` 提供的 RMCP 抽象完成握手、能力协商、工具列表、工具调用和资源访问。同时，搜索相关的准入判定逻辑位于 `codex-rs/core`，用于在进入真实工具执行前完成策略校验和资源路由匹配。

## 项目结构
`codex-mcp` crate 按职责划分模块：
- `lib.rs`：对外公开 API、类型别名与子模块组织；
- `connection_manager.rs`：聚合多个服务器连接、启动状态、工具过滤与视图，并通过内部路径引入 `catalog_telemetry`、`network_policy`、`required`、`resources`、`startup`、`status`、`tool_catalog` 等子模块；
- `required.rs`：`validate_required_servers`，对声明为 required 的服务器进行缓存优先的启动就绪校验；
- `catalog_telemetry.rs`：面向原始工具定义的隐私安全尺寸遥测；
- `client_capabilities.rs`：从宿主端裁剪并投影可信扩展；
- `rmcp_client.rs`：单个 RMCP 客户端启动、初始化、工具发现、错误分类与缓存；
- `binding.rs`：面向上层的不可变绑定、已准备调用、权限来源与工具执行入口；
- `tools.rs`：工具元数据、名称规范化与过滤。

```mermaid
graph TB
    Lib["lib.rs<br/>对外 API 与模块导出"]
    ConnMgr["connection_manager.rs<br/>连接集合、启动状态、视图"]
    Required["required.rs<br/>validate_required_servers"]
    CatalogTelemetry["catalog_telemetry.rs<br/>原始工具定义尺寸遥测"]
    ClientCaps["client_capabilities.rs<br/>扩展能力裁剪"]
    RmcpCli["rmcp_client.rs<br/>RMCP 客户端启动、初始化、工具发现"]
    Binding["binding.rs<br/>不可变绑定、已准备调用、工具执行"]
    Tools["tools.rs<br/>工具元数据、过滤、命名规范化"]
    CoreSearch["core/search_mcp.rs<br/>web_run 准入判定与策略检查"]
    ConnectorRuntime["connectors/connector_runtime<br/>Catalog 预取与 Discovery Revision"]
    SearchApi["codex-api/search.rs<br/>SEARCH_MCP_CONNECTOR_ID 与 URI 解析"]

    Lib --> ConnMgr
    Lib --> ClientCaps
    Lib --> RmcpCli
    Lib --> Binding
    Lib --> Tools
    ConnMgr --> Required
    ConnMgr --> CatalogTelemetry
    CoreSearch --> ConnMgr
    ConnectorRuntime --> Required
    CoreSearch --> SearchApi
```

**图表来源**
- [codex-rs/codex-mcp/src/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [codex-rs/codex-mcp/src/connection_manager.rs:1-40](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L40)
- [codex-rs/codex-mcp/src/connection_manager/required.rs:12-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L12-L71)
- [codex-rs/core/src/search_mcp.rs:1-113](file://codex-rs/core/src/search_mcp.rs#L1-L113)
- [codex-rs/codex-api/src/search.rs:8-20](file://codex-rs/codex-api/src/search.rs#L8-L20)
- [codex-rs/connectors/src/connector_runtime/catalog_persistence.rs:29-81](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L29-L81)

**章节来源**
- [codex-rs/codex-mcp/src/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

## 核心组件
- **McpBinding**：封装一组连接、可用工具、已准备调用和权限上下文，是上层调用 MCP 工具的不可变入口。
- **McpConnectionSet**：维护多个 MCP 服务器的连接视图、启动状态、工具过滤、刷新策略、必需服务器列表和事件流连接。
- **AsyncManagedClient / ManagedClientStartup**：封装单个 RMCP 客户端的异步启动、初始化、工具列表获取、错误分类与回退。
- **PreparedMcpCall**：绑定到具体服务器、工具、目录快照、超时和权限来源的可执行调用。
- **ToolInfo**：面向模型的可见工具元数据，包含原始工具定义、可调用名称、命名空间和可选连接器信息。
- **AppsDiscoveryRevision**：以固定字节序列标记一次 initial load 或 live listing 的发现输入，使持久化后端可以按 revision 区分写入目标。
- **AppsCatalogPersistence**：连接级 Catalog 持久化的统一后端契约，提供 `discovery_revision`、`prefetch`、`load`、`load_server_info` 与 `store`。

**章节来源**
- [codex-rs/codex-mcp/src/binding.rs:1-120](file://codex-rs/codex-mcp/src/binding.rs#L1-L120)
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-200](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L200)
- [codex-rs/connectors/src/connector_runtime/catalog_persistence.rs:29-81](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L29-L81)

## 架构总览
Codex MCP 运行时采用分层架构：
- 上层使用 `McpBinding` 获取工具列表或发起工具调用；
- 连接管理器根据配置、协议模式和认证策略选择或复用连接，并对 required 服务器执行缓存优先的验证；
- RMCP 客户端负责建立传输、发送 initialize、处理 server info、列出工具和缓存结果；
- 工具元数据在返回给模型前进行命名规范化、过滤和插件归属标注；
- 连接级 Catalog 通过 `AppsCatalogPersistence` 完成 discovery revision 捕获、host 侧预取以及 live listing 成功后保存；
- 搜索相关入口由 Core 层基于 connector_id 和资源 URI 做准入控制，避免未经授权的 web_run 调用进入执行流程；
- 资源与事件通过独立通道访问，并与连接集生命周期解耦。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Binding as "McpBinding"
    participant ConnMgr as "McpConnectionSet"
    participant Required as "required.validate_required_servers"
    participant RmcpCli as "AsyncManagedClient"
    participant Core as "search_mcp"
    participant Server as "MCP 服务器"

    Caller->>Binding: 查询工具或准备调用
    Binding->>ConnMgr: 获取已发布工具/资源
    ConnMgr->>Required: validate_required_servers
    Required-->>ConnMgr: 允许使用 cached_startup_tools 或直接等待
    ConnMgr->>RmcpCli: 获取或启动客户端
    RmcpCli->>Server: 发送 initialize
    Server-->>RmcpCli: 返回 server info 与能力
    RmcpCli->>Server: 请求 tools/list
    Server-->>RmcpCli: 返回工具列表
    RmcpCli-->>ConnMgr: 缓存工具与元数据
    Core->>Core: admit_model_call / check_web_run_policy / can_route_to_web_run
    Core-->>Caller: 放行或记录执行拒绝指标
    ConnMgr-->>Binding: 返回模型可见工具
    Binding-->>Caller: 暴露工具元数据
```

**图表来源**
- [codex-rs/codex-mcp/src/connection_manager/required.rs:17-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L17-L71)
- [codex-rs/core/src/search_mcp.rs:84-113](file://codex-rs/core/src/search_mcp.rs#L84-L113)
- [codex-rs/codex-mcp/src/rmcp_client.rs:300-600](file://codex-rs/codex-mcp/src/rmcp_client.rs#L300-L600)

## 详细组件分析

### 连接建立与握手流程
连接建立由 `AsyncManagedClient` 驱动，关键步骤如下：
1. 构造 `ManagedClientStartup`，携带服务器配置、认证信息、协议模式、扩展能力和取消令牌；
2. 调用 `make_rmcp_client` 创建底层 RMCP 客户端；
3. 在启动超时内执行 `start_server_task`，完成初始化、工具列表拉取、Codex Apps 工具适配和缓存；
4. 将 `startup_complete` 标记为已完成，并把启动结果包装为共享 Future；
5. 对 Codex Apps 服务器启用后台重连机制，并在恢复后发布就绪状态。

```mermaid
flowchart TD
    Start["开始构建 AsyncManagedClient"] --> BuildStartup["构建 ManagedClientStartup"]
    BuildStartup --> CreateClient["创建底层 RmcpClient"]
    CreateClient --> TimeoutCheck{"启动是否超时？"}
    TimeoutCheck -->|是| FailTimeout["返回启动失败"]
    TimeoutCheck -->|否| StartTask["执行 start_server_task"]
    StartTask --> Initialize["发送 initialize 并接收 server info"]
    Initialize --> ListTools["调用 tools/list 获取工具"]
    ListTools --> AdaptTools["适配 Codex Apps 或普通工具"]
    AdaptTools --> Cache["写入工具缓存或目录快照"]
    Cache --> MarkComplete["标记 startup_complete"]
    MarkComplete --> AppsReconnect{"是否为 Codex Apps 服务器？"}
    AppsReconnect -->|是| BackgroundRetry["注册后台重连"]
    AppsReconnect -->|否| Ready["返回 ManagedClient"]
    BackgroundRetry --> Ready
    FailTimeout --> End(["结束"])
    Ready --> End
```

**图表来源**
- [codex-rs/codex-mcp/src/rmcp_client.rs:300-600](file://codex-rs/codex-mcp/src/rmcp_client.rs#L300-L600)

**章节来源**
- [codex-rs/codex-mcp/src/rmcp_client.rs:300-600](file://codex-rs/codex-mcp/src/rmcp_client.rs#L300-L600)

### 能力协商与扩展投影
Codex 不会无条件接受宿主声明的所有 MCP 扩展。它在两个方向上做裁剪：
- 向下投影给 MCP 服务器：移除不受信任的网络策略扩展，并对非宿主插件服务限制 elicitation 扩展的用户验证字段；
- 向上选择宿主支持的扩展：仅保留表单、elicitation、标准表单输入和应用 UI 扩展，并将旧版 form 兼容行为映射到扩展映射中。

```mermaid
flowchart TD
    HostExtensions["宿主声明的扩展"] --> Select["按受信任 ID 筛选"]
    Select --> NormalizeForm["兼容旧版 form 扩展"]
    NormalizeForm --> ClientExtensions["生成客户端扩展"]

    ClientExtensions --> ProjectDown["向下投影到服务器"]
    ProjectDown --> RemovePolicy["移除 codex/network-policy-meta"]
    RemovePolicy --> RestrictElicitation["限制非宿主服务的用户验证扩展"]
    RestrictElicitation --> NetworkPolicy{"是否可信 ChatGPT 源且允许网络策略？"}
    NetworkPolicy -->|是| AddPolicyMeta["追加网络策略元数据扩展"]
    NetworkPolicy -->|否| Done["完成扩展协商"]
    AddPolicyMeta --> Done
```

**图表来源**
- [codex-rs/codex-mcp/src/client_capabilities.rs:1-92](file://codex-rs/codex-mcp/src/client_capabilities.rs#L1-L92)

**章节来源**
- [codex-rs/codex-mcp/src/client_capabilities.rs:1-92](file://codex-rs/codex-mcp/src/client_capabilities.rs#L1-L92)

### 会话管理与生命周期
会话级状态由 `McpConnectionSet` 和 `McpServerConnection` 共同维护：
- 每个服务器对应一个 `McpServerView`，持有连接、协议模式、启动就绪状态、工具过滤器和目录项上限；
- `McpServerConnection` 保存连接身份、启动超时、启动触发器、Codex Apps 初始化通知和诊断仪表；
- 连接可以私有、共享或通过连接池复用；
- 支持延迟启动、强制重连、失败前置清理和优雅关闭；
- EMA 连接会在重新发布时尝试复用之前的权威对象，避免回调丢失。

```mermaid
classDiagram
    class McpConnectionSet {
        +servers : "HashMap<String, McpServerView>"
        +event_stream_connection
        +disabled_servers
        +required_servers
        +tool_plugin_context
        +new()
        +list_resources()
        +read_resource()
    }

    class McpServerView {
        +connection : "Arc<McpServerConnection>"
        +protocol_mode
        +startup_readiness
        +metadata
        +tool_filter
        +tool_timeout
        +catalog_item_limit
        +listed_catalog()
        +refresh_notified_catalog()
    }

    class McpServerConnection {
        +identity
        +client : "AsyncManagedClient"
        +legacy_fallback
        +startup_timeout
        +startup_trigger
        +initialized_apps
        +client_for_call()
        +shutdown()
        +cancel_startup()
    }

    McpConnectionSet --> McpServerView : "拥有"
    McpServerView --> McpServerConnection : "持有"
```

**图表来源**
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)

**章节来源**
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)

### 必需服务器启动就绪校验
`validate_required_servers` 在 session 启动期间等待所有 required MCP 服务器具备可用能力，但其语义以缓存优先：
- 如果某个服务器的 `startup_readiness` 已经是 `Catalog`，或者连接处于 dormant 状态，则视为允许跳过实时启动；
- 若允许缓存且 `cached_startup_tools(fallback None)` 存在，则直接跳过该服务器；
- 否则通过 `view.connection.client().await` 实际读取客户端启动结果，并将其转换为 `McpStartupFailure`；
- 所有失败会被汇总并组装为一句带有各服务器名和错误字符串的错误；
- `McpRuntime::validate_required_servers` 作为公共入口转发给当前最新连接的 `McpConnectionSet`。

```mermaid
flowchart TD
    Validate["validate_required_servers"] --> RecordReadiness["记录 required_startup 就绪信号"]
    RecordReadiness --> Iterate["遍历 required_servers"]
    Iterate --> FindView{"能否找到对应 McpServerView？"}
    FindView -->|否| CollectError["加入 McpStartupFailure"]
    FindView -->|是| AllowCached{"allows_cached_startup 且 cached_startup_tools 非空？"}
    AllowCached -->|是| Continue["跳过该服务器"]
    AllowCached -->|否| TryClient["调用 client().await"]
    TryClient --> OkClient{"客户端可用？"}
    OkClient -->|是| Continue
    OkClient -->|否| CollectError
    CollectError --> Next["继续下一个服务器"]
    Next --> Iterate
    Continue --> Iterate
    Iterate --> AnyFail{"是否存在失败？"}
    AnyFail -->|否| ReturnOk["返回 Ok"]
    AnyFail -->|是| ReturnErr["组合错误并返回 Err"]
```

**图表来源**
- [codex-rs/codex-mcp/src/connection_manager/required.rs:17-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L17-L71)
- [codex-rs/codex-mcp/src/rmcp_client.rs:200-270](file://codex-rs/codex-mcp/src/rmcp_client.rs#L200-L270)

**章节来源**
- [codex-rs/codex-mcp/src/connection_manager/required.rs:12-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L12-L71)

### 消息传递机制：请求、响应与流式传输
- **请求/响应**：工具调用通过 `PreparedMcpCall.call` 或 `call_with_preparation` 发起，最终委托给 `ManagedClient.call_tool`。调用前会计算有效超时、附加可信访问上下文，并在 catalog 快照保护下执行。
- **工具列表**：通过分页调用 `tools/list`，首次页面还收集 `meta`，用于后续模型可见的工具元数据。
- **资源访问**：`McpResourceClient.list_resources` 支持游标分页，内部转换为 RMCP 参数并转换返回内容。
- **事件流**：`McpEventStream.open` 发送事件订阅请求，`recv` 优先监听服务器移除信号，其次消费通知，最后处理句柄关闭；取消时会等待最多 30 秒完成底层 cancel。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Call as "PreparedMcpCall"
    participant Client as "ManagedClient"
    participant Rmcp as "RmcpClient"
    participant Server as "MCP 服务器"

    Caller->>Call: call(arguments, meta, timeout)
    Call->>Call: 计算有效超时与截止时间
    Call->>Call: 附加可信访问上下文
    Call->>Client: call_tool(tool_name, arguments, meta, remaining_timeout)
    Client->>Rmcp: 调用 tools/call
    Rmcp->>Server: 发送工具调用请求
    Server-->>Rmcp: 返回 CallToolResult
    Rmcp-->>Client: 返回结构化结果
    Client-->>Call: 转换为 CallToolResult
    Call-->>Caller: 返回 content、structured_content、is_error、meta
```

**图表来源**
- [codex-rs/codex-mcp/src/binding.rs:350-537](file://codex-rs/codex-mcp/src/binding.rs#L350-L537)

**章节来源**
- [codex-rs/codex-mcp/src/binding.rs:350-537](file://codex-rs/codex-mcp/src/binding.rs#L350-L537)

### 工具定义规范与参数类型系统
工具定义分为两层：
- **原始工具定义**：来自 MCP 服务器的 `Tool`，保持协议路由所需的真实名称；
- **模型可见工具定义**：经过 `ToolInfo` 封装，包含可调用名称、命名空间、描述、并行调用支持和可选连接器元数据。

命名与去重规则：
- 可调用命名空间可能添加历史 `mcp__` 前缀；
- 命名冲突时使用哈希后缀区分；
- 最终模型可见名称长度受限，并通过规范化函数保证 Responses API 兼容；
- 工具过滤支持白名单与黑名单；
- Codex Apps 工具会剥离连接器前缀并使用连接器描述作为命名空间描述；
- 普通工具会附加插件归属说明，但不会修改输入 schema。

```mermaid
flowchart TD
    RawTool["原始 Tool"] --> Info["构造 ToolInfo"]
    Info --> Filter["应用工具过滤器"]
    Filter --> Normalize["规范化 callable_namespace 与 callable_name"]
    Normalize --> Dedup["检测命名冲突并加哈希后缀"]
    Dedup --> Apps{"是否 Codex Apps 工具？"}
    Apps -->|是| AdaptApps["适配连接器名称、标题与命名空间描述"]
    Apps -->|否| AdaptRegular["附加插件归属说明"]
    AdaptApps --> ModelTool["模型可见工具"]
    AdaptRegular --> ModelTool
```

**图表来源**
- [codex-rs/codex-mcp/src/tools.rs:1-250](file://codex-rs/codex-mcp/src/tools.rs#L1-L250)
- [codex-rs/codex-mcp/src/rmcp_client.rs:920-1030](file://codex-rs/codex-mcp/src/rmcp_client.rs#L920-L1030)

**章节来源**
- [codex-rs/codex-mcp/src/tools.rs:1-250](file://codex-rs/codex-mcp/src/tools.rs#L1-L250)
- [codex-rs/codex-mcp/src/rmcp_client.rs:920-1030](file://codex-rs/codex-mcp/src/rmcp_client.rs#L920-L1030)

### 沙箱元数据与调用授权
Codex 向 MCP 工具调用注入沙箱相关元数据：
- 当服务器声明 `codex/sandbox-state` 或已废弃的 `codex/sandbox-state-meta` 能力时，Codex 会在 `_meta` 中注入沙箱策略；
- 本地 stdio 服务器可能获得 `codex/sandbox-launcher`，其中包含经校验的 Codex CLI 路径；
- HTTP 端点或远程执行器不提供共享文件系统，因此不会注入 launcher；
- 调用前会探测可执行文件的沙箱能力，并保留未知字段以避免破坏下游策略。

```mermaid
flowchart TD
    Prepare["准备工具调用"] --> CapabilityProbe{"服务器是否支持沙箱状态能力？"}
    CapabilityProbe -->|否| CallWithoutMeta["直接调用"]
    CapabilityProbe -->|是| DetectLauncher{"是否本地 stdio 且可解析 launcher？"}
    DetectLauncher -->|否| InjectState["仅注入沙箱状态策略"]
    DetectLauncher -->|是| InjectLauncher["注入 sandbox-launcher 与策略"]
    InjectState --> CallWithMeta["调用 tools/call"]
    InjectLauncher --> CallWithMeta
    CallWithoutMeta --> Return["返回结果"]
    CallWithMeta --> Return
```

**章节来源**
- [codex-rs/codex-mcp/src/binding.rs:350-470](file://codex-rs/codex-mcp/src/binding.rs#L350-L470)

### 错误处理与恢复
启动阶段错误被统一封装为 `StartupOutcomeError`：
- `Cancelled`：启动被取消；
- `Failed`：包含错误字符串、是否需要认证、是否属于企业托管认证失败，以及可选的前置清理任务；
- 认证相关错误会被识别，用于决定是否需要重新认证；
- Codex Apps 服务器具备指数退避重连，最大重试间隔有上限；
- 连接关闭时等待共享租约释放或底层客户端 shutdown；
- 工具调用失败会通过上下文包装服务器名与工具名。

```mermaid
flowchart TD
    Startup["启动 MCP 客户端"] --> Outcome{"启动结果"}
    Outcome -->|成功| Ready["标记完成并返回客户端"]
    Outcome -->|失败| Classify["分类错误"]
    Classify --> AuthRequired{"是否需要认证？"}
    AuthRequired -->|是| Reauth["上报需要重新认证"]
    AuthRequired -->|否| Retry{"是否支持自动重连？"}
    Retry -->|是| Backoff["指数退避并重试"]
    Retry -->|否| Report["记录启动失败"]
    Backoff --> Ready
    Report --> End(["结束"])
    Reauth --> End
```

**图表来源**
- [codex-rs/codex-mcp/src/rmcp_client.rs:780-830](file://codex-rs/codex-mcp/src/rmcp_client.rs#L780-L830)
- [codex-rs/codex-mcp/src/rmcp_client.rs:200-270](file://codex-rs/codex-mcp/src/rmcp_client.rs#L200-L270)

**章节来源**
- [codex-rs/codex-mcp/src/rmcp_client.rs:780-830](file://codex-rs/codex-mcp/src/rmcp_client.rs#L780-L830)
- [codex-rs/codex-mcp/src/rmcp_client.rs:200-270](file://codex-rs/codex-mcp/src/rmcp_client.rs#L200-L270)

## Web Search 工具准入控制
受信任的 Web Search 工具并非只由 server name 判断，而是通过一组互补的入口协同确定：
- `is_registered_web_run`：要求服务器名为 `codex_apps`，`connector_id` 等于 `SEARCH_MCP_CONNECTOR_ID`（值为 `connector_openai_search_service`），并且工具名称以 `.web_run` 结尾；
- `request_resource_uri`：从 `MCP_TOOL_CODEX_APPS_META_KEY` 下的 `resource_uri` 字段解析资源地址，供上层做进一步约束；
- `can_route_to_web_run`：允许两种匹配形式。一是 resource URI 经 `search_mcp_resource_action` 解析后得到 `web_run`；二是工具名拆分最后一个 `.` 之后为 `web_run`，且命名空间为 `search_service` 或以 `search_service__service` 开头；
- `registered_route_can_run_web_search`：组合上述两项判断，只要两者任一命中即认为当前工具可能运行 Web Search；
- `admit_model_call`：真正决定是否必须向服务端注入搜索元数据。只有在路由被认可后才继续调用 `check_web_run_policy`；若 `use_search_mcp == Some(true)`，则要求 `apps_enabled()`，否则会返回失败；返回值表示 Core 是否需要改写搜索请求元数据；
- `check_web_run_policy`：首先检查管理员配置的 `allowed_web_search_modes` 不能全部为 `Disabled`；然后根据 `use_search_mcp` 分别要求 native search 未被选中、MCP 模式下未禁用 web search，且 `StandaloneWebSearch` 功能必须处于所需状态；
- `check_raw_web_run`：针对 hook 或线程直调等无需模型 step 的场景单独检查，并要求 `use_search_mcp` 为 `None`，同时把失败归入 `codex.search_mcp.execution_denied` 计数器；
- Core 在模型调用入口 `mcp_tool_call.rs` 中调用 `admit_model_call`，把失败转为拒绝并记录指标，随后只在需要时才向 `SEARCH_MCP_CONTEXT_KEY` 注入 issuing step 的策略。

```mermaid
flowchart TD
    Start["进入 tool planning 或执行"] --> Admit{"admit_model_call"}
    Admit --> Registered{"registered_route_can_run_web_search？"}
    Registered -->|否| NotWeb["不作为搜索工具"]
    Registered -->|是| Policy{"check_web_run_policy"}
    Policy --> Allowed{"admin 未禁用且模型设置满足要求？"}
    Allowed -->|否| Deny["拒绝并计数 codex.search_mcp.execution_denied"]
    Allowed -->|是| UseManaged{"use_search_mcp == Some(true)？"}
    UseManaged -->|否| NeedsMeta["不需要 managed 搜索元数据"]
    UseManaged -->|是| AppsEnabled{"apps_enabled？"}
    AppsEnabled -->|否| Deny
    AppsEnabled -->|是| NeedsMeta["需要 managed 搜索元数据"]
```

**图表来源**
- [codex-rs/core/src/search_mcp.rs:19-113](file://codex-rs/core/src/search_mcp.rs#L19-L113)
- [codex-rs/codex-api/src/search.rs:8-20](file://codex-rs/codex-api/src/search.rs#L8-L20)
- [codex-rs/core/src/mcp_tool_call.rs:578-742](file://codex-rs/core/src/mcp_tool_call.rs#L578-L742)

### 工具暴露与 Deferred 执行开关
`mcp_tool_exposure.rs` 把 Web Search 暴露为 Deferred 工具，仅在 `search_tool_enabled` 为真时切换 `ToolExposure::Deferred`，从而推迟真实调用。暴露阶段的搜索判定还增加了一个更严格的条件：`is_search_web_run` 要求它是 registered web run，而且其服务器必须是 host-owned app。`should_expose_web_run` 则通过 `check_web_run_policy(config).is_ok()` 决定整体开关。

这个设计与 `admit_model_call` 形成双层防护：第一次在目录组装阶段阻止不符合 host-owned 条件的 search 工具进入模型可见列表或延期调用队列，第二次在执行前确认模型 step 的策略、管理员 web search 模式以及 Apps MCP 可用性。

```mermaid
flowchart TD
    AllTools["全部 MCP 工具"] --> NonApp["非 Codex Apps 工具"]
    AllTools --> AppTools["Codex Apps 工具"]
    AppTools --> AppsFilter["filter_codex_apps_mcp_tools"]
    SearchCheck{"is_search_web_run 且服务器为 host-owned？"}
    NonApp --> ExposureDirect["ToolExposure::Direct"]
    AppsFilter --> SearchCheck
    SearchCheck -->|否| ExposureDirect
    SearchCheck -->|是| ExposureDeferred["ToolExposure::Deferred"]
    ExposureDirect --> Registry["注册进 ToolRegistry"]
    ExposureDeferred --> Registry
```

**图表来源**
- [codex-rs/core/src/mcp_tool_exposure.rs:25-296](file://codex-rs/core/src/mcp_tool_exposure.rs#L25-L296)

**章节来源**
- [codex-rs/core/src/search_mcp.rs:19-113](file://codex-rs/core/src/search_mcp.rs#L19-L113)
- [codex-rs/core/src/mcp_tool_exposure.rs:25-296](file://codex-rs/core/src/mcp_tool_exposure.rs#L25-L296)
- [codex-rs/core/src/mcp_tool_call.rs:578-742](file://codex-rs/core/src/mcp_tool_call.rs#L578-L742)
- [codex-rs/codex-api/src/search.rs:8-20](file://codex-rs/codex-api/src/search.rs#L8-L20)

### 接入点的端到端测试覆盖
`scenarios_web_search.rs` 覆盖了以下行为：
- 在 `StandaloneWebSearch` 开启且 `web_search_mode = Live` 时，模型可以先发出 literature search 再 open 引用，并以 `mcp__codex_apps__search` 命名空间调用 `_service_web_run`；
- `search_mcp_model_calls_use_issuing_step_policy` 验证父 thread 和子 subagent 各自使用自己的 issuing step 策略，包括 `allowed_domains`、`blocked_domains` 和 session 参数；
- `search_mcp_model_rejects_a_mismatched_route_before_sending` 验证当服务器路由与实际 action 不匹配时，调用应在发出前被拒绝，并产生 `codex.search_mcp.execution_denied` 指标。

这些用例说明：resource URI、server name、connector_id、tool action 和 model step policy 共同决定一条 MCP 调用能否成为有效的 Web Search 入口。

**章节来源**
- [codex-rs/core/tests/suite/scenarios_web_search.rs:1-360](file://codex-rs/core/tests/suite/scenarios_web_search.rs#L1-L360)

## 连接级 Catalog 预取与 Discovery Revision
连接级 Catalog 的行为由 `connectors/src/connector_runtime` 中的 `ConnectorRuntime` 及其 `AppsCatalogPersistence` 后端契约共同定义，并在 MCP 连接管理器中通过 required 校验与 catalog 缓存策略联动。

### 持久化契约
`AppsCatalogPersistence<T>` 是一个 connection 生命周期内的单一后端实例，方法包括：
- `discovery_revision(identity, mcp) -> Option<AppsDiscoveryRevision>`：捕获本次初始读取或 live listing 的发现输入；后端可用固定 revision 或结合 MCP 配置生成区分键；返回 `None` 会跳过持久化；
- `prefetch(identity, mcp, revision)`：在 entry 创建、MCP 启动之前调用，适合开启有界读取并自行管理生命周期；
- `load(identity, mcp, revision) -> AppsCatalogLoad<T>`：返回初始 snapshot，并在 reader 之间共享同一个 load；
- `load_server_info(identity, mcp) -> Option<McpServerInfo>`：用于 MCP 状态在启动待处理或失败期间的 server 信息；
- `store(identity, mcp, revision, server_info, snapshot)`：以 revision 为目标提交接受的 catalog；Core 在锁下按发布顺序提交，因此后端应排队远端 IO。

`AppsDiscoveryRevision` 是一个固定长度为 32 字节的副本值，专门用作一次 discover 的写入目标标识。

```mermaid
sequenceDiagram
    participant Entry as "ConnectorRuntimeEntry"
    participant Persistence as "AppsCatalogPersistence"
    participant Loader as "initial load future"
    participant Fetch as "live listing"

    Entry->>Persistence: discovery_revision(identity, mcp)
    Persistence-->>Entry: revision
    Entry->>Persistence: prefetch(identity, mcp, revision)
    Note over Persistence: 可提前打开读句柄
    Entry->>Loader: load(initial snapshot)
    Fetch->>Fetch: tools/list
    Fetch-->>Entry: published_snapshot(server_info, tools, meta)
    Entry->>Persistence: store(identity, mcp, revision, server_info, snapshot)
    Loader-->>Entry: initial snapshot
    Entry->>Entry: 优先返回 live snapshot
```

**图表来源**
- [codex-rs/connectors/src/connector_runtime/catalog_persistence.rs:29-81](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L29-L81)
- [codex-rs/connectors/src/connector_runtime/mod.rs:404-465](file://codex-rs/connectors/src/connector_runtime/mod.rs#L404-L465)

**章节来源**
- [codex-rs/connectors/src/connector_runtime/catalog_persistence.rs:29-81](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L29-L81)
- [codex-rs/connectors/src/connector_runtime/mod.rs:324-470](file://codex-rs/connectors/src/connector_runtime/mod.rs#L324-L470)
- [codex-rs/connectors/src/connector_runtime/mod.rs:589-666](file://codex-rs/connectors/src/connector_runtime/mod.rs#L589-L666)

### 与 MCP 启动就绪校验的关系
`validate_required_servers` 中的 `cached_startup_tools` 和 `allows_cached_startup` 并不实现 `AppsCatalogPersistence`，但它复用同一套思想：当连接处于 dormant 状态或 startup readiness 已为 catalog 时，允许直接使用已有 catalog 跳过实时启动。这样可以在 MCP 服务器尚未完全 ready、但 catalog 仍然可预测的情况下快速进入可用的 session 状态。

```mermaid
flowchart TD
    Validation["validate_required_servers"] --> CachedStartup{"allows_cached_startup 且 cached_startup_tools 存在？"}
    CachedStartup -->|是| Skip["跳过实时启动"]
    CachedStartup -->|否| ForceStart["通过 McpServerConnection.client 读取启动结果"]
    ForceStart --> Classify["转换为 StartupOutcomeError 或 McpStartupFailure"]
    Skip --> Ok
    Classify --> Success{"是否全成功？"}
    Success -->|是| Ok["返回 Ok"]
    Success -->|否| Error["返回合并后的错误"]
```

**图表来源**
- [codex-rs/codex-mcp/src/connection_manager.rs:268-277](file://codex-rs/codex-mcp/src/connection_manager.rs#L268-L277)
- [codex-rs/codex-mcp/src/connection_manager/required.rs:17-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L17-L71)

**章节来源**
- [codex-rs/codex-mcp/src/connection_manager/required.rs:12-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L12-L71)

### Catalog 尺寸遥测
`catalog_telemetry.rs` 只为 raw `Tool` 的 JSON 序列化尺寸提供隐私安全的 histogram：
- metric 名称为 `codex.mcp.binding_catalog.raw_definition_json_bytes`；
- 桶范围从 64 KiB 直到 512 MiB；
- 每次 binding catalog materialized 还会记录产品 SKU、server kind、可选 plugin id、catalog source、工具数量和 raw definition JSON 字节数；
- `tool_definition_json_bytes` 用 `CountingWriter` 累加 JSON 字节，而不是把整个大对象存入日志。

**章节来源**
- [codex-rs/codex-mcp/src/connection_manager/catalog_telemetry.rs:1-98](file://codex-rs/codex-mcp/src/connection_manager/catalog_telemetry.rs#L1-L98)

## 依赖关系分析
`codex-mcp` 的核心依赖包括：
- `rmcp`：提供 MCP/RMCP 模型、能力、工具定义和事件流基础；
- `codex_rmcp_client`：提供协议模式、OAuth、EMA 认证、HTTP 与 stdio 传输、请求追踪和错误辅助；
- `codex_protocol`：提供 MCP 协议结构、扩展 ID、事件和启动状态；
- `codex_config`：提供 MCP 服务器配置、传输、认证、启动就绪和工具策略；
- `codex_connectors`：提供 Codex Apps 工具运行时与连接器上下文；
- `tokio` 与 `futures`：异步运行时、共享 Future、watch channel 和并发组合。

Core 侧搜索能力额外依赖：
- `codex_api::search_mcp_resource_action` 和 `SEARCH_MCP_CONNECTOR_ID`；
- `codex_protocol::config_types::WebSearchMode`；
- `codex_features::Feature`；
- `codex_protocol::protocol::McpStartupFailure`。

```mermaid
graph LR
    CodexMcp["codex-mcp"] --> Rmcp["rmcp"]
    CodexMcp --> CodexRmcp["codex_rmcp_client"]
    CodexMcp --> CodexProtocol["codex_protocol"]
    CodexMcp --> CodexConfig["codex_config"]
    CodexMcp --> CodexConnectors["codex_connectors"]
    CodexMcp --> Tokio["tokio"]
    CodexMcp --> Futures["futures"]

    Core["core/search_mcp"] --> CodexApi["codex_api/search"]
    Core --> CodexProtocol
    Core --> CodexFeatures["codex_features"]
```

**图表来源**
- [codex-rs/codex-mcp/src/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [codex-rs/core/src/search_mcp.rs:1-18](file://codex-rs/core/src/search_mcp.rs#L1-L18)

**章节来源**
- [codex-rs/codex-mcp/src/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [codex-rs/core/src/search_mcp.rs:1-18](file://codex-rs/core/src/search_mcp.rs#L1-L18)

## 性能与资源特性
- **默认超时**：客户端启动默认超时 30 秒，工具调用默认超时 300 秒；
- **工具列表缓存**：Codex Apps 和普通 MCP 工具均可通过目录缓存减少重复 discovery；
- **分页限制**：工具列表和资源列表均有限制与游标；
- **连接共享**：对于可复用的连接，连接池可共享底层 RMCP 客户端；
- **只读工具**：可通过配置要求服务端侧只读过滤；
- **诊断指标**：工具列表拉取和 Codex Apps 刷新时间可度量；
- **事件流取消**：事件订阅关闭时异步等待底层 cancel，最长 30 秒；
- **required 服务器缓存优先**：允许的服务器可直接使用 `cached_startup_tools`，避免阻塞 session 初始化；
- **web_search 执行拒绝计数**：拒绝路径记录 `codex.search_mcp.execution_denied`，便于排查 admin policy 或路由不匹配问题；
- **Catalog 遥测采用 bucket histogram**：raw tool JSON 字节以分桶直方图上报，避免泄露完整定义体积。

**章节来源**
- [codex-rs/codex-mcp/src/rmcp_client.rs:100-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L100-L120)
- [codex-rs/codex-mcp/src/connection_manager/required.rs:17-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L17-L71)
- [codex-rs/core/src/search_mcp.rs:105-113](file://codex-rs/core/src/search_mcp.rs#L105-L113)
- [codex-rs/codex-mcp/src/connection_manager/catalog_telemetry.rs:1-98](file://codex-rs/codex-mcp/src/connection_manager/catalog_telemetry.rs#L1-L98)

## 故障排查指南
常见问题与定位建议：
- **启动超时**：检查服务器是否能在规定时间内完成 initialize 和 tools/list；查看启动日志中的超时错误；
- **需要重新认证**：当启动失败被识别为需要认证时，应触发 OAuth 或 EMA 重新认证流程；
- **工具不可用**：确认工具未被工具过滤器禁用，且服务器已启用；检查模型可见名称是否与原始工具名一致；
- **事件流中断**：若托管 MCP 事件服务器被移除，`McpEventStream.recv` 会返回特定错误；
- **Catalog 变更导致调用拒绝**：`PreparedMcpCall` 在共享租约失效后会拒绝执行，需重新准备调用；
- **沙箱 launcher 缺失**：非本地 stdio 或无法解析可执行路径时不会注入 launcher，这是预期行为；
- **Web Search 被提前拒绝**：检查 `allowed_web_search_modes` 是否被设为全量 disabled、`use_search_mcp` 是否在不应使用托管 MCP 时仍启用、Apps MCP 是否被禁用、resource URI 或 tool namespace/action 是否匹配 `web_run`；
- **required 服务器启动失败**：查看 `session_init.required_mcp_wait` span 中的服务器数量与每条 `McpStartupFailure` 的消息；
- **Catalog 体积过大**：观察 `codex.mcp.binding_catalog.raw_definition_json_bytes` histogram 与 `mcp.binding_catalog` trace event 的 tool_definition_json_bytes。

**章节来源**
- [codex-rs/codex-mcp/src/rmcp_client.rs:780-830](file://codex-rs/codex-mcp/src/rmcp_client.rs#L780-L830)
- [codex-rs/codex-mcp/src/connection_manager/required.rs:17-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L17-L71)
- [codex-rs/codex-mcp/src/connection_manager/catalog_telemetry.rs:1-98](file://codex-rs/codex-mcp/src/connection_manager/catalog_telemetry.rs#L1-L98)
- [codex-rs/core/src/search_mcp.rs:84-113](file://codex-rs/core/src/search_mcp.rs#L84-L113)

## 版本兼容性与迁移指南
Codex MCP 运行时明确支持多种协议模式：
- 遗留模式；
- 中间协议 `2025-11-25`；
- 现代协议 `2026-07-28`；
- 同时覆盖 localhost HTTP 与 stdio 传输；
- 覆盖 OAuth 与企业托管认证场景。

官方一致性测试脚本会：
- 固定上游 conformance 套件提交；
- 要求 Node.js 与 Python 环境；
- 比较回归基线，不允许新增失败；
- 同时运行生产 reviewer 回归矩阵，覆盖 stdio、localhost HTTP、分页、SSE 帧与保活、目录边界等。

迁移建议：
- 新实现应优先对齐 `2026-07-28` 协议模式；
- 对 legacy 模式保持兼容，但不要假设所有能力都可用；
- 不要依赖未公开的 capability 名称，应通过 server capabilities 判断；
- 对于沙箱能力，优先使用 `codex/sandbox-state`，兼容 `codex/sandbox-state-meta`；
- 不要在 HTTP 或远程执行环境中假定存在共享文件系统；
- 不要绕过连接池或共享客户端的能力协商；
- 使用一致性测试基线而不是自行放宽断言；
- Web Search 应遵循 `SEARCH_MCP_CONNECTOR_ID` 和 `search_mcp_resource_action` 的资源 URI 形状，不应仅凭工具名放行。

```mermaid
flowchart TD
    OldImpl["旧实现"] --> Legacy["遗留协议"]
    NewImpl["新实现"] --> Modern["2026-07-28 协议"]
    Legacy --> Test["运行官方一致性测试"]
    Modern --> Test
    Test --> Baseline["对比回归基线"]
    Baseline --> Pass{"无新增失败？"}
    Pass -->|是| Merge["允许合并"]
    Pass -->|否| Fix["修复或更新基线"]
```

**章节来源**
- [scripts/mcp_conformance/README.md:1-121](file://scripts/mcp_conformance/README.md#L1-L121)

## 结论
`codex-rs/codex-mcp` 是一个以连接管理为中心、以工具发现和执行为主线的 MCP 客户端运行时。它将协议层细节隐藏在 `rmcp` 和 `codex_rmcp_client` 之上，重点解决：
- 多服务器连接的统一生命周期；
- 能力与扩展的安全裁剪；
- 工具定义的模型可见化与权限绑定；
- 沙箱元数据的精确注入；
- 启动失败、认证失败和连接重建的稳健处理；
- required 服务器在缓存允许的前提下快速就绪；
- 连接级 Catalog 的 discovery revision、host-supplied 预取和 live listing 成功后按 revision 存储；
- 通过 search connector_id 和资源 URI 约束限定 Web Search 入口，并在执行前再次校验 admin policy、模型 steps、web search mode 与 StandaloneWebSearch feature；
- 通过官方一致性测试保障协议正确性。

对于集成者而言，最关键的实践是：
- 通过 `McpBinding` 暴露工具；
- 使用 `PreparedMcpCall` 执行带权限和目录快照的工具调用；
- 尊重 `validate_required_servers` 的缓存优先语义；
- 在需要持久化 Catalog 时实现 `AppsCatalogPersistence`，并在 live listing 成功后按 `discovery_revision` 写入；
- 把 Web Search 当作受限入口，使用 `is_registered_web_run`、`can_route_to_web_run`、`admit_model_call` 和 `check_web_run_policy` 的组合进行准入控制；
- 尊重协议模式、能力协商和沙箱能力；
- 使用一致性测试基线验证兼容性；
- 避免在非 stdio 环境下依赖本地 launcher 或共享文件系统。