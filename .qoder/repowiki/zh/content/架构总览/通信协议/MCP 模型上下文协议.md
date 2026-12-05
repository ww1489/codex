# MCP 模型上下文协议

<cite>
**本文引用的文件**   
- [lib.rs](file://codex-rs/codex-mcp/src/lib.rs)
- [README.md](file://codex-rs/codex-mcp/README.md)
- [Cargo.toml](file://codex-rs/codex-mcp/Cargo.toml)
- [binding.rs](file://codex-rs/codex-mcp/src/binding.rs)
- [connection_manager.rs](file://codex-rs/codex-mcp/src/connection_manager.rs)
- [startup.rs](file://codex-rs/codex-mcp/src/connection_manager/startup.rs)
- [tool_catalog.rs](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs)
- [required.rs](file://codex-rs/codex-mcp/src/connection_manager/required.rs)
- [rmcp_client.rs](file://codex-rs/codex-mcp/src/rmcp_client.rs)
- [managed_client.rs](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs)
- [server.rs](file://codex-rs/codex-mcp/src/server.rs)
- [auth.rs](file://codex-rs/codex-mcp/src/mcp/auth.rs)
- [mod.rs](file://codex-rs/codex-mcp/src/mcp/mod.rs)
- [config_server_tests.rs](file://codex-rs/cloud-config/src/config_server_tests.rs)
- [runtime_shared_connection_tests.rs](file://codex-rs/codex-mcp/src/runtime_shared_connection_tests.rs)
- [catalog_persistence.rs](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs)
- [connector_runtime.rs](file://codex-rs/connectors/src/connector_runtime/mod.rs)
- [host_skills.rs](file://codex-rs/app-server/tests/suite/v2/host_skills.rs)
- [compaction.rs](file://codex-rs/app-server/tests/suite/v2/compaction.rs)
- [request_hook.rs](file://codex-rs/rmcp-client/src/request_hook.rs)
- [request_hook_tests.rs](file://codex-rs/rmcp-client/src/request_hook_tests.rs)
- [description.rs](file://codex-rs/ext/web-search/src/description.rs)
- [tool.rs](file://codex-rs/ext/web-search/src/tool.rs)
- [web_run_compact_description.md](file://codex-rs/ext/web-search/web_run_compact_description.md)
- [bespoke_event_handling.rs](file://codex-rs/app-server/src/bespoke_event_handling.rs)
- [ema_auth.rs](file://codex-rs/codex-mcp/src/ema_auth.rs)
- [ema_token_source.rs](file://codex-rs/codex-mcp/src/ema_token_source.rs)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [连接发现与启动诊断](#连接发现与启动诊断)
6. [OAuth 凭据存储控制](#oauth-凭据存储控制)
7. [Apps 目录预取与缓存](#apps-目录预取与缓存)
8. [出站 MCP 请求钩子](#出站-mcp-请求钩子)
9. [Web 搜索描述与 model slug 匹配](#web-搜索描述与-model-slug-匹配)
10. [MCP elicitation 整数精度](#mcp-elicitation-整数精度)
11. [插件与技能刷新](#插件与技能刷新)
12. [详细组件分析](#详细组件分析)
13. [依赖关系分析](#依赖关系分析)
14. [性能考量](#性能考量)
15. [故障排查指南](#故障排查指南)
16. [结论](#结论)
17. [附录](#附录)

## 简介
Codex CLI 的 MCP（Model Context Protocol）实现位于 `codex-rs/codex-mcp` crate，负责管理 Codex 与外部 MCP 服务器之间的连接、工具调用、资源访问、事件订阅、认证、权限控制和沙箱隔离。其核心目标是：
- 为模型提供稳定、可观测、可审计的工具与资源视图；
- 在进程内复用受控的 MCP 客户端连接；
- 将模型可见的工具集合与执行权限绑定到具体调用；
- 通过能力协商、令牌缓存、网络策略和沙箱元数据，保障安全与性能；
- 暴露统一的运行时接口供上层 TUI、Agent、插件或 hosted Apps 使用。

最近更新了以下行为：
- 对自动发现的本地 stdio 服务，在最后一次发现仍收到 HTTP 5xx 时允许回退到 `initialize`；现代版本 offer 在各次传输重试之间保留；启动警告携带最后一次 `initialize` 失败的 HTTP 状态码；
- Host 可通过 `mcp_oauth_credentials_store = "disabled"` 禁用本地 MCP OAuth 凭据存储；连接时使用 host 提供的认证而不查询本地凭据或触发登录；显式 OAuth 登录与 token 保存返回错误，已保存凭据在登出后仍被保留；
- 新增由 host 提供的 `AppsCatalogPersistence` 后端，使 Codex 可在连接初始化前预取 connection scoped Apps 目录，并在启动失败且缓存仍在有效期时复用该目录；
- 出站 Streamable HTTP 请求与通知现在支持每服务器的 MCP 请求钩子，用于编辑 `params._meta` 与追加自定义 HTTP 头；
- Web 搜索的 `web.run` 默认使用紧凑独立描述，并对特定 selected model slug 保留示例与 usage hint；`literature_search_query` 场景说明 arXiv 全文检索用途；
- MCP elicitation 表单中保持整数边界与默认值精度，不再将其转成 `f64`；
- effective plugins 变化后会清除 plugin 与 skill 缓存并发布 `skills/changed`，确保 TUI 获得最新 skill 列表；晚到的 startup 响应可被已就绪的 refresh 覆盖。

**章节来源**
- [README.md:1-37](file://codex-rs/codex-mcp/README.md#L1-L37)
- [Cargo.toml:1-64](file://codex-rs/codex-mcp/Cargo.toml#L1-L64)

## 项目结构
`codex-mcp` crate 采用按职责分层的组织方式：
- 公共 API 集中在根模块导出；
- 连接管理与聚合逻辑位于 `connection_manager`，其中又拆分启动、状态、工具目录和网络策略；
- 进程内连接共享由 `connection_pool` 实现；
- RMCP 客户端启动、初始化、重试与工具发现位于 `rmcp_client`；
- 工具目录缓存位于 `tool_catalog_cache`；
- 认证、OAuth 能力与启动提示位于 `mcp` 及其 `auth` 子模块；
- 服务器装配、请求凭证策略和请求钩子位于 `server`；
- 可信访问与沙箱探测分别位于 `trusted_access`、`sandbox_metadata` 等模块；
- 资源与事件订阅位于 `resource_client` 与 `event_stream`。

```mermaid
graph TB
    subgraph "公开 API"
        Lib["lib.rs<br/>导出运行时、绑定、目录、认证、资源、事件等"]
    end

    subgraph "连接层"
        ConnMgr["connection_manager.rs<br/>聚合连接、状态、工具与资源"]
        Startup["startup.rs<br/>启动更新、失败原因、失败显示"]
        ToolCatalog["tool_catalog.rs<br/>启动等待、缓存启动工具、发布快照"]
        Required["required.rs<br/>必需服务器验证"]
        Pool["connection_pool.rs<br/>连接池、租约、能力协商"]
        Rmcp["rmcp_client.rs<br/>RMCP 客户端生命周期"]
    end

    subgraph "能力与数据"
        Server["server.rs<br/>EffectiveMcpServer、请求钩子"]
        Catalog["catalog.rs<br/>服务器注册、优先级、来源"]
        ToolCache["tool_catalog_cache.rs<br/>工具目录 LRU 缓存"]
        Auth["auth.rs<br/>连接级认证提供者"]
        Trusted["trusted_access.rs<br/>可信访问上下文"]
        Sandbox["sandbox_executable.rs<br/>沙箱能力探测"]
        Resource["resource_client.rs<br/>资源与事件订阅"]
        McpCfg["mcp/mod.rs<br/>运行时配置、权限、OAuth 能力"]
        Binding["binding.rs<br/>模型可见绑定与准备调用"]
    end

    Lib --> ConnMgr
    Lib --> Binding
    Lib --> Resource
    Lib --> McpCfg
    ConnMgr --> Startup
    ConnMgr --> ToolCatalog
    ConnMgr --> Required
    ConnMgr --> Pool
    ConnMgr --> Rmcp
    ConnMgr --> Catalog
    ConnMgr --> ToolCache
    Rmcp --> Auth
    Rmcp --> ToolCache
    Binding --> ConnMgr
    Resource --> ConnMgr
    Trusted --> ConnMgr
    Sandbox --> ConnMgr
```

**图表来源**
- [lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [startup.rs:1-144](file://codex-rs/codex-mcp/src/connection_manager/startup.rs#L1-L144)
- [tool_catalog.rs:1-420](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L1-L420)
- [rmcp_client.rs:1-200](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L200)
- [server.rs:1-200](file://codex-rs/codex-mcp/src/server.rs#L1-L200)

## 核心组件
| 组件 | 职责 | 关键行为 |
|---|---|---|
| `McpRuntime` / `McpBinding` | 暴露给上层的 MCP 运行时与不可变工具绑定 | 维护连接集、模型可见工具快照、已准备调用句柄 |
| `McpConnectionSet` | 聚合多个 MCP 服务器连接 | 启动、状态更新、工具与资源聚合、事件通知 |
| `McpConnectionPool` | 进程内连接复用 | 按身份与账号匹配连接、建立会话租约、释放服务端租约 |
| `AsyncManagedClient` / `ManagedClient` | RMCP 客户端封装 | 启动、初始化、能力协商、工具列表、指数退避重连、App 目录缓存 |
| `McpToolCatalogCache` | 工具目录缓存 | LRU、TTL、按环境/认证/协议模式生成键值 |
| `McpAuthProvider` / `McpRequestHookProvider` | 认证与出站请求修饰 | 固定凭证、动态令牌、per-server `_meta` 与 HTTP 头编辑 |
| `TrustedAccessContext` | 可信访问上下文 | 注入合规性授权信息到受信任工具调用 |
| `McpResourceClient` / `McpEventStream` | 资源读取与事件订阅 | 分页、模板列表、流式事件、取消与清理 |
| `McpConfig` / `McpClientConfig` | 运行时配置 | OAuth、权限、审批、沙箱、Apps 能力、`mcp_tool_list_changed`、协议模式 |
| `StartupOutcomeError` | 启动失败封装 | 携带原始错误、HTTP 状态码、是否需重新认证 |

**章节来源**
- [lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [binding.rs:1-200](file://codex-rs/codex-mcp/src/binding.rs#L1-L200)
- [connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [mcp/mod.rs:1-200](file://codex-rs/codex-mcp/src/mcp/mod.rs#L1-L200)

## 架构总览
MCP 架构分为四层：
1. **顶层接口层**：`McpRuntime`、`McpBinding`、`McpResourceClient` 提供稳定的 Rust API；
2. **连接管理层**：`McpConnectionSet` 协调启动、状态、工具与资源聚合；
3. **传输与客户端层**：`rmcp_client` 管理底层 RMCP 客户端生命周期；
4. **平台与安全层**：认证提供者、可信访问、沙箱探测、目录缓存、权限策略、出站请求钩子。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Runtime as "McpRuntime"
    participant Binding as "McpBinding"
    participant ConnMgr as "McpConnectionSet"
    participant Pool as "McpConnectionPool"
    participant Client as "AsyncManagedClient"
    participant Hook as "McpRequestHookProvider"
    participant Server as "外部 MCP 服务器"

    Caller->>Runtime: 获取运行时常量与配置
    Runtime->>ConnMgr: 创建或复用连接集
    ConnMgr->>Pool: 查询或创建连接
    Pool->>Client: 启动并初始化 RMCP 客户端
    Client->>Server: 发送 initialize、list_tools 或 discovery
    Server-->>Client: 返回能力、工具定义
    Client-->>Pool: 返回 ManagedClient
    Pool-->>ConnMgr: 返回可用客户端
    ConnMgr-->>Binding: 构建模型可见工具快照
    Binding-->>Caller: 返回 PreparedMcpCall
    Caller->>Binding: 调用工具
    Binding->>Hook: 预处理方法名与 params._meta
    Hook-->>Binding: 返回修改结果
    Binding->>ConnMgr: 转发请求
    ConnMgr->>Client: 执行工具调用
    Client->>Server: 发送带钩子上下文的请求
    Server-->>Client: 返回结果
    Client-->>Caller: 返回统一结果
```

**图表来源**
- [binding.rs:1-200](file://codex-rs/codex-mcp/src/binding.rs#L1-L200)
- [connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [rmcp_client.rs:1-200](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L200)
- [server.rs:1-200](file://codex-rs/codex-mcp/src/server.rs#L1-L200)

## 连接发现与启动诊断

### 自动发现、legacy 初始化与 5xx 回退
Codex 优先尝试更现代的协议发现路径，并在本地 stdio 服务器上启用自动发现。当最后一段 discovery 仍然返回 HTTP 5xx 时，代码不再把“最后一次失败”视为终局错误，而是允许回退到 legacy `initialize` 流程。该行为的保护条件包括：
- 当前传输尚未真正成功；
- 失败属于可恢复范围；
- 目标服务器允许降级到 legacy 握手；
- 没有需要保留的活跃工作连接被破坏。

此外，`retained_legacy` 与 `retain_on_failed_discovery` 会记录之前的连接入口；如果 discovery 最终失败，但旧连接仍未关闭，则把旧连接的 `client` 作为备用方案提供给下一次访问。这样可以避免 discovery 阶段的单次网络错误直接杀死整个可用的 stdio 链路。

```mermaid
flowchart TD
    Start["开始标准化启动"] --> Discovery["选择 DiscoverLocalStdio 或其他协议模式"]
    Discovery --> Transport["建立传输并发送 initialize 或 discovery"]
    Transport --> Status{"HTTP 状态"}
    Status -->|5xx| Fallback{"仍允许回退？"}
    Fallback -->|是| Legacy["改用 legacy initialize"]
    Fallback -->|否| Report["报告初始化和可用性错误"]
    Legacy --> Recheck{"仍失败？"}
    Recheck -->|是| RetainLegacy{"保留之前连接的 client"}
    Recheck -->|否| Ready["正常进入 ready 状态"]
    Status -->|2xx| Ready
    Status -->|其它非 5xx| Report
```

**图表来源**
- [connection_manager.rs:600-903](file://codex-rs/codex-mcp/src/connection_manager.rs#L600-L903)

### 传输间记住现代版本 offer
`CodexAppsStartupReconnectState` 在每次重试之间保存 `last_error`，而连接层面的 `AsyncManagedClient::new` 还会保存初始化成功后才拥有的 `server_capabilities`，并在后续工具发现失败时继续使用这些能力。这样即使 `list_tools` 或 App 目录刷新失败，也不会让下一次连接重建重新走一遍完整的能力协商流程。

### 启动警告携带最后一次 initialize 失败的 HTTP 状态码
`StartupOutcomeError::Failed` 通过 `is_authentication_required` 与 `http_status` 传播底层失败详情。启动失败分支会把 403、404 以及其它显式状态映射成可读 reason，例如：
- `authentication required; sign in to the MCP server`；
- `HTTP 403 Forbidden`；
- `HTTP 404 Not Found`；
- `HTTP response error`；
- TLS 证书错误、DNS 解析错误、connection refused、HTTP 请求失败、startup timed out、initialization failed。

这些信息随后进入 `StartupOutcomeError`，再由 `mcp_init_error_display` 生成面向用户的提示。对于 GitHub Copilot MCP 这类已知不支持 OAuth 的站点，还特别输出添加 personal access token 的可操作命令。

**章节来源**
- [connection_manager.rs:600-903](file://codex-rs/codex-mcp/src/connection_manager.rs#L600-L903)
- [rmcp_client.rs:420-560](file://codex-rs/codex-mcp/src/rmcp_client.rs#L420-L560)
- [rmcp_client.rs:927-930](file://codex-rs/codex-mcp/src/rmcp_client.rs#L927-L930)
- [startup.rs:55-144](file://codex-rs/codex-mcp/src/connection_manager/startup.rs#L55-L144)

## OAuth 凭据存储控制

### `mcp_oauth_credentials_store = "disabled"` 的影响
Host 可通过 `mcp_oauth_credentials_store_mode` 设置为 `disabled`，强制连接不读取本地 MCP OAuth 凭据存储。此时：
- Codex 连接时使用 host 提供的认证，而不是主动查本地凭据；
- 不会因此自动触发用户登录流程；
- 显式 OAuth 登录和 token 保存返回错误；
- 若安装期间已完成自动登录，则会跳过本次存储操作；
- 显式登出后仍保留已保存凭据，只是新连接默认不再读取。

在 EMA 路径中，`EmaConnectionAuth::for_storage_change` 比较 `was_disabled` 与 `now_disabled`，并对已在运行的连接做出区分。已经用账号完成的连接在存储模式切换时不会被替换，从而保证现有会话不受新的凭据存储策略影响；只有未就绪或未 pin 本地 grant 的连接才会生成新的连接身份，进而重新走认证链。

### Host 提供的认证如何生效
当 host 提供 `Authorization` header 或 bearer token，且不希望 Codex 读取本地 OAuth 凭据时，`EffectiveMcpServer::has_explicit_http_authorization` 会识别该配置。配合 `mcp_oauth_credentials_store_mode = "disabled"`，连接管理器会在 `McpServerConnectionIdentity` 与认证提供者构造阶段忽略本地密钥环读取，并把控制权交给 host。此路径与 `startup_timeout_sec`、`tools_timeout_sec`、`startup_readiness`、`startup_warning_emitted` 等诊断字段协同作用，让运维人员看到准确的失败原因。

**章节来源**
- [config_server_tests.rs:1-200](file://codex-rs/cloud-config/src/config_server_tests.rs#L1-L200)
- [ema_auth.rs:1-200](file://codex-rs/codex-mcp/src/ema_auth.rs#L1-L200)
- [server.rs:1-200](file://codex-rs/codex-mcp/src/server.rs#L1-L200)

## Apps 目录预取与缓存

### 新增 `AppsCatalogPersistence` 后端
`AppsCatalogPersistence<T>` 是一个连接级别的扩展点，描述 App 目录从 discovery 输入到写入的完整生命周期：
| 方法 | 含义 |
|---|---|
| `discovery_revision` | 捕获 discovery 输入；返回 `None` 表示本次操作不进行持久化 |
| `prefetch` | 在 MCP 启动之前提交一次有界读取 |
| `load` | 返回初始 snapshot，内部读者共享同一加载 future |
| `load_server_info` | 独立于工具快照加载服务端信息 |
| `store` | 以 `discover_revision` 标识写入接受过的 live listing |

`ConnectorRuntimeEntry::new` 会在 entry 创建时调用 `prefetch`，并以 `SnapshotState::Initial(revision, load)` 保存初始负载。若实际加载结果中的 `discovery_scope` 与当前 `client_scope` 不一致，则认为缓存项属于不同 discovery，返回空 snapshot；此时仍会继续后续 live discovery。

### 连接初始化时 advertise cached tools
Codex 连接管理器通过 `cached_startup_tools` 暴露可能已经在途的 Apps 目录。当连接处于启动等待阶段时，工具目录采集会：
1. 检查是否允许缓存启动；
2. 读取待处理的初始目录；
3. 若存在，则把它作为 binding 快照的一部分返回；
4. 若必须等待真实目录，则继续等待 `client()`；
5. 启动成功但工具发现失败时，仍可复用此前成功的 Apps 目录；
6. 若真实 listing 成功，则以 `discover_revision` 为 key 保存接受过的快照，并覆盖待处理缓存读取。

```mermaid
sequenceDiagram
    participant Entry as "ConnectorRuntimeEntry"
    participant Persistence as "AppsCatalogPersistence"
    participant Manager as "McpConnectionSet"
    participant Binding as "McpBinding"

    Entry->>Persistence: prefetch(identity, mcp, revision)
    Manager->>Entry: wait_for_binding_startup(server)
    Manager->>Entry: cached_startup_tools(None)
    Entry->>Persistence: load(identity, mcp, revision)
    Persistence-->>Entry: Option<snapshot>
    Entry-->>Manager: Pending initial snapshot
    Manager-->>Binding: 先暴露缓存工具
    Note over Entry,Persistence: 实时 listing 成功后使用 discover_revision 写回
    Entry->>Persistence: store(identity, mcp, revision, server_info, snapshot)
```

**图表来源**
- [catalog_persistence.rs:1-81](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L1-L81)
- [connector_runtime.rs:540-680](file://codex-rs/connectors/src/connector_runtime/mod.rs#L540-L680)
- [tool_catalog.rs:140-420](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L140-L420)

### 启动失败仍复用有效期内缓存
如果 Apps 目录预热已经完成，但后续工具列表刷新失败，Codex 不应因短暂的网络问题完全移除已发布的函数。当前实现会在 `capture_binding_with_metadata` 中调用 `reconnect_failed_startup`，并按需复用 `cached_startup_tools`。测试还验证了：
- 强制刷新必须替换等待中的连接而不能中断其他 Chat；
- 旧 binding 的资源访问在 replacement 完成后应失败；
- 新 binding 可以在旧 owner 退出后继续执行工具。

**章节来源**
- [runtime_shared_connection_tests.rs:1-179](file://codex-rs/codex-mcp/src/runtime_shared_connection_tests.rs#L1-L179)
- [tool_catalog.rs:420-933](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L420-L933)

## 出站 MCP 请求钩子

### 普通 extension server 与 hosted Apps 的 per-server hook
`McpRequestHookProvider` 以 `Arc<dyn McpRequestHook>` 形式附着在 `EffectiveMcpServer` 上。不同 provider 实例按 pointer equality 进行比较，因此更换 per-server 上下文时必须重建连接，避免一个 thread 的上下文误入另一个 thread 的连接。

钩子在以下时机处理消息体：
- 回复类消息没有 `method`，直接被跳过；
- 普通方法、工具调用或通知会带上 method 名和可选 `tool_name`；
- 钩子通过 `MetadataEdit::Set` / `MetadataEdit::Remove` 修改 `params._meta`；
- 钩子可追加单值的 X- 开头 HTTP 头；
- 重试时重用同一条 prepared edits，但会对新的 session metadata 再次应用；
- 保护键只允许扩展等同样的读保护语义，不允许改写 Codex 已有 marker。

### 受保护的 meta 与 HTTP 头
受保护字段包括：
- 元数据中的 `x-codex-turn-metadata`；
- 其中的 `openai/readOnly` 等 read-only marker；
- 所有运行时认证头；
- 保留名称、`x-openai-trusted-*`、`x-forwarded-*`、`x-envoy-*`、`*-authorization`、`*-token` 后缀等前缀与后缀。

钩子不能删除已有元数据，也不能重复插入多值 header。测试覆盖了路径有序原子更新、重试保留 fresh session metadata、嵌套 read-only marker 存活、以及受保护 header 拒绝等行为。

### 为 Apps 附加 request context
Hosted Apps 可通过 same hook 机制，在 outbound Streamable HTTP 请求和通知上追加 `params._meta` 字段。Codex 自有元数据和鉴权不会被子覆盖；hook 的 protected meta 校验防止任意下游端点篡改 read-only marker。`McpRequestHookProvider` 与 `server.rs` 的 `EffectiveMcpServer::with_request_hook`、`request_hook()` 共同完成装配。

```mermaid
flowchart TD
    Method["outbound method"] --> HasMethod{"含 method？"}
    HasMethod -->|否| Skip["跳过 hook"]
    HasMethod -->|是| Deserialize["_meta 反序列化"]
    Deserialize --> Hook["McpRequestHook.prepare(method, tool_name, meta)"]
    Hook --> Edits{"有元数据或头变更？"}
    Edits -->|否| Send["按原内容发送"]
    Edits -->|是| Validate["校验受保护 meta 与受保护 header"]
    Validate --> Apply["_meta 与 header 合并"]
    Apply --> Retry{"是否重试？"}
    Retry -->|是| Replay["对新的 _meta 再次 apply"]
    Retry -->|否| Send
```

**图表来源**
- [request_hook.rs:1-296](file://codex-rs/rmcp-client/src/request_hook.rs#L1-L296)
- [request_hook_tests.rs:1-296](file://codex-rs/rmcp-client/src/request_hook_tests.rs#L1-L296)
- [server.rs:1-200](file://codex-rs/codex-mcp/src/server.rs#L1-L200)

## Web 搜索描述与 model slug 匹配

### 默认 compact standalone 描述
`web.run` 的描述现在根据当前 step 的 model slug 选择：
- 若 slug 包含 `gpt-5.6-luna`、`gpt-5.6-sol`、`gpt-5.6-terra`、`gpt-6-astra`、`gpt-6-luna`、`gpt-6-sol`、`gpt-6.1-sol`、`gpt-6.1-terra`，则保留完整的示例与 usage hints；
- 若模型支持 literature search，则附加 arXiv 全文检索用途说明；
- 其它模型使用紧凑描述。

compact 描述重点包含：
- 必须浏览与不必浏览的决策边界；
- 引用规范，例如 Markdown 链接、就近引用、禁止纯 URL；
- 逐源字数限制与版权合规说明；
- 针对 Reddit 内容的特例。

### 支持的文学搜索能力
当 `supports_literature_search` 为真时，描述会加入 `literature_search_query` 的解释：标题与摘要搜索使用常规搜索，`literature_search_query` 还可检索论文正文。对于仅依赖 body text 的论点，明确建议使用文献搜索。

### schema 中与 model-facing 字段的关系
工具定义通过 `parse_tool_input_schema_without_compaction` 读取 schema，再交给 `commands_schema(self.supports_literature_search)` 组装。测试与 hosted 工具一致要求不带 compaction。`finance`、`weather`、`sports`、`time` 等 model-facing 字段不在工具描述中选择逻辑内做显式判断，因此它们对通用 compact 描述不产生额外分支。

**章节来源**
- [description.rs:1-43](file://codex-rs/ext/web-search/src/description.rs#L1-L43)
- [tool.rs:1-200](file://codex-rs/ext/web-search/src/tool.rs#L1-L200)
- [web_run_compact_description.md:1-61](file://codex-rs/ext/web-search/web_run_compact_description.md#L1-L61)

## MCP elicitation 整数精度
在 elicitating 表单中，数值边界和默认值以前可能被转成 `f64`，导致大于 `i64::MAX` 或精确整型边界的参数，例如 `9007199254740993`，在 JSON 序列化和 round-trip 后丢失精度，从而使服务端校验失败。现在的做法是：
- 不再把 numeric bounds 与 default 统一转成浮点数；
- 终端 UI 展示精确 integer 默认值和边界；
- 答案按整数运算校验；
- 端到端测试保留该预期，确保 elictation 表单不会因浮点转换造成回归。

```mermaid
flowchart LR
    Schema["numeric bounds / default"] --> Value["保持精确整型值"]
    Value --> Render["终端 UI 渲染"]
    Render --> User["用户输入"]
    User --> IntCheck["按整数规则校验"]
    IntCheck --> Valid{"等于边界或满足约束？"}
    Valid -->|是| Accept["接受请求"]
    Valid -->|否| Reject["拒绝并重试或提示"]
```

**图表来源**
- [compaction.rs:1-200](file://codex-rs/app-server/tests/suite/v2/compaction.rs#L1-L200)

## 插件与技能刷新
当 effective plugins 发生变化时，系统应当：
1. 清除 plugin 缓存；
2. 清除 skill 缓存；
3. 发布 `skills/changed`；
4. 让 TUI 在下次 turn 中使用新的 skill 列表；
5. 忽略晚到的 startup 响应，因为它会被更近一次的 refresh 填充的结果覆盖。

`host_skills` 测试验证了：
- 设置 extra roots 后发出 `skills/changed`；
- 安装新 skill 会使 subsequent turn 中的 developer prompt 包含它；
- 重复 turn 不会产生多余模型请求；
- 第一次请求仅显示初始 skill，第二次同时包含初始与新增 skill，之后保持稳定。

**章节来源**
- [host_skills.rs:1-193](file://codex-rs/app-server/tests/suite/v2/host_skills.rs#L1-L193)

## 详细组件分析

### 连接管理器：启动、状态、工具与资源聚合
连接管理器是 MCP 实现的中心枢纽，负责：
- 管理多个 MCP 服务器的连接生命周期；
- 发布启动状态、失败原因、就绪事件；
- 聚合各服务器的工具与资源；
- 处理模型可见性过滤、权限与审计元数据；
- 与事件流、网络策略、工具目录缓存协作；
- 保留 legacy 回退连接入口；
- 记录上一次失败时的 HTTP 状态码，用于诊断和用户提示。

关键类型包括连接条目、连接身份、启动超时、诊断指标、错误展示、Apps 目录缓存上下文、启动宽限期与工具过滤器等。它既支持独立私有连接，也支持进程内共享连接。

```mermaid
classDiagram
    class McpConnectionSet {
        +has_servers() bool
        +list_resources(server, params) Result
        +list_resource_templates(server, params) Result
        +read_resource(server, params) Result
        +add_trusted_access_context(tool, server, arguments, meta) Option<Value>
        +validate_required_servers() Result
    }

    class McpServerConnection {
        -identity Option<McpServerConnectionIdentity>
        -client AsyncManagedClient
        -legacy_fallback Arc~OnceLock<Arc<Self>>~
        -startup_timeout Duration
        +retained_legacy() Option
        +may_use_legacy_fallback() bool
        +retained_legacy(discovery_failure) OnceLock
        +reusable_client(desired) Option<ManagedClient>
    }

    class ToolInfo {
        +tool rmcp::model::Tool
        +meta Option<Value>
        +annotations Option<Annotations>
    }

    McpConnectionSet --> McpServerConnection : "管理多个"
    McpServerConnection --> ToolInfo : "聚合工具"
```

**图表来源**
- [connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [tool_catalog.rs:1-420](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L1-L420)

**章节来源**
- [connection_manager.rs:600-903](file://codex-rs/codex-mcp/src/connection_manager.rs#L600-L903)
- [required.rs:1-71](file://codex-rs/codex-mcp/src/connection_manager/required.rs#L1-L71)

### 连接池：进程内连接复用与会话租约
连接池的目标是在不破坏 Chat 级所有权的前提下复用本地 stdio 连接的 MCP 客户端。其行为仍围绕 `ConnectionKey`、`Entry`、`LeaseOwners`、`ConnectionLease` 和 `codex/connection-lease` 协商展开。新增行为对池本身影响较小，主要体现在：
- hook 或运行时认证 provider 不同时，缓存与连接匹配会受到影响；
- `mcp_oauth_credentials_store_mode = "disabled"` 会影响连接身份和可用连接匹配；
- 强制刷新时，旧的 waiting binding 不能阻止新的 pool 连接提前完成。

```mermaid
flowchart TD
    Start["请求获取连接"] --> Lookup["根据 ConnectionKey 查找 Entry"]
    Lookup --> Found{"找到兼容连接？"}
    Found -->|否| Create["创建 ManagedClientFuture"]
    Found -->|是| Lease["创建 ConnectionLease"]
    Create --> Negotiate["协商 codex/connection-lease 能力"]
    Negotiate --> Ready{"协商成功？"}
    Ready -->|是| Share["加入现有连接"]
    Ready -->|否| Private["使用私有连接"]
    Share --> Use["执化工具或资源"]
    Private --> Use
    Lease --> Use
    Use --> Release["释放服务端租约与本地引用"]
```

**图表来源**
- [connection_pool.rs:1-200](file://codex-rs/codex-mcp/src/connection_pool.rs#L1-L200)
- [runtime_shared_connection_tests.rs:1-179](file://codex-rs/codex-mcp/src/runtime_shared_connection_tests.rs#L1-L179)

**章节来源**
- [connection_pool.rs:1-200](file://codex-rs/codex-mcp/src/connection_pool.rs#L1-L200)

### RMCP 客户端生命周期：启动、初始化与重试
RMCP 客户端模块负责：
- 构造传输；
- 发送 initialize 或 discovery；
- 列出原始工具；
- 应用每服务器工具过滤器；
- 暴露缓存的 Codex Apps 工具；
- 处理非阻塞 Apps 发现；
- 管理 executor 发现的凭据；
- 实现指数退避重连与启动状态上报；
- 保存最后一次失败中的 HTTP 状态码；
- 在 retry 之间保留现代 capability offer。

常量定义了默认启动超时、默认工具超时、工具列表指标、Apps 重连退避区间，以及实验性能力标识。

```mermaid
sequenceDiagram
    participant Pool as "连接池"
    participant Client as "AsyncManagedClient"
    participant RMCP as "RmcpClient"
    participant Server as "MCP 服务器"

    Pool->>Client: 启动客户端
    Client->>RMCP: 建立传输
    RMCP->>Server: initialize 或 discovery
    Server-->>RMCP: 返回服务端信息与能力
    Client->>Server: list_tools
    Server-->>Client: 返回工具定义
    Client->>Client: 应用工具过滤与目录缓存
    Client-->>Pool: 返回 ManagedClient
    Note over Client,Server: 若失败则记录 http_status 并进入指数退避重连
```

**图表来源**
- [rmcp_client.rs:1-200](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L200)
- [managed_client.rs:1-177](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L1-L177)

**章节来源**
- [rmcp_client.rs:420-560](file://codex-rs/codex-mcp/src/rmcp_client.rs#L420-L560)
- [rmcp_client.rs:927-930](file://codex-rs/codex-mcp/src/rmcp_client.rs#L927-L930)

### 工具目录缓存：LRU、TTL 与变更追踪
工具目录缓存用于减少重复的 `list_tools` 开销，同时避免不安全复用：
- 进程级 LRU 缓存，容量与 TTL 可配置；
- 按服务器名、配置、运行时上下文、环境、客户端能力、连接身份组合生成缓存键；
- 支持可选启动宽限期，允许在目录尚未就绪时延迟等待；
- 当服务器声明刷新能力时，需要检查目录修订号是否可追踪；
- 对禁用缓存或过期的目录立即回退到真实查询。

当 server registration 带有 request hook、运行时认证 provider、EMA 认证或要求只读工具时，连接管理器会关闭该条目的工具目录缓存，以防跨线程上下文污染或缓存泄露。

**章节来源**
- [tool_catalog_cache.rs:1-200](file://codex-rs/codex-mcp/src/tool_catalog_cache.rs#L1-L200)
- [connection_manager.rs:600-903](file://codex-rs/codex-mcp/src/connection_manager.rs#L600-L903)

### 认证流程、令牌管理与安全策略
认证体系分为连接级认证提供者与运行时令牌解析：
- `McpAuthProvider` 支持固定凭证与运行时动态令牌；
- 运行时模式会校验目标 URL、选择认证策略、绑定 HTTP 客户端工厂；
- 如果运行时认证改变了网络策略，则拒绝复用已有连接；
- OAuth 相关配置、作用域、回调地址、刷新模式由 `mcp/mod.rs` 中的运行时配置统一管理；
- 企业托管认证、EMA、密钥环后端、登录状态均作为运行时参数传入；
- `mcp_oauth_credentials_store_mode = "disabled"` 时，新连接不再自动查询本地凭据。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Auth as "McpAuthProvider"
    participant Runtime as "运行时认证"
    participant Http as "HTTP 客户端"
    participant Server as "MCP 服务器"

    Caller->>Auth: resolve(context, url)
    Auth->>Runtime: 选择认证策略
    Runtime->>Http: 构建带令牌的 HTTP 客户端
    Http-->>Runtime: 返回绑定后的工厂
    Auth-->>Caller: 返回认证提供者与上下文
    Caller->>Server: 发起带认证头的请求
```

**图表来源**
- [auth.rs:1-200](file://codex-rs/codex-mcp/src/mcp/auth.rs#L1-L200)
- [mcp/mod.rs:1-200](file://codex-rs/codex-mcp/src/mcp/mod.rs#L1-L200)

**章节来源**
- [auth.rs:1-200](file://codex-rs/codex-mcp/src/mcp/auth.rs#L1-L200)
- [mcp/mod.rs:1-200](file://codex-rs/codex-mcp/src/mcp/mod.rs#L1-L200)

### 沙箱隔离机制与可信访问
沙箱机制通过以下路径实现：
- 运行时配置提供 `codex_self_exe` 与 `codex_linux_sandbox_exe`；
- `sandbox_executable` 以绝对路径探测主机二进制是否支持沙箱状态选项，并使用进程级缓存结果；
- README 明确说明 MCP 服务器可声明 `codex/sandbox-state` 能力，并在 `_meta` 中接收策略值与可选 launcher 路径；
- 可信访问上下文仅在满足严格条件时注入授权元数据，例如插件来源、环境变量、只读提示、零参工具等。

```mermaid
flowchart TD
    Call["工具调用"] --> CheckSandbox["检查沙箱能力"]
    CheckSandbox --> Probe["探测 codex 可执行文件"]
    Probe --> Supported{"支持沙箱状态？"}
    Supported -->|是| InjectMeta["注入 _meta 沙箱策略"]
    Supported -->|否| SkipMeta["不注入 launcher 或策略"]
    InjectMeta --> TrustedCheck["检查可信访问条件"]
    SkipMeta --> TrustedCheck
    TrustedCheck --> InjectTrust["注入可信访问上下文"]
    InjectTrust --> Execute["执行工具调用"]
```

**图表来源**
- [sandbox_executable.rs:1-50](file://codex-rs/codex-mcp/src/sandbox_executable.rs#L1-L50)
- [trusted_access.rs:1-200](file://codex-rs/codex-mcp/src/trusted_access.rs#L1-L200)
- [README.md:1-37](file://codex-rs/codex-mcp/README.md#L1-L37)

**章节来源**
- [sandbox_executable.rs:1-50](file://codex-rs/codex-mcp/src/sandbox_executable.rs#L1-L50)
- [trusted_access.rs:1-200](file://codex-rs/codex-mcp/src/trusted_access.rs#L1-L200)
- [README.md:1-37](file://codex-rs/codex-mcp/README.md#L1-L37)

### 资源访问与事件通知
资源客户端提供：
- 资源分页列表；
- 资源模板列表；
- 资源读取；
- 事件定义与订阅；
- 取消与清理；
- 与运行时和连接集的解耦访问。

事件订阅通过 `McpEventStream` 打开流式请求，在服务器移除或连接关闭时自动取消。

```mermaid
sequenceDiagram
    participant Client as "McpResourceClient"
    participant ConnMgr as "McpConnectionSet"
    participant Stream as "McpEventStream"
    participant Server as "MCP 服务器"

    Client->>ConnMgr: 列出资源或模板
    ConnMgr-->>Client: 返回分页结果
    Client->>ConnMgr: 读取资源
    ConnMgr-->>Client: 返回资源内容
    Client->>Stream: 打开事件订阅
    Stream->>Server: 发送 events/stream
    Server-->>Stream: 推送生命周期通知
    Stream-->>Client: 返回方法名与参数
```

**图表来源**
- [resource_client.rs:1-200](file://codex-rs/codex-mcp/src/resource_client.rs#L1-L200)
- [connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)

### 工具目录与权限控制
工具目录解析器负责：
- 从插件、配置、兼容性层、扩展来源注册 MCP 服务器；
- 计算注册优先级与冲突处理方式；
- 区分宿主拥有的 Apps 服务器与执行器发现的环境；
- 保留插件归属信息以便审计；
- 结合 `McpServerPermissions` 决定线程级或文件系统沙箱级权限；
- 将 request hook、request auth provider、只读工具要求等属性带入有效服务器装配。

```mermaid
classDiagram
    class McpServerRegistration {
        +name String
        +source McpServerSource
        +config McpServerConfig
        +credential_policy McpCredentialPolicy
        +protocol_mode Option<McpProtocolMode>
        +precedence RegistrationPrecedence
        +request_hook Option<McpRequestHookProvider>
    }

    class EffectiveMcpServer {
        +from_host_config(config) EffectiveMcpServer
        +with_request_hook(hook) Self
        +request_hook() Option
        +request_auth_provider() Option
        +can_discover_local_stdio(name, runtime_auth) bool
        +has_explicit_http_authorization(config) bool
    }

    class McpServerSource {
        <<enum>>
        Plugin
        SelectedPlugin
        Config
        Compatibility
        Extension
    }

    McpServerRegistration --> EffectiveMcpServer : "装配"
    McpServerRegistration --> McpServerSource : "来源"
```

**图表来源**
- [catalog.rs:1-200](file://codex-rs/codex-mcp/src/catalog.rs#L1-L200)
- [server.rs:1-200](file://codex-rs/codex-mcp/src/server.rs#L1-L200)

**章节来源**
- [catalog.rs:1-200](file://codex-rs/codex-mcp/src/catalog.rs#L1-L200)
- [server.rs:1-200](file://codex-rs/codex-mcp/src/server.rs#L1-L200)

### 模型可见绑定与调用准备
`McpBinding` 将连接集、客户端、配置与模型可见工具快照绑定在一起，并提供：
- 工具清单；
- 工具元数据；
- 准备调用；
- 资源与模板列表；
- 资源读取。

`PreparedMcpCall` 则锁定具体客户端、目录快照、超时与权限主体，确保一次调用不会漂移到其他连接。

```mermaid
classDiagram
    class McpBinding {
        -connections Arc<McpConnectionSet>
        -clients Arc<McpBindingClients>
        -config Arc<McpConfig>
        -tools Arc<[ToolInfo]>
        -calls HashMap
        +tools() &[ToolInfo]
        +prepare_call(server, tool) Option<PreparedMcpCall>
        +list_resources(server, params) Result
        +read_resource(server, params) Result
    }

    class PreparedMcpCall {
        -connections Arc<McpConnectionSet>
        -client Arc<ManagedClient>
        -catalog_snapshot Arc<ToolCatalogSnapshot>
        -tool_info PreparedToolInfo
        +tool_info() ToolInfo
    }

    McpBinding --> PreparedMcpCall : "准备调用"
```

**图表来源**
- [binding.rs:1-200](file://codex-rs/codex-mcp/src/binding.rs#L1-L200)

**章节来源**
- [binding.rs:1-200](file://codex-rs/codex-mcp/src/binding.rs#L1-L200)

## 依赖关系分析
`codex-mcp` crate 依赖多个内部子系统，形成清晰的分层依赖：

```mermaid
graph LR
    CodexMcp["codex-mcp"] --> Rmcp["rmcp<br/>MCP 协议模型"]
    CodexMcp --> RmcpClient["codex-rmcp-client<br/>RMCP 客户端抽象"]
    CodexMcp --> Config["codex-config<br/>MCP 配置"]
    CodexMcp --> ExecServer["codex-exec-server<br/>执行环境"]
    CodexMcp --> Login["codex-login<br/>认证管理"]
    CodexMcp --> ModelProvider["codex-model-provider<br/>模型提供者"]
    CodexMcp --> Http["codex-http-client<br/>HTTP 客户端"]
    CodexMcp --> Otel["codex-otel<br/>遥测"]
    CodexMcp --> Protocol["codex-protocol<br/>协议消息"]
    CodexMcp --> Connectors["codex-connectors<br/>连接器与 AppsCatalogPersistence"]
```

**图表来源**
- [Cargo.toml:1-64](file://codex-rs/codex-mcp/Cargo.toml#L1-L64)

**章节来源**
- [Cargo.toml:1-64](file://codex-rs/codex-mcp/Cargo.toml#L1-L64)

## 性能考量
- **连接复用**：通过 `McpConnectionPool` 复用本地 stdio 连接，减少进程启动与握手成本；
- **工具目录缓存**：`McpToolCatalogCache` 使用 LRU 与 TTL 降低频繁 `list_tools` 的网络与序列化开销；
- **异步与取消**：大量使用 `tokio`、`futures`、`CancellationToken`，避免阻塞与泄漏；
- **指数退避重连**：对 Codex Apps 等非关键服务实现重连退避，防止雪崩；
- **诊断指标**：暴露连接数、工具列表耗时、刷新耗时等指标，便于监控；
- **按需加载**：Apps 工具目录与非关键能力保持非阻塞，避免拖慢主启动路径；
- **最小化共享锁竞争**：将工具目录快照与客户端启动分离，减少 Chat 间互相等待；
- **Hooks 缓存**：prepared edits 对重试复用，但仍会尊重新的 session metadata；
- **Apps 预取**：`AppsCatalogPersistence::prefetch` 在 MCP 启动前提交缓存读取，缩短初始 bind 时间；
- **失败快速复用**：Apps 或早期目录可用于 binding，避免短暂启动失败导致整轮模型调用降级。

[本节为通用性能建议，不直接分析具体代码片段]

## 故障排查指南
常见问题和定位思路：
- **连接无法启动**：检查启动超时、认证是否被拒绝、传输是否可用；查看 `StartupOutcomeError`、`http_status` 及连接诊断指标；
- **HTTP 5xx 后仍期望 fallback**：确认最后一次 discovery 失败是否被识别为可回退，以及 legacy `initialize` 是否被允许；
- **工具列表为空**：确认目录缓存是否被禁用、TTL 是否过期、服务器是否返回空列表；
- **OAuth 登录失败**：核对 OAuth 作用域、回调端口、回调 URL、刷新模式、密钥环后端和 `mcp_oauth_credentials_store_mode`；
- **`mcp_oauth_credentials_store = disabled` 仍读取本地凭据**：检查是否在 EMA 连接中已由 ready 连接保留 account identity，或是否需要重建连接；
- **沙箱能力缺失**：确认 `codex_self_exe` 路径是否正确，是否通过 `supports_sandbox_state` 探测；
- **事件订阅中断**：检查服务器移除信号、连接关闭、取消通知；
- **认证导致连接失效**：运行时认证改变网络策略时会拒绝复用连接，需重建连接；
- **hook 被拒绝**：检查是否尝试删除已有 meta、改写 `x-codex-turn-metadata.readOnly`、或设置受保护 HTTP header；
- **Web 搜索描述不符预期**：检查当前 model slug 是否命中 selected slug 表，`literature_search_query` 是否被正确解释；
- **elicitating 数值异常**：确认前端未将 numeric bounds 转成 float，校验侧应保持整数边界；
- **Plugins 或 skills 不更新**：检查 effective plugins 变化是否清除缓存并发布 `skills/changed`，同时观察晚到 startup 是否已被 replace 覆盖。

**章节来源**
- [rmcp_client.rs:420-560](file://codex-rs/codex-mcp/src/rmcp_client.rs#L420-L560)
- [startup.rs:55-144](file://codex-rs/codex-mcp/src/connection_manager/startup.rs#L55-L144)
- [connection_pool.rs:1-200](file://codex-rs/codex-mcp/src/connection_pool.rs#L1-L200)
- [auth.rs:1-200](file://codex-rs/codex-mcp/src/mcp/auth.rs#L1-L200)
- [server.rs:1-200](file://codex-rs/codex-mcp/src/server.rs#L1-L200)
- [request_hook.rs:1-296](file://codex-rs/rmcp-client/src/request_hook.rs#L1-L296)
- [description.rs:1-43](file://codex-rs/ext/web-search/src/description.rs#L1-L43)
- [host_skills.rs:1-193](file://codex-rs/app-server/tests/suite/v2/host_skills.rs#L1-L193)

## 结论
Codex CLI 的 MCP 实现以连接管理为核心，围绕连接复用、工具目录缓存、认证提供者、出站请求钩子、Apps 目录预取、沙箱与可信访问、资源与事件订阅构建了完整的安全可控扩展点。它既满足模型侧工具调用的稳定性需求，也为上游 TUI、Agent、插件和 hosted Apps 提供了清晰的集成边界。

对于使用者而言，理解 `McpRuntime`、`McpBinding`、`McpConnectionSet`、`McpConnectionPool`、`AsyncManagedClient`、`McpToolCatalogCache`、`McpRequestHookProvider` 以及 `AppsCatalogPersistence` 之间的关系，是正确使用 MCP 能力的关键。新增的诊断状态码、OAuth 存储模式、请求钩子和 Apps 目录预取，主要让部署者能够用更少猜测定位失败原因，并通过可扩展机制把上下文安全地送达下游 MCP 服务器。

## 附录

### MCP 服务器配置示例
以下字段来自运行时配置结构，可用于描述 MCP 服务器行为：
- `chatgpt_base_url`：ChatGPT 托管 Apps MCP 服务器基地址；
- `apps_mcp_product_sku`：传递给宿主 Apps 服务器的产品 SKU；
- `requires_read_only_mcp_tools`：是否要求服务器端只读过滤；
- `codex_home`：OAuth 状态与 App 工具缓存目录；
- `mcp_enterprise_managed_auth`：企业托管 IdP；
- `mcp_ema_cancellation`：仅 retiring EMA 连接和 pending exchange；
- `mcp_oauth_credentials_store_mode`：OAuth 令牌存储模式，支持 `disabled`；
- `oauth_refresh_mode`：OAuth 刷新所有权；
- `auth_keyring_backend_kind`：密钥环后端；
- `mcp_oauth_callback_port`：本地回调端口；
- `mcp_oauth_callback_url`：回调地址覆盖；
- `optional_mcp_startup_grace`：可选服务器启动宽限期；
- `mcp_tool_list_changed`：收到 tools/list_changed 后刷新普通服务器目录；
- `approval_policy`：工具调用与 elicitation 审批策略；
- `permission_profile`：权限画像；
- `server_permissions`：服务器级权限；
- `codex_self_exe`、`codex_linux_sandbox_exe`：沙箱可执行文件；
- `apps_enabled`、`apps_early_resource_discovery`：Apps 功能开关；
- `discover_local_stdio`：优先尝试本地 stdio 协议发现。

**章节来源**
- [mcp/mod.rs:1-200](file://codex-rs/codex-mcp/src/mcp/mod.rs#L1-L200)

### 客户端集成指南
推荐集成步骤：
1. 构建 `McpConfig`，填入 OAuth、审批、权限、沙箱、Apps 配置及 `mcp_oauth_credentials_store_mode`；
2. 如需要 per-server 请求上下文，构造 `McpRequestHookProvider` 并随 registration 传入；
3. 通过 `McpRuntime` 初始化连接集；
4. 使用 `McpBinding` 获取模型可见工具清单；
5. 使用 `prepare_call` 绑定具体工具与客户端；
6. 通过 `McpResourceClient` 访问资源与事件；
7. 如需 host-supplied Apps 目录预取，实现 `AppsCatalogPersistence` 并在连接器 runtime 上挂载；
8. 在 Chat 结束时释放连接租约，避免连接泄漏；
9. 监控连接数、工具列表耗时、刷新耗时、`http_status` 和诊断 warning；
10. 如果观察到 startup 5xx，检查最后的 `initialize` 失败原因、fallback 条件、DNS/TLS、URL 和认证 header。

**章节来源**
- [lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [binding.rs:1-200](file://codex-rs/codex-mcp/src/binding.rs#L1-L200)
- [request_hook.rs:1-296](file://codex-rs/rmcp-client/src/request_hook.rs#L1-L296)
- [catalog_persistence.rs:1-81](file://codex-rs/connectors/src/connector_runtime/catalog_persistence.rs#L1-L81)
- [resource_client.rs:1-200](file://codex-rs/codex-mcp/src/resource_client.rs#L1-L200)