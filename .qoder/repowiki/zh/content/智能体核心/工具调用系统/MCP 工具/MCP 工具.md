# MCP 工具

<cite>
**本文引用的文件**   
- [codex-mcp/lib.rs](file://codex-rs/codex-mcp/src/lib.rs)
- [core/mcp_tool_call.rs](file://codex-rs/core/src/mcp_tool_call.rs)
- [core/mcp_tool_approval_templates.rs](file://codex-rs/core/src/mcp_tool_approval_templates.rs)
- [core/mcp_openai_file.rs](file://codex-rs/core/src/mcp_openai_file.rs)
- [connectors/src/lib.rs](file://codex-rs/connectors/src/lib.rs)
- [protocol/dynamic_tools.rs](file://codex-rs/protocol/src/dynamic_tools.rs)
- [app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts)
- [app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts)
- [app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts](file://codex-rs/app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts)
</cite>

## 目录
1. [简介](#简介)
2. [组件范围与边界](#组件范围与边界)
3. [MCP 运行时入口与公开 API](#mcp-运行时入口与公开-api)
4. [工具绑定、可见性与准备调用](#工具绑定可见性与准备调用)
5. [连接与会话管理](#连接与会话管理)
6. [工具执行流程](#工具执行流程)
7. [动态工具返回值结构](#动态工具返回值结构)
8. [Codex Apps 工具增强](#codex-apps-工具增强)
9. [OpenAI 文件参数桥接](#openai-文件参数桥接)
10. [可审批模板与认证交互](#可审批模板与认证交互)
11. [安全、权限与审计](#安全权限与审计)
12. [协议实现要点与开发指南](#协议实现要点与开发指南)
13. [依赖关系分析](#依赖关系分析)
14. [性能与可扩展性](#性能与可扩展性)
15. [故障排查指南](#故障排查指南)
16. [结论](#结论)

## 简介
本文档说明 Codex 仓库中面向模型的工具调用栈：上层运行时代码通过 `codex-mcp` 暴露的 `PreparedMcpCall`、`ToolInfo`、`SandboxState`、可信访问上下文和认证交互 API，完成从 MCP 工具发现到远端工具调用的完整生命周期；并说明 `codex/core` 如何将会话、审批、审计、沙箱策略以及 OpenAI 文件上传集成到这一路径中。

需要特别注意：旧版以“模型级 MCP Search 路由”描述的实现已不存在。源码目录中不再包含 `codex-rs/codex-mcp/src/model_search.rs` 或 `codex-rs/core/src/model_search.rs`，也不存在 `connector_openai_search_service.web_run` 这类动态选择搜索提供者的代码。当前行为由调用上下文决定：对于 MCP 工具，核心层解析 JSON 参数、注入托管文件上传和调用元数据、走 MCP 调用流程；对于普通 App/Connector 行为，则通过 `connectors` 中的连接器运行时管理。因此，不能把文档中仍存在的“模型列表 / web_search_provider”等概念当作真实实现继续扩展。

本次更新还会补充动态工具返回值的结构化内容与错误形式，以及 `PromptWellbeingResult` 的类型含义。这些类型属于生成产物：Rust 侧在 `codex-rs/protocol/src/dynamic_tools.rs` 等模块使用 `ts_rs::TS` 导出后，再由构建流程生成 `app-server-protocol/schema/typescript/v2` 下的 TypeScript 定义。

**章节来源**
- [codex-mcp/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [core/mcp_tool_call.rs:1-60](file://codex-rs/core/src/mcp_tool_call.rs#L1-L60)
- [protocol/dynamic_tools.rs:1-200](file://codex-rs/protocol/src/dynamic_tools.rs#L1-L200)
- [app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts:1-10](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts#L1-L10)
- [app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts:1-5](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts#L1-L5)
- [app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts:1-8](file://codex-rs/app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts#L1-L8)

## 组件范围与边界
Codex 对 MCP 工具有两层主要关注点：

| 层次 | 归属模块 | 主要责任 | 不应承担的责任 |
|---|---|---|---|
| 协议与连接层 | `codex-mcp` | 暴露 `McpBinding`、`PreparedMcpCall`、`ToolInfo`、`SandboxState`、认证交互与连接能力 | 不处理会话审批、Turn 上下文、OpenAI 文件上传业务逻辑 |
| 调用集成层 | `codex/core`（`mcp_tool_call.rs`） | 解析工具参数、计算调用项、构造审核请求、注入托管上下文、记录指标、处理错误结果 | 不直接管理 RMCP 传输、连接池或底层握手 |
| 文件参数桥接 | `codex/core`（`mcp_openai_file.rs`） | 读取 `_meta["openai/fileParams"]`、上传文件、改写工具参数 | 不定义 MCP 工具元数据格式本身 |
| 连接器运行时 | `codex-connectors` | 承载 `ConnectorRuntimeManager` 及后端应用工具的运行期结构 | 不在本仓库 MCP 协议文件中直接声明为独立 crate，但被 `codex-mcp` 作为向后兼容别名使用 |
| 动态工具响应 | `codex-protocol`、`app-server-protocol/typescript v2` | 定义 `DynamicToolCallResult`、`DynamicToolResultFormat` 和 `PromptWellbeingResult`，并由 Rust → TypeScript 生成器导出 | 不是独立的 MCP 服务器协议，而是 Core 层与应用协议之间的返回值契约 |

```mermaid
graph TB
    Core["core<br/>mcp_tool_call.rs"] --> McpApi["codex-mcp<br/>公开 API"]
    Core --> Approval["mcp_tool_approval_templates.rs"]
    Core --> OpenaiFile["mcp_openai_file.rs"]
    Core --> DynamicTools["dynamic_tools.rs"]
    DynamicTools --> TSv2["app-server-protocol<br/>typescript v2 生成产物"]
    McpApi --> Binding["binding.rs"]
    McpApi --> Pool["connection_pool.rs"]
    McpApi --> Rmcp["rmcp_client.rs"]
    McpApi --> Sandbox["sandbox_metadata.rs"]
    McpApi --> Connectors["connectors::ConnectorRuntimeManager<br/>向后兼容类型别名"]
```

**图表来源**
- [codex-mcp/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [core/mcp_tool_call.rs:1-60](file://codex-rs/core/src/mcp_tool_call.rs#L1-L60)
- [core/mcp_openai_file.rs:1-20](file://codex-rs/core/src/mcp_openai_file.rs#L1-L20)
- [protocol/dynamic_tools.rs:1-200](file://codex-rs/protocol/src/dynamic_tools.rs#L1-L200)

**章节来源**
- [codex-mcp/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [core/mcp_tool_call.rs:1-60](file://codex-rs/core/src/mcp_tool_call.rs#L1-L60)
- [core/mcp_openai_file.rs:1-20](file://codex-rs/core/mcp_openai_file.rs#L1-L20)
- [connectors/src/lib.rs](file://codex-rs/connectors/src/lib.rs)
- [protocol/dynamic_tools.rs:1-200](file://codex-rs/protocol/src/dynamic_tools.rs#L1-L200)

## MCP 运行时入口与公开 API
`codex-mcp` 的 `lib.rs` 不是单一启动器，而是公开 `codex-mcp` 所有子模块的稳定 API 给 `codex/core` 和其他消费方。重点包括：

- 工具与绑定：`McpBinding`、`PreparedMcpCall`、`ToolInfo`、`CodexAppsToolSnapshot`、`tool_is_model_visible`
- 连接：`McpConnectionPool`、`McpProtocolMode`、`NetworkPolicyMetadata`、`NetworkPolicyMetadataProvider`
- 事件与资源：`McpEventStreamOpener`、`McpResourceClient`、`McpResourcePage`、`McpEventNotification`
- 运行时：`McpRuntime`、`McpRuntimeInput`、`McpStartupPolicy`、`McpToolCallResult`、`McpToolStartup`
- 认证：`ElicitationLifecycle`、EMA/OAuth 相关能力与状态快照函数
- 沙箱：`SandboxState`、沙箱元数据能力键
- 服务器与注册：`EffectiveMcpServer`、`McpCatalogBuilder`、`ResolvedMcpCatalog`、`McpServerRegistration`
- 插件配置：`parse_agent_plugin_mcp_config`、`parse_executor_plugin_mcp_config`、`normalize_executor_plugin_mcp_declarations`

此外，还定义了向后兼容的类型别名：
- `CodexAppsToolsCache = codex_connectors::ConnectorRuntimeManager<ToolInfo>`
- `CodexAppsToolsCacheKey = codex_connectors::ConnectorRuntimeContextKey`

这些别名说明：模型侧看到的“App 工具集合”在实现上由连接器运行时管理器承载，而不是由 `codex-mcp` 自己重新实现一个完整的进程调度器。

**章节来源**
- [codex-mcp/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

## 工具绑定、可见性与准备调用
### ToolInfo 与模型可见工具
`ToolInfo` 保存 MCP 工具原始定义，同时提供可调用名称和命名空间信息。工具名会经过规范化、去重和冲突解决，使 Responses API 暴露的工具名稳定且长度受控。工具可见性还与服务器配置有关，只有符合启用规则、未被禁用，并且由连接管理器判断为模型可见的工具才会进入客户端工具目录。

### PreparedMcpCall
`PreparedMcpCall` 是“已经具备连接和执行上下文，但尚未发送工具调用”的句柄。它合并超时、缓存工具信息、注入可信访问上下文、并在共享租约上下文中执行远端调用。它的存在使上层能够先完成权限检查、审批和用户交互，再真正触发网络 I/O。

### 关键契约
- 工具元数据可能包含连接器专用信息；
- 某些调用会使用 `openai/fileParams` 元数据在运行期上传文件；
- `McpPermissionSource` 区分环境权限与线程权限；
- `TrustedAccessContext` 只能用于特定受信任场景；
- 所有调用最终通过底层 MCP 通道发送给远端服务器。

**章节来源**
- [codex-mcp/lib.rs:1-38](file://codex-rs/codex-mcp/src/lib.rs#L1-L38)
- [codex-mcp/binding.rs](file://codex-rs/codex-mcp/src/binding.rs)
- [codex-mcp/tools.rs](file://codex-rs/codex-mcp/src/tools.rs)

## 连接与会话管理
连接层的主要职责是建立、复用和释放 MCP 服务器连接。`McpConnectionPool` 通过连接键控制物理连接的共享生命周期：相同服务器的连接可以根据身份、账户、OAuth 存储、协议模式和启动限制决定是否复用。现代协议下，若服务器支持连接租约，连接可以协商共享；否则回退到私有连接。

关键设计原则：
- 连接身份变化应重建连接；
- 启动失败需要诊断日志与指标；
- 并发工具调用应在共享租约作用域内执行，避免竞态；
- 关闭路径要优先取消请求作用域，再释放连接。

该部分的详细实现位于 `connection_pool.rs`、`rmcp_client.rs`、`server.rs`、`connection_manager.rs` 等内部模块。

**章节来源**
- [codex-mcp/connection_pool.rs](file://codex-rs/codex-mcp/src/connection_pool.rs)
- [codex-mcp/rmcp_client.rs](file://codex-rs/codex-mcp/src/rmcp_client.rs)
- [codex-mcp/server.rs](file://codex-rs/codex-mcp/src/server.rs)

## 工具执行流程
`core/mcp_tool_call.rs` 中的 `handle_mcp_tool_call` 是核心层执行 MCP 工具的主入口之一。其主流程如下：

1. 将字符串形式的工具参数解析为 JSON；解析失败会返回带错误的 `CallToolResult`，而不是抛出不一致异常。
2. 构造 `McpInvocation`，记录服务器、环境 ID、工具和参数。
3. 如果 `PreparedMcpCall` 可用，检查是否为 `CODEX_APPS_MCP_SERVER_NAME`，并根据是否因目录刷新导致关联的连接失效来判断是否需要保持或更换连接。
4. 对 `openai/fileParams` 中声明的文件参数执行上传与改写。
5. 按 Connector/App 工具审批规则渲染审核问题、收集展示参数、生成持久化元数据。
6. 发起 MCP 调用后，检查结果是否携带认证交互标记，并按需构建用户交互请求。
7. 通过钩子与生命周期方法输出结果、记录和追踪指标。

```mermaid
sequenceDiagram
    participant Caller as "上层调用方"
    participant Handler as "handle_mcp_tool_call"
    participant FileBridge as "mcp_openai_file"
    participant Approval as "mcp_tool_approval_templates"
    participant Mcp as "MCP 运行时代码"

    Caller->>Handler: 传入参数与 ToolInfo
    Handler->>Handler: 解析 JSON 参数
    Handler->>FileBridge: rewrite_mcp_tool_arguments_for_openai_files(...)
    FileBridge-->>Handler: 重写后的参数或原值
    Handler->>Approval: 渲染审批模板与显示参数
    Handler->>Mcp: 获取 PreparedMcpCall 并执行
    Mcp-->>Handler: CallToolResult 或认证交互失败
    Handler->>Handler: 处理认证失败、指标记录与结果后处理
    Handler-->>Caller: 最终 MCP 工具调用结果
```

**图表来源**
- [core/mcp_tool_call.rs:120-220](file://codex-rs/core/src/mcp_tool_call.rs#L120-L220)
- [core/mcp_tool_call.rs:575-593](file://codex-rs/core/src/mcp_tool_call.rs#L575-L593)

**章节来源**
- [core/mcp_tool_call.rs:1-220](file://codex-rs/core/src/mcp_tool_call.rs#L1-L220)
- [core/mcp_tool_call.rs:575-593](file://codex-rs/core/src/mcp_tool_call.rs#L575-L593)

## 动态工具返回值结构
动态工具的返回值不是单纯的文本内容数组。根据 Rust 侧 `codex-protocol` 中的 `DynamicToolCallResult` 枚举及其 `ts_rs::TS` 导出行为，TypeScript 产物 `DynamicToolCallResult` 现在是以下联合类型：

| 字段组合 | 语义 | 典型来源 |
|---|---|---|
| `{contentItems, success}` | 保留原有内容项序列，同时带上调用成功标志 | `DynamicToolResponse` |
| `{structuredContent: JsonValue, success: boolean}` | 返回任意结构化 JSON，并把 `isError` 由 `success` 推导 | `DynamicToolCallResult::StructuredContent` |
| `{errorMessage: string, success: false}` | 表示显式失败的错误结果 | `DynamicToolCallResult::Error` |

新增常量类型 `DynamicToolResultFormat` 目前只包含 `"structuredContent"`，用于把结构化内容形式与既有内容项形式分开标注。Core 层在 `tools/handlers/dynamic.rs` 中把 `StructuredContent` 和 `Error` 转换为本地结果对象：结构化内容会被序列化为 `structuredContent` 字段附加到文本结果之上，而错误结果则以 `isError: true` 和 `errorMessage` 作为文本提示返回。这样，调用方既可以看到可读文本，也可以拿到结构化数据。

因此，“W094 动态工具返回值”表格应从只包含内容项扩展为上述三种明确形状，并在注释中标明 TypeScript 定义来自 `app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts`，格式枚举来自 `DynamicToolResultFormat.ts`，而 `PromptWellbeingResult` 由同一生成链路导出，描述单个评分输入项的 well-being 评估。

`PromptWellbeingResult` 包含三个字段：

| 字段 | 类型 | 含义 |
|---|---|---|
| `inputItemId` | `string` | 被测评分输入项的唯一标识 |
| `scores` | `Record<string, number>` | 标签到数值评分的映射 |
| `labels` | `Array<string>` | 评分维度对应的可读标签 |

这个类型通常随 prompt 决策历史一起出现在应用协议 v2 消息中；Rust 侧通过 `app-server-protocol` 的 `v2/item.rs` 把 `PromptWellbeingResult` 重新导出为协议字段，测试也演示了 `promptWellbeingResults` 的空值、空数组与带 `U-S4` 评分等往返场景。

```mermaid
flowchart TD
    RustEnum["DynamicToolCallResult<br/>Rust 枚举"] --> Generation["ts_rs::TS 生成过程"]
    Generation --> TSUnion["typescript v2<br/>DynamicToolCallResult 联合类型"]
    RustEnum --> Format["DynamicToolResultFormat<br/>\"structuredContent\""]
    RustEnum --> Wellbeing["PromptWellbeingResult<br/>inputItemId + scores + labels"]
    TSUnion --> Consumers["Core 动态工具处理器<br/>TUI 与外部消费者"]
```

**图表来源**
- [protocol/dynamic_tools.rs:60-100](file://codex-rs/protocol/src/dynamic_tools.rs#L60-L100)
- [app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts:1-10](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts#L1-L10)
- [app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts:1-5](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts#L1-L5)
- [app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts:1-8](file://codex-rs/app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts#L1-L8)
- [core/tools/handlers/dynamic.rs:180-240](file://codex-rs/core/src/tools/handlers/dynamic.rs#L180-L240)

**章节来源**
- [protocol/dynamic_tools.rs:60-100](file://codex-rs/protocol/src/dynamic_tools.rs#L60-L100)
- [app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts:1-10](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts#L1-L10)
- [app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts:1-5](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts#L1-L5)
- [app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts:1-8](file://codex-rs/app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts#L1-L8)
- [core/tools/handlers/dynamic.rs:180-240](file://codex-rs/core/src/tools/handlers/dynamic.rs#L180-L240)

## Codex Apps 工具增强
`CODEX_APPS_MCP_SERVER_NAME` 是一个特殊的 MCP 服务器标识。当目标服务器是该名字时，核心层对调用有额外行为：
- 检查并维护由发布连接生成的 `apps_invocation_context`，避免目录刷新后错误地把调用发到不拥有原始上下文的连接；
- 只在目标为 `CODEX_APPS_MCP_SERVER_NAME` 时解析 `connector_id`、`connector_name`、托管上传上下文、应用 UI、审计元数据和认证交互；
- 对非认证失败的普通错误结果仍照常返回；
- 对连接器认证失败结果才触发认证或链接类交互。

这意味着 “Codex Apps 工具” 在 MCP 语义之上多了一层 connector/app 层面的附加属性，但不改变它仍是 MCP 工具调用的基本形态。

**章节来源**
- [core/mcp_tool_call.rs:198-205](file://codex-rs/core/src/mcp_tool_call.rs#L198-L205)
- [core/mcp_tool_call.rs:450-457](file://codex-rs/core/src/mcp_tool_call.rs#L450-L457)
- [core/mcp_tool_call.rs:941-1005](file://codex-rs/core/src/mcp_tool_call.rs#L941-L1005)
- [core/mcp_tool_call.rs:1244-1305](file://codex-rs/core/src/mcp_tool_call.rs#L1244-L1305)

## OpenAI 文件参数桥接
`core/mcp_openai_file.rs` 的职责很窄也很明确：它不定义 MCP 工具 schema，只负责把上游声明的文件参数转化为下游所需的上传后参数形式。

核心行为：
- 如果工具 metadata 中没有 `openai/fileParams`，直接返回原参数；
- 若参数为空或非对象，提前退出；
- 遍历声明字段，匹配参数对象中的字段；
- 对字符串路径逐项上传；对数组中的每个字符串路径单独索引化处理；
- 对其他类型不做改写；
- 仅在值发生变化时才返回重写后的参数对象。

文件上传约束包括：
- 需要有效的 ChatGPT 认证；
- 必须使用后端认证；
- 如果文件系统策略要求沙箱读权限但未授予全盘读取，需要打开沙箱文件系统；
- 若所选执行器不支持沙箱文件流式读取，会返回错误；
- 仅把文件路径验证为实际文件后继续上传；
- 使用 `HostedFileUploadContext` 配合托管上传逻辑。

```mermaid
flowchart TD
    Start["收到 arguments 和 openai/fileParams"] --> HasMeta{"是否有文件参数声明？"}
    HasMeta -->|否| ReturnOriginal["返回原参数"]
    HasMeta -->|是| ParseArgs["解析为对象"]
    ParseArgs --> ForEachField["遍历声明字段"]
    ForEachField --> Match{"参数中包含该字段？"}
    Match -->|否| NextField["下一个字段"]
    Match -->|是| Upload["读取路径、验证、上传"]
    Upload --> Rewrite["改写为上传后 payload"]
    Rewrite --> Changed{"参数是否变化？"}
    Changed -->|是| ReturnRewritten["返回新参数"]
    Changed -->|否| ReturnOriginal
```

**图表来源**
- [core/mcp_openai_file.rs:21-55](file://codex-rs/core/src/mcp_openai_file.rs#L21-L55)
- [core/mcp_openai_file.rs:57-110](file://codex-rs/core/src/mcp_openai_file.rs#L57-L110)
- [core/mcp_openai_file.rs:112-200](file://codex-rs/core/src/mcp_openai_file.rs#L112-L200)

**章节来源**
- [core/mcp_openai_file.rs:1-200](file://codex-rs/core/src/mcp_openai_file.rs#L1-L200)
- [core/mcp_tool_call.rs:575-593](file://codex-rs/core/src/mcp_tool_call.rs#L575-L593)

## 可审批模板与认证交互
可审批模板模块 `mcp_tool_approval_templates.rs` 负责把 Connector/App 工具的敏感操作转为人类可读的审批问题与参数展示。其核心结构：

- `RenderedMcpToolApprovalTemplate`：渲染后的问题、提示消息和工具参数展示；
- `RenderedMcpToolApprovalParam`：单个参数的显示名、名称与值；
- `ConsequentialToolMessageTemplate`：按 connector_id、server_name、tool_title 精确匹配的可审批模板；
- `schema_version`：模板文件版本保护，版本不匹配时记录警告并放弃模板渲染。

典型流程：
1. 加载内置模板 JSON；
2. 校验 schema version；
3. 根据 server_name、connector_id、tool_title 查找模板；
4. 用 connector_name 替换模板变量；
5. 按模板中 `template_params` 提取显示字段，其余字段按名称排序展示；
6. 如果模板无效或缺少必需字段，则返回 `None`，上层退回到默认审批行为。

认证交互方面，核心层会在结果检测到连接器认证失败时调用 `build_auth_elicitation_plan`，并通过 `request_mcp_server_elicitation` 向 MCP 服务器请求交互式授权流程；这并不意味着底层一定实现了完整 OAuth 前端，而是把交互意图和计划传递给协议调用方。

**章节来源**
- [core/mcp_tool_approval_templates.rs:1-60](file://codex-rs/core/src/mcp_tool_approval_templates.rs#L1-L60)
- [core/mcp_tool_approval_templates.rs:150-220](file://codex-rs/core/src/mcp_tool_approval_templates.rs#L150-L220)
- [core/mcp_tool_call.rs:971-1005](file://codex-rs/core/src/mcp_tool_call.rs#L971-L1005)

## 安全、权限与审计
MCP 工具的安全机制分布在多处：

| 主题 | 位置 | 行为 |
|---|---|---|
| 权限来源 | `codex_mcp::McpPermissionSource` | 区分环境权限与线程权限，允许托管工具走线程规则 |
| 调用上下文注入 | `MCP_TOOL_CODEX_APPS_META_KEY` | 为 Codex Apps 工具追加 connector、UI、审计和调用关联元数据 |
| 可信访问 | `TrustedAccessContext` | 仅适用于本地 stdio 只读工具、空参数、受信任插件，附加 entitlement 上下文 |
| 沙箱策略 | `SandboxState` 与元数据能力键 | 随 `_meta` 下发，驱动下游启动器与安全执行边界 |
| OpenAI 文件访问 | `mcp_openai_file.rs` | 通过文件系统策略与沙箱检测决定是否需要沙箱文件流式读取 |
| 认证失败交互 | `auth_elicitation_completed_result` 与 `build_auth_elicitation_plan` | 只对特定连接器认证失败结果触发交互 |
| 指标与追踪 | `core/mcp_tool_call.rs` 遥测 | 记录调用成败、目标 ID、是否触发服务端用户流程 |

需要避免的错误解读：
- “可信访问等于全局绕过权限” —— 它只是附加审计和最小上下文，并不替代权限检查；
- “任意 MCP 工具都可以上传 OpenAI 文件” —— 只有带 `openai/fileParams` metadata 且满足认证与环境能力的工具才能走该路径；
- “所有认证失败都触发交互式授权” —— 只有连接器认证失败结果才会被识别为认证类交互；
- “Web Search 仍通过 `web_search_provider` 或 `model_search` 路由选择提供方” —— 该实现已被移除，当前行为由调用链和 MCP 工具元数据决定；
- “结构化结构化内容可以隐藏错误” —— `structuredContent` 与 `success` 仍由 `DynamicToolCallResult.success()` 统一解释，错误分支会把 `success` 视为失败。

**章节来源**
- [core/mcp_tool_call.rs:43-60](file://codex-rs/core/src/mcp_tool_call.rs#L43-L60)
- [core/mcp_tool_call.rs:198-205](file://codex-rs/core/src/mcp_tool_call.rs#L198-L205)
- [core/mcp_tool_call.rs:1530-1543](file://codex-rs/core/src/mcp_tool_call.rs#L1530-L1543)
- [core/mcp_tool_call.rs:2188-2196](file://codex-rs/core/src/mcp_tool_call.rs#L2188-L2196)
- [core/mcp_openai_file.rs:112-200](file://codex-rs/core/mcp_openai_file.rs#L112-L200)
- [protocol/dynamic_tools.rs:60-100](file://codex-rs/protocol/src/dynamic_tools.rs#L60-L100)

## 协议实现要点与开发指南
如果你要实现一个 MCP 工具或服务端，建议遵守以下边界和约定：

| 主题 | 建议 |
|---|---|
| 工具元数据 | 如需让 core 层进行 OpenAI 文件上传，声明 `_meta["openai/fileParams"]`；如需要沙箱策略，遵循 `codex/sandbox-state` 相关能力键 |
| 模型可见工具名 | 保持名称稳定，避免运行时频繁重命名；如需展示名，放在元数据或连接层映射中 |
| Codex Apps 工具 | 如属于 `CODEX_APPS_MCP_SERVER_NAME`，确保携带 connector、title、description、UI 等必要附件元数据，以便核心层正确渲染审批 |
| 认证失败 | 若连接器认证缺失，返回能被 `is_connector_auth_failure_from_tool_result` 识别的结果，从而触发统一交互 |
| 错误处理 | 明确区分普通调用失败与认证失败；不要把所有认证失败包装成普通错误而不填充可识别字段 |
| 文件上传 | 如果工具需要读取本地路径并上传到 OpenAI，请配合 `openai/fileParams`，并确保环境变量、认证和目标执行器支持沙箱文件流式读取 |
| 审计 | 不要在未确认受信任上下文的情况下注入 `openai/entitlementContext`；可信访问必须由可信路径授权 |
| 调试 | 利用工具审批模板、调用指标、连接数和启动日志定位问题 |
| 动态工具结果 | 若需要返回结构化 JSON，请使用 `structuredContent` 加上 `success`；显式错误使用 `errorMessage` 与 `success: false`；内容项路径则继续返回 `contentItems` |
| Well-being 评分 | 如需要对某条 prompt 输入进行风险评估，使用 `PromptWellbeingResult`，并为每个输入项填写 `inputItemId`、`scores` 和 `labels` |
| 生成型协议定义 | `DynamicToolCallResult`、`DynamicToolResultFormat` 和 `PromptWellbeingResult` 是由 Rust 注解导出的 TypeScript 产物，不要手工修改 `app-server-protocol/schema/typescript/v2` 下的文件 |

**章节来源**
- [core/mcp_openai_file.rs:1-55](file://codex-rs/core/mcp_openai_file.rs#L1-L55)
- [core/mcp_tool_call.rs:941-1005](file://codex-rs/core/mcp_tool_call.rs#L941-L1005)
- [core/mcp_tool_approval_templates.rs:1-60](file://codex-rs/core/mcp_tool_approval_templates.rs#L1-L60)
- [protocol/dynamic_tools.rs:60-100](file://codex-rs/protocol/src/dynamic_tools.rs#L60-L100)
- [app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts:1-10](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts#L1-L10)
- [app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts:1-8](file://codex-rs/app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts#L1-L8)

## 依赖关系分析
当前 Wiki 引用了一些可能不再存在的文件，例如 `server.rs`、`connection_manager.rs`、`binding.rs`、`tools.rs`、`catalog.rs`、`rmcp_client.rs`、`auth_elicitation.rs`、`sandbox_metadata.rs`、`trusted_access.rs` 以及 `codex-mcp/README.md`、`scripts/mcp_conformance/README.md`。这些文件名或相对路径可能与当前目录组织不一致，因此不再作为权威引用；更可靠的证据来自已分析过的文件和新的协议产物：

- `codex-mcp/src/lib.rs`：公开 API 清单和类型别名；
- `core/src/mcp_tool_call.rs`：工具参数解析、Codex Apps 增强、审批、认证交互、遥测；
- `core/src/mcp_tool_approval_templates.rs`：可审批模板渲染；
- `core/src/mcp_openai_file.rs`：OpenAI 文件参数桥接；
- `protocol/src/dynamic_tools.rs`：动态工具规范、返回结果枚举和命名空间聚合；
- `app-server-protocol/schema/typescript/v2`：由 Rust 生成器的产物，描述 `DynamicToolCallResult`、`DynamicToolResultFormat` 与 `PromptWellbeingResult`。

由于更新原因中标注的删除文件（`codex-rs/codex-mcp/src/model_search.rs`、`codex-rs/core/src/model_search.rs`）不再存在于源目录中，本次更新不会保留任何无法验证的行为，也不会基于已删除的路径绘制新的依赖图。

```mermaid
graph LR
    McpLib["codex-mcp/lib.rs"] --> MCPPublic["公开 API 与类型别名"]
    McpPublic --> CoreCall["core/mcp_tool_call.rs"]
    CoreCall --> Template["core/mcp_tool_approval_templates.rs"]
    CoreCall --> FileBridge["core/mcp_openai_file.rs"]
    CoreCall --> DynamicTools["protocol/dynamic_tools.rs"]
    DynamicTools --> TSv2["typescript v2<br/>DynamicToolCallResult / DynamicToolResultFormat / PromptWellbeingResult"]
```

**图表来源**
- [codex-mcp/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [core/mcp_tool_call.rs:1-60](file://codex-rs/core/src/mcp_tool_call.rs#L1-L60)
- [protocol/dynamic_tools.rs:1-200](file://codex-rs/protocol/src/dynamic_tools.rs#L1-L200)

**章节来源**
- [codex-mcp/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [core/mcp_tool_call.rs:1-60](file://codex-rs/core/src/mcp_tool_call.rs#L1-L60)
- [core/mcp_tool_approval_templates.rs:1-60](file://codex-rs/core/mcp_tool_approval_templates.rs#L1-L60)
- [core/mcp_openai_file.rs:1-20](file://codex-rs/core/mcp_openai_file.rs#L1-L20)
- [protocol/dynamic_tools.rs:1-200](file://codex-rs/protocol/src/dynamic_tools.rs#L1-L200)
- [app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts:1-10](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts#L1-L10)
- [app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts:1-5](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts#L1-L5)
- [app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts:1-8](file://codex-rs/app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts#L1-L8)

## 性能与可扩展性
已验证的优化点和扩展点：
- **参数改写延迟**：OpenAI 文件参数在准备阶段解析和转换，仅在字段变化时返回新对象，避免不必要的克隆。
- **条件性增强**：Codex Apps 工具的条件分支仅在目标服务器为该特殊名称时生效，减少普通 MCP 工具的判断开销。
- **认证交互筛选**：只有连接器认证失败才会触发交互式授权，不会对所有错误都做用户交互。
- **模板降级**：模板 schema 不匹配时记录警告并返回 `None`，不会阻止整个工具调用。
- **动态结果分类**：`DynamicToolCallResult` 把内容项、结构化内容和错误三者区分开，`success()` 能统一计算是否成功，从而避免上层重复判断。
- **扩展方式**：
  - 添加新模板：扩展 `consequential_tool_message_templates.json` 并维护 schema version；
  - 新增文件参数字段：在 `openai/fileParams` 中声明字段，并由核心层自动迭代处理；
  - 新增调用元数据：使用安全的 key（如 `MCP_TOOL_CODEX_APPS_META_KEY`）写入，由核心层显式解析；
  - 新增连接器交互：遵循现有认证失败结果和 elicitation plan 模式；
  - 新增结构化输出：通过在 Rust 枚举中添加字段来扩展 `DynamicToolCallResult`，然后由 ts-rs 重新生成 TypeScript 产物；
  - 新增评分维度：为 `PromptWellbeingResult.scores` 增加新键，并通过 `labels` 保持一致的人类可读名称。

**章节来源**
- [core/mcp_openai_file.rs:57-110](file://codex-rs/core/mcp_openai_file.rs#L57-L110)
- [core/mcp_tool_approval_templates.rs:30-55](file://codex-rs/core/mcp_tool_approval_templates.rs#L30-L55)
- [core/mcp_tool_call.rs:941-1005](file://codex-rs/core/mcp_tool_call.rs#L941-L1005)
- [protocol/dynamic_tools.rs:60-100](file://codex-rs/protocol/src/dynamic_tools.rs#L60-L100)

## 故障排查指南
| 现象 | 已验证可能原因 | 排查建议 |
|---|---|---|
| MCP 工具参数解析失败 | 顶层调用传入的不是合法 JSON 字符串 | 检查 `parse_mcp_tool_arguments` 分支和日志中的解析错误 |
| Codex Apps 工具认证交互未触发 | 工具结果不被识别为连接器认证失败 | 确认结果是否命中 `is_connector_auth_failure_from_tool_result`，并检查 connector 标识 |
| OpenAI 文件上传失败 | 缺少 ChatGPT 认证、非后端认证、执行器不支持沙箱文件流、路径不是文件或路径不可读 | 检查认证状态、目标 executor capability、路径和沙箱策略 |
| 可审批模板未显示自定义问题 | 模板 schema version 不匹配，或缺少 server/connector/tool 精确匹配 | 检查模板 schema version、server_name、connector_id、tool_title |
| 工具元数据丢失 | 调用跨连接后目录刷新，上下文不再有效 | 检查 `uses_connection_from` 和上下文失效分支 |
| 搜索结果不符合预期 | 不应假设仍有 `web_search_provider` 或 `model_search` 路由 | 检查是否为 MCP 工具，还是普通 connector 调用路径 |
| 动态工具结构化内容丢失 | 返回值只提供了内容项，没有设置 `structuredContent` | 确认动态工具返回的是 `StructuredContent` 变体，并且 `success` 与结构化数据已填写 |
| 动态工具错误仍被视为成功 | 使用了 `structuredContent` 但把 `success` 写为 `true`，或未使用 `errorMessage` | 对照 `DynamicToolCallResult` 的三个联合分支，确保 `Error` 分支使用 `errorMessage` 和 `success: false` |
| Well-being 评分未在历史中呈现 | `promptWellbeingResults` 为空或未设置 `inputItemId` | 检查 `PromptWellbeingResult.inputItemId`、`scores` 与 `labels` 是否齐全 |

**章节来源**
- [core/mcp_tool_call.rs:130-160](file://codex-rs/core/src/mcp_tool_call.rs#L130-L160)
- [core/mcp_tool_call.rs:971-1005](file://codex-rs/core/src/mcp_tool_call.rs#L971-L1005)
- [core/mcp_openai_file.rs:112-200](file://codex-rs/core/mcp_openai_file.rs#L112-L200)
- [core/mcp_tool_approval_templates.rs:30-55](file://codex-rs/core/mcp_tool_approval_templates.rs#L30-L55)
- [protocol/dynamic_tools.rs:60-100](file://codex-rs/protocol/src/dynamic_tools.rs#L60-L100)
- [app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts:1-8](file://codex-rs/app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts#L1-L8)

## 结论
Codex 的 MCP 工具栈在当前仓库中以两个清晰层运行：
- `codex-mcp` 公开连接、工具、沙箱、认证交互、事件和运行时的稳定接口；
- `core` 的 `mcp_tool_call.rs` 负责会话层集成，包括参数解析、OpenAI 文件上传桥接、Codex Apps 增强、可审批模板、认证交互和结果后处理。

更重要的是，历史文档中可能出现的“模型级 Search MCP 路由”“`web_search_provider`”“`connector_openai_search_service.web_run`”等路径已经不存在于当前源码中。当前对工具的执行仍然遵循 MCP 调用模型；如果工具不是 MCP，则应查看 `connectors` 中的连接器运行时，而不继续在本文中添加不存在的路由描述。对外呈现时应明确：模型侧看到的 App 工具集合背后是 MCP 协议、连接器运行时与核心层集成的组合，而不是单一“Search MCP 服务”。

本次更新进一步明确了动态工具的返回值结构：`DynamicToolCallResult` 不再是仅有内容项的简单回复，而是内容项、结构化内容和错误三种形式组成的联合类型；`DynamicToolResultFormat` 提供了 `"structuredContent"` 枚举值；`PromptWellbeingResult` 则为 prompt 输入项的评分结果提供 `inputItemId`、`scores` 和 `labels`。这三个 TypeScript 文件都是生成产物，其权威语义仍应回溯到 `protocol/src/dynamic_tools.rs` 中的 Rust 定义。