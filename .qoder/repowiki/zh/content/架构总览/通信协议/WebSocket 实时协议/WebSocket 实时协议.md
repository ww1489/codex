# WebSocket 实时协议

<cite>
**本文引用的文件**   
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs)
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs)
- [codex-rs/websocket-client/src/lib.rs](file://codex-rs/websocket-client/src/lib.rs)
- [codex-rs/otel-trace-websocket/src/lib.rs](file://codex-rs/otel-trace-websocket/src/lib.rs)
- [codex-rs/exec-server-protocol/src/capabilities.rs](file://codex-rs/exec-server-protocol/src/capabilities.rs)
- [codex-rs/exec-server/src/client_refresh.rs](file://codex-rs/exec-server/src/client_refresh.rs)
- [codex-rs/exec-server/src/discoverV2/capability_manager.rs](file://codex-rs/exec-server/src/discoverV2/capability_manager.rs)
- [codex-rs/exec-server/src/discoverV2/tests/capability_watchers_tests.rs](file://codex-rs/exec-server/src/discoverV2/tests/capability_watchers_tests.rs)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [线程会话搜索后端实验字段](#线程会话搜索后端实验字段)
7. [能力发现与执行器刷新](#能力发现与执行器刷新)
8. [依赖关系分析](#依赖关系分析)
9. [性能与连接保活](#性能与连接保活)
10. [故障排查指南](#故障排查指南)
11. [结论](#结论)
12. [附录：消息类型与连接示例](#附录消息类型与连接示例)

## 引言

本文面向 Codex CLI 的 WebSocket 实时通信协议，聚焦以下目标：

- 说明客户端如何建立 WebSocket 连接、完成握手和认证。
- 解释实时事件订阅与发布模式，包括事件类型、消息格式和数据流控制。
- 描述心跳机制、连接保活以及断线重连策略。
- 说明会话状态更新、工具执行进度和模型响应流式传输等实时数据推送实现。
- 给出客户端连接管理最佳实践、错误处理和异常恢复建议。
- 提供具体连接流程和消息处理路径，便于在应用层实现对接。
- 补充线程会话参数中用于显式选择 MCP 搜索后端的实验性 `useSearchMcp` 字段语义。
- 补充 exec-server 能力发现 `capabilities/discoverV2`、`DiscoverV2CapabilitiesRequest` / `ExecutorCapabilityDiscoveryV2Snapshot` 以及相关缓存失效与刷新通道。

Codex 的实时 WebSocket 能力集中在 `codex-api` 模块中，通过多种协议版本（V1、无帧双向 Frameless Bidi、Realtime V2）统一封装为内部事件；底层连接由 `websocket-client` 提供代理、TLS 和策略感知能力；服务端升级前的鉴权则由 `websocket-auth` 提供可配置策略。

此外，exec-server 侧提供了独立于实时会话流的能力发现通道：调用方使用 `capabilities/discoverV2` 请求执行器的插件、技能、MCP 配置和能力清单，并支持按工作目录和工作沙箱区分结果，同时受文件系统 watcher 变更驱动或显式 `force_reload` 刷新。

## 项目结构

与 WebSocket 实时协议直接相关的代码分布在三个主要位置：

| 模块 | 职责 | 关键文件 |
|---|---|---|
| `codex-api/realtime_websocket` | 实时会话 API、协议解析、出站消息构造、事件轮询、音频帧发送、重连逻辑 | `mod.rs`、`protocol.rs`、`protocol_v1.rs`、`protocol_frameless_bidi.rs`、`methods.rs`、`methods_v1.rs`、`methods_v2.rs`、`methods_frameless_bidi.rs` |
| `websocket-client` | 基于代理策略、Cookie 和 TLS 的 WebSocket 连接抽象 | `lib.rs` |
| `websocket-auth` | WebSocket 升级前鉴权策略、能力令牌与签名 Bearer Token 校验 | `lib.rs` |
| `app-server-protocol/v2/thread.rs` | `thread/start`、`thread/resume`、`thread/fork` 等线程协议的参数结构体及实验性字段 | `thread.rs` |
| `app-server-protocol/v2/realtime.rs` | 线程作用域实时项、转录角色、会话结果和帧通道定义 | `realtime.rs` |
| `exec-server` / `exec-server-protocol` | 能力发现方法、执行器能力快照、仓库定位缓存与 watcher 失效 | `client_refresh.rs`、`discoverV2/capability_manager.rs`、`src/capabilities.rs` |

```mermaid
graph TB
    Client["Codex 调用方<br/>或 TUI 应用"] --> RealtimeClient["RealtimeWebsocketClient<br/>实时会话客户端"]
    Client --> ExecRefresh["ExecServer 连接刷新<br/>client_refresh.rs"]
    ThreadParams["thread/start resume fork<br/>ThreadStartParams 等"] --> Methods["Methods 层<br/>消息编码与事件消费"]
    RealtimeClient --> Methods
    Methods --> Protocol["协议解析器<br/>V1 / Frameless Bidi / V2"]
    Methods --> WsStream["WsStream<br/>WebSocket 读写通道"]
    WsStream --> WsConn["WebSocketConnection<br/>网络策略包装"]
    WsConn --> Connector["WebSocketConnector<br/>代理/TLS/策略"]
    Server["后端实时 WebSocket 服务"] --- WsConn
    Auth["WebSocket 鉴权策略"] --- Server
    Refresh["connection refresh 通道"] --> ExecRefresh
    ExecRefresh --> Discovery["capabilities/discoverV2"]
    Discovery --> CapManager["CapabilityManager<br/>能力库存与 watcher 失效"]
    RealtimeItems["ThreadRealtimeItem<br/>实时事件持久化形状"] --> Protocol
```

**图表来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:60-190](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L60-L190)
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:20-120](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L20-L120)
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)
- [codex-rs/exec-server/client_refresh.rs:120-320](file://codex-rs/exec-server/src/client_refresh.rs#L120-L320)
- [codex-rs/exec-server/discoverV2/capability_manager.rs:60-184](file://codex-rs/exec-server/src/discoverV2/capability_manager.rs#L60-L184)

**章节来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:60-240](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L60-L240)
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:20-220](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L20-L220)
- [codex-rs/websocket-client/src/lib.rs:1-200](file://codex-rs/websocket-client/src/lib.rs#L1-L200)

## 核心组件

### 线程启动与恢复参数

`ThreadStartParams` 是线程会话创建的主要输入结构。除常用模型、提供商、会话模式和权限设置之外，它现在还包含一个用于选择搜索后端的实验性布尔字段：

| 字段 | 类型 | 含义 |
|---|---|---|
| `use_search_mcp` | `Option<bool>` | 为 `true` 时选择 Search MCP；为 `false` 时选择原生 web 搜索；省略时使用既有路由逻辑。 |
| `model` | `Option<String>` | 可选模型名。 |
| `model_provider` | `Option<String>` | 可选模型提供商。 |
| `allow_provider_model_fallback` | `bool` | 允许拥有权威静态模型目录的提供商以默认模型替换不可用模型。 |
| `service_tier` | `Option<Option<String>>` | 双层可选的服务等级，保留空值以表达“未显式设置”。 |
| `cwd` | `Option<String>` | 工作目录。 |
| `runtime_workspace_roots` | `Option<Vec<LegacyAppPathString>>` | 运行时工作区根路径。 |
| `approval_policy` | `Option<AskForApproval>` | 审批策略。 |
| `approvals_reviewer` | `Option<ApprovalsReviewer>` | 审批请求的处理者。 |
| `sandbox` | `Option<SandboxMode>` | 沙箱模式。 |
| `permissions` | `Option<String>` | 命名权限档案 ID。 |
| `config` | `Option<HashMap<String, JsonValue>>` | 自定义配置。 |
| `service_name` | `Option<String>` | 服务名称。 |
| `base_instructions` | `Option<String>` | 基础指令。 |
| `developer_instructions` | `Option<String>` | 开发者指令。 |
| `personality` | `Option<Personality>` | 已弃用风格字段。 |
| `multi_agent_mode` | `Option<MultiAgentMode>` | 实验性多智能体模式。 |
| `ephemeral` | `Option<bool>` | 临时线程标志。 |
| `history_mode` | `Option<ThreadHistoryMode>` | 历史持久化契约。 |
| `session_start_source` | `Option<ThreadStartSource>` | 会话启动来源。 |
| `thread_source` | `Option<ThreadSource>` | 分析源分类。 |
| `project_id` | `Option<String>` | 实验性项目标识。 |
| `daybreak_enabled` | `Option<bool>` | 初始 Daybreak 选择。 |
| `daybreak_program_propagation_enrolled` | `Option<bool>` | Daybreak 传播注册标志。 |
| `environments` | `Option<Vec<TurnEnvironmentParams>>` | 线程粘性环境。 |
| `dynamic_tools` | `Option<Vec<DynamicToolSpec>>` | 动态工具规范。 |
| `selected_capability_roots` | `Option<Vec<SelectedCapabilityRoot>>` | 平台选定的能力根。 |
| `mock_experimental_field` | `Option<String>` | 测试专用实验字段。 |
| `experimental_raw_events` | `bool` | 是否输出原始 Responses API 事件。 |

该字段被标注为 `#[experimental("thread/start.useSearchMcp")]`，并通过 TypeScript schema 导出为 `optional = nullable`，即客户端可以显式传入 `null` 或跳过字段以触发默认路由行为。

`ThreadResumeParams` 和 `ThreadForkParams` 也各自持有一个同名的 `use_search_mcp: Option<bool>` 字段，并在相应位置标注 `thread/resume.useSearchMcp` 与 `thread/fork.useSearchMcp`。这三个结构体的共同点是：

1. 字段类型为 `Option<bool>`，不强制请求方必须指定。
2. 字段注释说明 `true` 选择 Search MCP，`false` 选择原生 web 搜索，省略沿用既有路由。
3. 字段被声明为实验性接口。
4. 它们都参与同一个主题域的搜索结果选择流程，但当前协议快照中的公开定义只保留字段声明和实验性注解。

因此，在文档层面应当把 `use_search_mcp` 描述为“请求级别的搜索后端显式选择开关”，而不是“对后续所有 turn 永久关闭 web 搜索的长期策略开关”。如果上层需要在某次模型调用级别携带 effective 搜索模式、域名限制与会话持久化策略，应明确这些属于协议后续扩展范围或执行阶段上下文；当前可见协议形态仅体现请求级布尔字段。

**章节来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:60-190](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L60-L190)
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:380-395](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L380-L395)
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:580-595](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L580-L595)

### 线程实时项形状

`ThreadRealtimeItem` 表示线程作用域内具有唯一会话标识的实时项，适合保存语音通话、转录片段、工作推进或会话生命周期事件。其内容体使用标签枚举区分会话开始、帧载荷、转录段、BEM 项推广、会话关闭和输入保存等场景。

| 内容变体 | 用途 |
|---|---|
| `RealtimeSessionStarted` | 记录实时会话开始。 |
| `Frame { channels }` | 携带语音转录等帧载荷。 |
| `TranscriptSegment` | 用户或助手转录文本段。 |
| `BemItemPromoted` | 把某个已有 agent 项提升到实时对话时间轴。 |
| `RealtimeSessionClosed { outcome }` | 记录会话结束原因。 |
| `TurnInputAccepted` | 记录交接模式下接受的输入。 |
| `SessionInputSaved` | 记录会话输入保存原因及关联事件 ID。 |

帧通道目前要求存在 `voice_transcript`，其中包含转录角色和纯文本内容。这保证实时读取端能够稳定取出语音转文字增量，而不需要针对 `Frame` 变体做特殊空分支处理。

`From<CoreRealtimeItem>` 的实现会把现有 live timeline 的 `Frame` 转换回 `TranscriptSegment`，这样旧格式仍可被 `ThreadRealtimeItem` 消费。不过这个转换会丢弃通道结构，仅保留转录文本和角色，因此不能用于完整帧元数据重建。

**章节来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:20-160](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L20-L160)
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:240-330](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L240-L330)

### 实时会话客户端

`RealtimeWebsocketClient` 是外部应用发起实时会话的主要入口。它负责：

- 根据 Provider、模型、会话模式和事件解析器构建 WebSocket URL。
- 合并请求头、注入会话标识、附加身份认证头。
- 选择普通实时 WebSocket 或 WebRTC 旁路侧信道连接。
- 对侧信道连接失败进行退避重试。
- 返回统一的 `RealtimeWebsocketConnection`，向上暴露发送音频、关闭连接和读取事件的能力。

该客户端支持三种初始化方式：

| 初始化方式 | 用途 | 行为 |
|---|---|---|
| `connect` | 新建实时会话 | 根据当前 Provider 地址和模型生成实时 WebSocket URL |
| `connect_webrtc_sideband` | 加入已存在的 WebRTC 通话 | 使用 `call_id` 加入已有通话的侧信道控制通道 |
| `connect_existing_call_sideband` | 附加到尚未完全激活的通话 | 遇到 404 时按固定延迟重试，直到非 404 或非策略拒绝 |

**章节来源**   
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

### 协议解析器

协议层定义三种事件解析器：

| 解析器 | 对应协议 | 典型事件特征 |
|---|---|---|
| `V1` | 早期实时协议 | `session.updated`、`conversation.output_audio.delta`、`response.output_text.delta`、`error` |
| `FramelessBidi` | 无帧双向协议 | `session.started`、`output_audio.delta`、`input_transcript.added`、`turn.done`、`delegation.created` |
| `RealtimeV2` | 新版实时协议 | 由 `protocol_v2.rs` 解析 |

所有文本消息都会先被解析为 JSON，再根据 `type` 字段路由到具体解析函数；未知事件会被记录日志并忽略。

**章节来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:20-220](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L20-L220)

### WebSocket 连接抽象

`WebSocketConnector` 负责：

- 从 HTTP 客户端工厂解析出站代理路由。
- 复用 ChatGPT Cookie 存储，在 WebSocket 握手失败时仍可能刷新基础设施 Cookie。
- 支持显式 TLS、继承 Rustls 配置或使用默认 TLS。
- 区分普通连接和仅允许回环地址的直接连接。
- 将结果包装为 `WebSocketConnection`，并携带路由亲和信息。

`WebSocketConnection` 实现异步流和写入接口，同时受网络许可策略约束：如果策略被撤销，读或写会立即转为权限拒绝错误。

**章节来源**   
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

### WebSocket 鉴权策略

`websocket-auth` 提供 WebSocket 升级前的鉴权策略，默认允许未认证连接；当启用鉴权后，服务器端会在升级前检查 `Authorization: Bearer <token>` 头。

支持的鉴权模式：

| 模式 | 输入形式 | 校验逻辑 |
|---|---|---|
| 能力令牌 | 文件或 SHA-256 摘要 | 比较传入 token 的 SHA-256 摘要 |
| 签名 Bearer Token | 共享密钥文件、可选签发者、受众、时钟偏差 | 使用 HS256 解码 JWT，校验过期时间、生效时间和受众 |

注意：该鉴权发生在 WebSocket 升级阶段，不负责对已建立连接做后续吊销检查。

**章节来源**   
- [codex-rs/websocket-auth/lib.rs:300-420](file://codex-rs/websocket-auth/src/lib.rs#L300-L420)

## 架构总览

Codex 的实时通信流程可以概括为：应用调用 `RealtimeWebsocketClient` → 构建请求和头部 → 通过 `WebSocketConnector` 建立 WebSocket → 通过 `WsStream` 转发文本和二进制帧 → 通过协议解析器转换为 `RealtimeEvent` → 应用层消费事件。

`thread/start`、`thread/resume` 和 `thread/fork` 的搜索后端选择是一个位于线程协议层的请求级选项。它不修改 WebSocket 本身的数据传输格式，但会影响后端如何准备搜索工具、模型推理工具链和对应的 Search MCP 集成。随后到达应用端的实时事件仍然遵循既有的 V1、Frameless Bidi 或 V2 事件通道；若事件中出现线程实时代码页，可以使用 `ThreadRealtimeItem` 的标准化结构持久化。

exec-server 能力发现则是一个独立请求通道：上层通过 `client_refresh.rs` 暴露的 capabilities 查询预取能力，exec-server 侧使用 `discoverV2/capability_manager.rs` 维护全局仓库位置和每个沙箱上下文的发现快照，并由文件 watcher 标记脏位后刷新。

```mermaid
sequenceDiagram
    participant App as "应用"
    participant ThreadApi as "thread/start or thread/resume"
    participant Session as "实时会话客户端"
    participant WsStream as "WsStream"
    participant Conn as "WebSocketConnection"
    participant Net as "WebSocketConnector"
    participant Server as "后端实时服务"

    App->>ThreadApi: "提交 include use_search_mcp 的线程参数"
    ThreadApi-->>App: "返回 thread/start response"
    App->>Session: "创建会话配置并调用 connect"
    Session->>Session: "构建 WebSocket URL 和请求头"
    Session->>Net: "建立 WebSocket 连接"
    Net-->>Server: "HTTP 升级请求"
    Server-->>Net: "升级成功或鉴权失败"
    Net-->>Session: "返回连接对象"
    Session->>Conn: "封装为 WebSocketConnection"
    Session->>WsStream: "启动事件循环"
    Server-->>WsStream: "事件帧"
    WsStream-->>Session: "Text / Binary / Ping / Pong / Close"
    Session->>App: "next_event() 返回 RealtimeEvent"
```

**图表来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:60-190](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L60-L190)
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

## 详细组件分析

### 连接建立与握手流程

#### 1. 会话配置

`RealtimeSessionConfig` 包含会话指令、初始对话项、模型、会话 ID、事件解析器、会话模式和输出模态。它是连接起点，决定最终 WebSocket URL 和协议行为。

| 字段 | 作用 |
|---|---|
| `instructions` | 会话指令 |
| `initial_items` | 初始对话项 |
| `model` | 可选模型名 |
| `session_id` | 可选会话标识 |
| `event_parser` | 选择 V1、Frameless Bidi 或 V2 解析器 |
| `session_mode` | 会话模式，如对话或转录 |
| `output_modality` | 输出模态，如文本或音频 |
| `voice` | 语音设置 |

#### 2. URL 构建与请求头

客户端根据 Provider 基础地址、查询参数、模型、事件解析器和会话模式生成 WebSocket URL。请求头会合并 Provider 头、会话 ID 头、默认头和可选的身份认证头。

#### 3. TLS 与代理

连接使用应用级 TLS 配置，支持自定义 CA。代理路由由 HTTP 客户端工厂解析；对于回环直连，还会额外校验目标是否为本地回环地址。

#### 4. 认证

如果启用了身份提供者，每次握手都会重新获取认证头。服务端侧的 WebSocket 升级前鉴权由 `websocket-auth` 提供，可选择能力令牌或签名 Bearer Token。

```mermaid
flowchart TD
    Start["开始连接"] --> BuildUrl["根据会话配置构建 WebSocket URL"]
    BuildUrl --> MergeHeaders["合并 Provider 头、会话头、默认头和认证头"]
    MergeHeaders --> ResolveRoute["解析出站代理路由"]
    ResolveRoute --> PolicyCheck{"网络策略是否允许"}
    PolicyCheck -->|否| Deny["返回策略拒绝错误"]
    PolicyCheck -->|是| Dial["建立 TCP/代理/TLS 连接"]
    Dial --> Upgrade["HTTP 升级为 WebSocket"]
    Upgrade --> AuthCheck{"是否启用 WebSocket 鉴权"}
    AuthCheck -->|需要| VerifyToken["校验 Bearer Token"]
    AuthCheck -->|不需要| Connected["连接成功"]
    VerifyToken -->|通过| Connected
    VerifyToken -->|失败| Unauthorized["返回未授权错误"]
```

**图表来源**   
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

**章节来源**   
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

### 消息订阅与发布模式

#### 事件消费

`RealtimeWebsocketEvents::next_event` 是应用消费实时事件的主入口。它会：

- 从缓冲队列取出已缓存事件。
- 阻塞等待底层消息。
- 将文本消息交给协议解析器。
- 维护活跃转录状态。
- 处理关闭帧、二进制帧、Ping/Pong 和未知帧。

```mermaid
flowchart TD
    Read["next_event 读取"] --> HasPending{"是否有待处理事件"}
    HasPending -->|有| ReturnPending["返回缓存事件"]
    HasPending -->|无| Receive["接收底层消息"]
    Receive --> Close{"是否为 Close 帧"}
    Close -->|是| HandleClose["根据关闭码判断正常结束或异常关闭"]
    Close -->|否| Type{"消息类型"}
    Type -->|Text| Parse["按事件解析器解析 JSON"]
    Type -->|Binary| Error["返回二进制事件错误"]
    Type -->|Ping| Ignore["忽略 Ping"]
    Type -->|Pong| Ignore
    Type -->|Frame| Ignore
    Parse --> UpdateTranscript["更新活跃转录状态"]
    UpdateTranscript --> Emit["返回 RealtimeEvent"]
```

**图表来源**   
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

#### 出站消息

客户端向服务端发送的消息主要是 JSON 文本帧，包括：

| 消息类别 | 用途 |
|---|---|
| `session.update` | 更新会话配置、音频输入输出、工具、语音等 |
| `response.create` | 触发一次响应创建 |
| `session.close` | 关闭会话 |
| `conversation.item.create` | 创建对话项 |
| `conversation.handoff.append` | 追加交接输出 |
| `input_audio_buffer.append` / `input_audio.append` | 上传音频帧 |
| `session.context.append` / `delegation.context.append` | Frameless Bidi 上下文追加 |

不同协议版本会使用不同的出站消息构造方法：

| 协议 | 构造文件 |
|---|---|
| V1 | `methods_v1.rs` |
| V2 | `methods_v2.rs` |
| Frameless Bidi | `methods_frameless_bidi.rs` |

**章节来源**   
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

### 心跳机制与连接保活

WebSocket 底层协议本身支持 Ping/Pong。Codex 的 `WsStream` 实现了自动 Pong 回复：

- 收到 Ping 时发送对应的 Pong。
- 收到 Pong 时忽略。
- 如果发送 Pong 失败，会将可能的策略拒绝错误上报到终端错误通道。

因此，心跳保活主要由 WebSocket 层和底层网络栈负责；Codex 没有在应用层额外实现定时心跳。

**章节来源**   
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

### 断线重连策略

重连逻辑主要体现在两个层面：

1. **侧信道连接重试**  
   `connect_sideband` 会对 WebRTC 旁路侧信道的连接失败进行退避重试，指数退避时间由 Provider 的 `retry.base_delay` 控制，最大尝试次数由 `retry.max_attempts` 控制。

2. **连接生命周期内的错误处理**  
   - 读取失败时标记连接已关闭并返回错误。
   - 关闭帧根据事件解析器决定是正常结束还是异常关闭。
   - 策略拒绝错误会被保留为明确的网络策略拒绝。

对于普通实时 WebSocket，代码中未实现通用“自动无限重连”；更常见的使用方式是上层在检测到连接结束后，依据业务语义决定是否重新调用 `connect`。

```mermaid
flowchart TD
    Connect["发起连接"] --> Result{"连接结果"}
    Result -->|成功| Use["返回连接对象"]
    Result -->|失败| IsRetryable{"是否可重试"}
    IsRetryable -->|是| Backoff["指数退避等待"]
    Backoff --> Retry["再次连接"]
    Retry --> Result
    IsRetryable -->|否| Fail["返回错误或终止重试"]
```

**图表来源**   
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

**章节来源**   
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

### 实时数据推送

#### 会话状态更新

会话状态主要通过 `session.updated` 或 Frameless Bidi 的 `session.started` / `session.updated` 事件通知。解析器会提取会话 ID 和指令，并映射为 `RealtimeEvent::SessionUpdated`。

#### 工具执行进度

工具执行进度通过对话项相关事件表达，例如：

- `conversation.item.added`
- `conversation.item.done`
- V2 中的函数调用输出消息 `conversation_function_call_output_message`

这些事件会让应用层知道某个工具调用是否已创建、是否已完成，以及是否需要把工具输出回填到会话中。

#### 模型响应流式传输

模型响应以流式事件形式到达：

| 数据类型 | V1 事件 | Frameless Bidi 事件 |
|---|---|---|
| 输出音频 | `conversation.output_audio.delta` | `output_audio.delta` |
| 用户输入转录增量 | `conversation.input_transcript.delta` | `input_transcript.added` |
| 助手输出转录增量 | `conversation.output_transcript.delta` | `output_transcript.added` |
| 转录完成 | `conversation.input_transcript.turn_marked` 等 | `turn.done` |
| 会话交接请求 | `conversation.handoff.requested` | `delegation.created` |

#### 活跃转录状态

`RealtimeWebsocketEvents` 会维护一个活跃转录状态，用于拼接用户和助手的转录片段，并在会话交接时保存完整上下文。这有助于历史回放、调试和诊断 ZIP 保存。

#### 线程实时项持久化

当实时事件进入线程时间轴时，`ThreadRealtimeItem` 提供稳定的持久化形状。它把实时会话 ID、观测时间戳和内容主体组合为一个带 ID 的记录。旧版 `CoreRealtimeItem` 到 `ThreadRealtimeItem` 的转换会把 `Frame` 归一化为 `TranscriptSegment`，从而让下游读取 API 得到更易用的转录段视图。

需要注意，这种转换不会复制频道映射、密封信息或其他未来可能加入的通道字段；调用方如果需要完整帧结构，应选择原始实时接口而不是这条简化转换路径。

**章节来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:20-220](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L20-L220)

### 客户端连接管理最佳实践

| 场景 | 建议 |
|---|---|
| 首次连接 | 使用 `RealtimeWebsocketClient::connect`，传入完整的 `RealtimeSessionConfig`。 |
| 加入现有通话 | 使用 `connect_webrtc_sideband` 或 `connect_existing_call_sideband`，后者适合处理短暂 404。 |
| 多模型或多会话 | 每个独立会话使用独立的连接；避免复用已经关闭的连接。 |
| 音频输入 | 使用 `send_audio_frame` 发送结构化音频帧；确保采样率、声道数和数据格式与会话配置一致。 |
| 连接断开 | 根据 `next_event` 返回值判断正常结束还是异常错误；对可恢复错误进行有限次重试。 |
| 网络策略变更 | 注意 `WebSocketConnection` 在策略撤销后会返回权限拒绝错误；应停止使用该连接并重建。 |
| 代理环境 | 不要绕过 `WebSocketConnector`；让代理策略决定出站路由。 |
| TLS 证书 | 使用应用内建的 TLS 配置；避免自行替换根证书链导致证书验证不一致。 |
| 日志与诊断 | 关注实时 wire 日志目标和错误事件，便于定位协议不匹配或消息格式问题。 |
| 搜索后端选择 | 若客户端希望明确选择 Search MCP 或原生 web 搜索，应在 `thread/start`、`thread/resume` 或 `thread/fork` 中传入 `useSearchMcp`。 |
| 线程实时项 | 持久化语音或会话相关条目时使用 `ThreadRealtimeItem`，而非直接序列化工具内部的中间实时事件结构。 |

**章节来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:60-190](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L60-L190)
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:20-220](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L20-L220)
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

## 线程会话搜索后端实验字段

本节专门说明 `thread/start`、`thread/resume` 和 `thread/fork` 协议参数中的 `useSearchMcp` 字段。该字段处于实验性接口范围内，不应被视为稳定合约的最终形态；上游可以通过调整 `ExperimentalApi` 注解或序列化行为演进其语义。

### 字段位置与类型

| 方法 | 参数结构 | 字段名 | 类型 | 实验性键 |
|---|---|---|---|---|
| `thread/start` | `ThreadStartParams` | `use_search_mcp` | `Option<bool>` | `thread/start.useSearchMcp` |
| `thread/resume` | `ThreadResumeParams` | `use_search_mcp` | `Option<bool>` | `thread/resume.useSearchMcp` |
| `thread/fork` | `ThreadForkParams` | `use_search_mcp` | `Option<bool>` | `thread/fork.useSearchMcp`

TypeScript Schema 把字段导出为可空的可选字段，意味着：

- 客户端省略该字段时，字段不参与序列化。
- 客户端传入 `null` 时，等同于显式告知后端“不覆盖默认搜索路由”。
- 客户端传入 `true` 或 `false` 时，表示显式选择 Search MCP 或原生 web 搜索。

### 取值与路由语义

| 取值 | 期望行为 | 适用场景 |
|---|---|---|
| `true` | 选择 Search MCP 作为搜索结果来源。 | 上层托管 Search MCP 服务器，并且要求结果经过 MCP 权限控制或跨进程资源边界。 |
| `false` | 选择原生 web 搜索。 | 希望走既有内置搜索实现，而不调用 Search MCP。 |
| `null` 或省略 | 沿用既定路由逻辑。 | 客户端不希望影响服务端默认搜索决策。 |

由于字段位于线程级参数结构中，它的典型意图是“在此线程建立、恢复或分叉的上下文中影响搜索结果选择”。但当前协议快照中的可见声明并未定义它与后续单次 turn 的 effective 搜索模式、域名限制或会话持久化策略之间的映射关系。因此：

- 不能仅凭该字段证明一次特定模型步骤已被授予域名访问权限。
- 不能仅凭该字段证明搜索结果已跨重新连接或线程恢复持久化。
- 若上层还需要 effective 搜索模式、域名限制或会话持久化策略，必须在服务端或后续协议扩展中把这些字段显式建模为请求级参数或上下文对象。

### 请求级别 vs 会话级别的影响

当前实现证据只显示字段存在于三个线程参数结构中，而没有展示它们如何把布尔值转换成执行期的有效搜索模式对象。因此在描述其行为时应保持保守：

1. `use_search_mcp` 是一个请求级开关。
2. 它会影响本次线程启动、恢复或分叉的搜索后端选择。
3. 其后继 turn 是否继承该选择，取决于服务端是否把该选择保存到线程状态或 Turn 上下文。
4. `effective search mode`、`domain restrictions` 和 `session persistence strategy` 应视为服务端执行的搜索上下文属性，不是本协议快照中已定义的线程参数字段。

### 客户端实现建议

| 场景 | 建议 |
|---|---|
| 不确定服务端是否支持 Search MCP | 省略 `useSearchMcp`，使路由保持不变。 |
| 平台明确要求显式选择 Search MCP | 显式传入 `true`；同时记录本次请求的 thread id 以便排查。 |
| 平台要求禁用 Search MCP | 显式传入 `false`。 |
| 上游还控制 effective 搜索模式 | 不要把 `useSearchMcp` 当作 effective 搜索模式的完整载体；如需传递更多搜索上下文，应在协议扩展后新增字段。 |
| 需要追踪搜索结果来源 | 同时记录线程参数、选择的模型、提供商以及后续事件中实际使用的搜索工具标识。 |
| 需要处理向后兼容 | 对旧客户端省略字段的情况接受默认路由；对新客户端区分 `true` 与 `false`，但不要把它与“永久禁用 web 搜索”混为一谈。 |

```mermaid
flowchart TD
    Call["thread/start / resume / fork"] --> HasField{"是否传入 useSearchMcp"}
    HasField -->|省略| Default["沿用既有搜索路由"]
    HasField -->|true| Mcp["选择 Search MCP"]
    HasField -->|false| Native["选择原生 web 搜索"]
    Mcp --> Validate["服务端校验线程参数与当前权限"]
    Native --> Validate
    Default --> Validate
    Validate --> Effective["生成 effective search 上下文"]
    Effective --> Tools["准备搜索工具或 MCP 调用"]
    Tools --> Stream["进入模型推理与实时事件流"]
```

**图表来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:60-190](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L60-L190)
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:380-395](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L380-L395)
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:580-595](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L580-L595)

**章节来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:60-190](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L60-L190)
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:380-395](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L380-L395)
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:580-595](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L580-L595)

## 能力发现与执行器刷新

`WebSocket 实时协议` 不仅负责实时事件通道，还与 exec-server 能力发现能力紧密协作。exec-server 提供 `capabilities/discoverV2` 能力发现方法，并通过 `client_refresh.rs` 暴露能力刷新通道；核心层可在连接或运行期预取执行器能力，使提示词、插件选择和工具列表能够基于实际可用的 executor 插件、技能和 MCP 配置动态构造。

### 能力发现请求与响应

exec-server 协议中定义了稳定的方法名、请求体、响应体和进程内共享快照：

| 符号 | 角色 | 行为 |
|---|---|---|
| `CAPABILITIES_DISCOVER_V2_METHOD` | 方法名常量 | `"capabilities/discoverV2"` |
| `DiscoverV2CapabilitiesRequest` | 发现请求 | 传入 `cwd`、可选 `sandbox` 和 `force_reload` |
| `DiscoverV2CapabilitiesResponse` | 发现响应 | 返回 `plugins`、`skills` 和 `warnings` |
| `ExecutorPlugin` | 插件元数据 | 包含名称、版本、根路径、文件和嵌套 skills |
| `ExecutorSkill` | 技能元数据 | 包含名称、描述、路径、可选 discovery_root、依赖与策略 |
| `ExecutorCapabilityDiscoveryV2Snapshot` | 客户端共享快照 | 包含 `environment_id` 和 `result`，用于进程内比较 |
| `SkillDiscoveryRoot` | 技能搜索根 | 表示 standalone skill 的可发现根路径 |

请求体关键字段语义如下：

| 字段 | 类型 | 含义 |
|---|---|---|
| `cwd` | `PathUri` | 工作目录 URI，用于计算线程与工作树相关能力 |
| `sandbox` | 可选 `FileSystemSandboxContext` | 可选执行沙箱上下文，影响隔离范围下的能力扫描 |
| `force_reload` | 布尔 | 强制刷新 executor 文件，即使 watcher 尚未报告变化 |

响应中的 `ExecutorPlugin` 使用形如 `<name>@<marketplace>` 的环境本地 ID，并提供远端插件 ID、版本、根路径和已发现插件文件集合；`ExecutorSkill` 的名称可能是由其最近外层插件命名空间限定的最终名称，path 指向 `SKILL.md`，而非父目录。

**章节来源**   
- [codex-rs/exec-server-protocol/src/capabilities.rs:1-133](file://codex-rs/exec-server-protocol/src/capabilities.rs#L1-L133)

### discoverV2 缓存与失效

`discoverV2/capability_manager.rs` 中的 `CapabilityManager` 是执行器能力发现的核心组件。它维护：

- 预热的全局仓库位置；
- 当前已注册的 LocationState；
- 按沙箱上下文隔离的发现缓存；
- 文件 watcher 注册与脏位标记。

其关键行为如下：

1. **预热与全局位置**  
   `prewarm_locations` 初始化 codex home、用户 home 和系统 skills 根，缓存 `CapabilityLocationRequest` 与 `CapabilityLocations`。

2. **discover 调用路径**  
   `discover(sandbox, force_reload)` 先预 warm 位置，再调用内部 `get_or_refresh_locations`。若 watcher 已成功注册且未变脏，可复用缓存的位置；否则重新解析仓库。

3. **沙箱上下文隔离**  
   同一 `LocationState` 下维护 `Vec<Arc<CachedSandboxDiscovery>>`，按 `Option<FileSystemSandboxContext>` 区分；最多缓存 16 个沙箱上下文，超出时按 FIFO 淘汰最旧条目。

4. **按需加载与一次性单元**  
   单个沙箱发现的响应使用 `OnceCell<Arc<DiscoverV2CapabilitiesResponse>>` 保证并发加载只产生一次真实扫描；`Arc` 引用可跨调用共享。

5. **Watcher 失效语义**  
   `get_or_refresh_locations` 使用原子 dirty 标记。watcher 注册失败时会降级为每次请求重新扫描；watcher 注册成功但位置变脏时，下一次刷新会重建 LocationState 并清空 sandbox_discoveries，迫使后续 discover 重建结果。

测试覆盖证实以下语义：

- 文件 watcher 投递变更后，location snapshot 会替换、sandbox_discoveries 被清空。
- 没有活跃订阅时，不会依赖背景缓存遮蔽请求级重新扫描。
- 新增全局根、更新 plugin 版本、删除或变更 skill 内容都会被下一次 discover 捕获。
- 不同沙箱上下文会并行保留各自的 discovered result，而 location snapshot 可单独被刷新。

**章节来源**   
- [codex-rs/exec-server/discoverV2/capability_manager.rs:1-184](file://codex-rs/exec-server/src/discoverV2/capability_manager.rs#L1-L184)
- [codex-rs/exec-server/discoverV2/tests/capability_watchers_tests.rs:1-200](file://codex-rs/exec-server/src/discoverV2/tests/capability_watchers_tests.rs#L1-L200)

### client_refresh 能力刷新通道

`exec-server/src/client_refresh.rs` 主要负责计划性执行器替换后的连接刷新，但其公开职责与注释明确指出：普通恢复尝试恢复相同的 executor 会话，而计划性替换需要新会话，且不等待旧恢复放弃。该通道负责：

- 查找新的 `Environment` 并复用或退休旧 session。
- 若需要，建立新的 `ExecServerClient`。
- 探测新连接状态。
- 保证 lazy client 与 `Environment` 引用稳定，仅替换底层 `ExecServerClient`。

虽然刷新入口名为 `refresh_connection`，但其设计目标是让核心层在 executor 更换或远程寻址更新后，主动调用 `Environment::refresh_connection`，然后继续通过 `capabilities/discoverV2` 预取能力快照。这样可避免旧 executor 的能力缓存误导后续模型步骤。

关键同步要求包括：

- `refresh_lock` 序列化显式 refresh。
- `reconnect` 锁保护当前连接安装与取消。
- `current_client` 锁保护当前客户端实例。
- 已 retirement 的 session 不得发布环境状态。
- 连接建立超时默认使用 `DEFAULT_REMOTE_EXEC_SERVER_CONNECT_TIMEOUT`，注册请求超时也受此限制。

```mermaid
flowchart TD
    Start["触发 connection refresh"] --> Lookup["查找新的 registry bundle"]
    Lookup --> Stale{"观察到的 client 是否已变更"}
    Stale -->|是| Restart["重新进入循环"]
    Stale -->|否| SameOrReplace{"是否可复用相同 executor 连接"}
    SameOrReplace -->|是| Break["保留原连接"]
    SameOrReplace -->|否| ClaimRetirement["退休旧 session"]
    ClaimRetirement --> CancelAttempt["取消挂起连接尝试"]
    CancelAttempt --> StateTx["广播 Disconnected 状态"]
    StateTx --> NewConnect["建立新 ExecServerClient"]
    NewConnect --> Probe["连接探测与安装"]
```

**图表来源**   
- [codex-rs/exec-server/src/client_refresh.rs:120-320](file://codex-rs/exec-server/src/client_refresh.rs#L120-L320)

**章节来源**   
- [codex-rs/exec-server/src/client_refresh.rs:1-366](file://codex-rs/exec-server/src/client_refresh.rs#L1-L366)

### 使用建议

| 场景 | 建议 |
|---|---|
| 首次加载 executor 能力 | 在连接 executor 后调用 `capabilities/discoverV2`，传入工作目录 `cwd`；无需沙箱时省略 `sandbox`。 |
| 沙箱内工具调用 | 传入 `FileSystemSandboxContext`，以便 executor 返回隔离范围内可见的技能和插件。 |
| 资源刚变化 | 使用 `force_reload: true`，跳过 watcher 缓存并强制重新扫描。 |
| 热更新执行器 | 调用 `Environment::refresh_connection`，之后重新预取 `discoverV2`，避免沿用旧 executor 的 inventory。 |
| 进程内重复请求 | 使用 `ExecutorCapabilityDiscoveryV2Snapshot` 比较 environment_id 和 result Arc 相等性，减少多余 IO。 |
| 订阅变更 | 依赖 CapabilityManager 的内部 watcher；外部消费者无需自行扫描文件系统，只需在 `force_reload` 或刷新后重新拉取快照。 |

```mermaid
sequenceDiagram
    participant Caller as "核心层调用方"
    participant Refresh as "client_refresh.rs"
    participant Manager as "CapabilityManager"
    participant Watchers as "文件 watcher"

    Caller->>Manager: "discover(cwd, sandbox, force_reload)"
    Manager->>Manager: "预热仓库位置"
    alt watcher 可用且未变脏
        Manager-->>Caller: "返回缓存的位置与沙箱发现"
    else 需要刷新
        Manager->>Watchers: "注册并标记 dirty"
        Manager->>Manager: "重建 LocationState"
        Manager-->>Caller: "返回 DiscoverV2CapabilitiesResponse"
    end
    Note over Caller,Manager: "executor 替换时调用 Environment::refresh_connection 后重新 discover"
```

**图表来源**   
- [codex-rs/exec-server/discoverV2/capability_manager.rs:60-184](file://codex-rs/exec-server/src/discoverV2/capability_manager.rs#L60-L184)
- [codex-rs/exec-server/src/client_refresh.rs:120-320](file://codex-rs/exec-server/src/client_refresh.rs#L120-L320)

## 依赖关系分析

```mermaid
classDiagram
    class RealtimeWebsocketClient {
        +connect(config, extra_headers, default_headers)
        +connect_webrtc_sideband(config, call_id, extra_headers, default_headers, transcript_state)
        +connect_existing_call_sideband(config, call_id, extra_headers, default_headers, transcript_state)
    }

    class RealtimeWebsocketConnection {
        +send_audio_frame(frame)
        +close()
        +close_transport()
    }

    class RealtimeWebsocketEvents {
        +next_event()
        +transcript_state()
        +take_completed_transcript(event, threshold)
    }

    class WebSocketConnector {
        +connect(request, config)
        +connect_loopback_direct(request, config)
    }

    class WebSocketConnection {
        +routing_affinity()
    }

    class ThreadStartParams {
        +use_search_mcp : Option&lt;bool&gt;
        +model
        +sandbox
        +effective_search_context
    }

    class ThreadRealtimeItem {
        +id
        +realtime_session_id
        +observed_at_ms
        +content
    }

    class TraceWebSocket {
        +start(listen_url)
        +exporter_endpoint()
        +listen_addr()
        +wait_for_failure()
    }

    class LazyRemoteExecServerClient {
        +refresh_connection()
    }

    class CapabilityManager {
        +prewarm_locations()
        +discover(sandbox, force_reload)
    }

    class ExecutorCapabilityDiscoveryV2Snapshot {
        +same_discovery(other)
    }

    class DiscoverV2CapabilitiesRequest {
        +cwd
        +sandbox
        +force_reload
    }

    class DiscoverV2CapabilitiesResponse {
        +plugins
        +skills
        +warnings
    }

    RealtimeWebsocketClient --> RealtimeWebsocketConnection : "创建"
    RealtimeWebsocketConnection --> RealtimeWebsocketEvents : "事件消费"
    RealtimeWebsocketClient --> WebSocketConnector : "建立底层连接"
    WebSocketConnector --> WebSocketConnection : "封装"
    ThreadStartParams --> RealtimeWebsocketClient : "线程启动时确定搜索后端"
    ThreadRealtimeItem --> RealtimeWebsocketEvents : "实时事件持久化形状"
    TraceWebSocket --> RealtimeWebsocketClient : "独立 trace 通道"
    LazyRemoteExecServerClient --> CapabilityManager : "连接刷新后预取能力"
    CapabilityManager --> ExecutorCapabilityDiscoveryV2Snapshot : "生产共享快照"
    DiscoverV2CapabilitiesRequest --> DiscoverV2CapabilitiesResponse : "发现请求"
```

**图表来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:60-190](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L60-L190)
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:20-220](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L20-L220)
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)
- [codex-rs/otel-trace-websocket/src/lib.rs:40-179](file://codex-rs/otel-trace-websocket/src/lib.rs#L40-L179)
- [codex-rs/exec-server/discoverV2/capability_manager.rs:60-184](file://codex-rs/exec-server/src/discoverV2/capability_manager.rs#L60-L184)

**章节来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:60-240](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L60-L240)
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:20-220](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L20-L220)
- [codex-rs/websocket-client/src/lib.rs:1-200](file://codex-rs/websocket-client/src/lib.rs#L1-L200)
- [codex-rs/otel-trace-websocket/src/lib.rs:1-179](file://codex-rs/otel-trace-websocket/src/lib.rs#L1-L179)
- [codex-rs/exec-server-protocol/src/capabilities.rs:1-133](file://codex-rs/exec-server-protocol/src/capabilities.rs#L1-L133)
- [codex-rs/exec-server/client_refresh.rs:1-366](file://codex-rs/exec-server/src/client_refresh.rs#L1-L366)
- [codex-rs/exec-server/discoverV2/capability_manager.rs:1-184](file://codex-rs/exec-server/src/discoverV2/capability_manager.rs#L1-L184)

## 性能与连接保活

### 性能特性

- 文本消息采用 JSON 序列化/反序列化，适合控制消息和轻量事件。
- 音频帧通过专用方法发送，避免与应用层 JSON 消息混用。
- `WebSocketConnection` 支持 Nagle 算法禁用，适合低延迟实时场景。
- 事件解析器根据协议版本选择不同分支，避免重复解析。
- 活跃转录状态使用锁保护，但只在事件处理路径上访问，影响范围有限。
- CapabilityManager 使用 `OnceCell`、`Semaphore`、`Arc` 和 atomic dirty 标记，避免重复扫描仓库和重复解析能力。
- 线程参数中的 `use_search_mcp` 是布尔值，不引入额外序列化开销；但若后续扩展为 effective 搜索上下文对象，应考虑对象大小对请求体积和索引成本的影响。
- OTel trace websocket 使用容量为 1024 的 broadcast channel 转发 trace 批次，单帧上限为 4 MB，掉队客户端会丢弃批量数据而不是阻塞接收端。

### 连接保活

- 底层 WebSocket 层自动回复 Pong。
- 应用层无需额外心跳，除非业务要求显式心跳语义。
- 若网络中间设备强制短连接，应在应用层增加业务心跳或定期发送轻量控制消息。
- 执行器连接刷新不依赖普通 WebSocket 心跳；它由 registry 查找、retirement 和新连接探测组合而成。
- OTLP trace 接收器使用本地回环监听，trace websocket 不检查 `Origin` 以外的请求头，但上游连接错误会导致该任务退出。

### 资源释放

- 连接关闭时应调用 `close` 或 `close_transport`。
- 不再使用的连接不应继续轮询 `next_event`。
- 策略撤销后的连接应立即丢弃，不可重试。
- executor 连接 retire 后不应继续发布环境状态；refresh_connection 负责在连接替换期间取消挂起的连接尝试。
- OTel trace websocket 桥析构时不 drain 广播队列；应用必须在销毁前 flush trace provider，否则尾部 trace 可能丢失。

[本节为通用指导，不直接分析具体源码行]

## 故障排查指南

### 常见问题

| 现象 | 可能原因 | 处理建议 |
|---|---|---|
| 握手返回未授权 | WebSocket 鉴权未配置正确或 Token 无效 | 检查 `Authorization: Bearer` 头、能力令牌摘要或 JWT 签发者与受众 |
| 连接被策略拒绝 | 出站网络策略不允许目标地址 | 检查代理策略、账号绑定和网络许可 |
| 收到二进制帧报错 | 期望文本协议却收到二进制帧 | 确认协议版本是否正确，检查服务端输出 |
| 连接突然结束 | 服务端关闭、网络中断或协议异常 | 根据关闭码判断是否正常结束；对异常关闭进行有限重试 |
| 事件流提前结束 | 解析器期望 `session.started` 但未收到 | 检查 Frameless Bidi 会话是否真正启动 |
| 音频无法播放 | 采样率、声道数或数据格式不匹配 | 使用 `send_audio_frame` 并核对会话音频配置 |
| 重连耗尽 | 连续多次连接失败 | 检查网络、代理、TLS 证书和服务端可用性 |
| discoverV2 返回列表陈旧 | 未刷新 watcher 也未使用 `force_reload` | 修改文件后重新调用 discover，或启用 refresh/connection refresh |
| exec 连接刷新无变化 | 观察者持有的 client 已变更或 executor registration 已换 | 检查 registry bundle 是否稳定、调用链是否竞争安装新连接 |
| 搜索结果不符合预期 | 未显式传入 `useSearchMcp`，或后续 turn 未继承线程参数 | 在 `thread/start`、`thread/resume` 或 `thread/fork` 中显式指定；检查服务端 effective 搜索上下文。 |
| 线程实时项缺少帧详情 | 使用了对 `Frame` 的 TranscriptSegment 简化转换 | 改用原始实时读取接口，而不是依赖 `From<CoreRealtimeItem>` 的转换实现。 |
| trace websocket 缺失尾部分发 | 桥未被 flush 或监听任务已退出 | 在销毁 trace 桥前 flush trace provider；检查 `wait_for_failure` 返回的错误。 |

### 错误分类

| 错误来源 | 类型 | 含义 |
|---|---|---|
| 网络策略 | `NetworkPolicyDenied` | 出站访问被策略拒绝 |
| 连接错误 | `WsError` | 底层 WebSocket 错误 |
| 协议错误 | `ApiError::Stream` | 消息编码、解析或会话状态错误 |
| 鉴权错误 | `WebsocketAuthError` | 升级前鉴权失败 |
| executor 刷新 | `ExecServerError` | 连接刷新、registry 请求或 protocol 配置错误 |
| 能力发现失败 | `io::Error` | CapabilityManager 仓库扫描失败 |
| OTLP trace 转发失败 | `anyhow::Error` | trace 接收器、websocket 监听或任务失败 |

**章节来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:60-190](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L60-L190)
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:20-220](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L20-L220)
- [codex-rs/websocket-client/src/lib.rs:1-200](file://codex-rs/websocket-client/src/lib.rs#L1-L200)
- [codex-rs/otel-trace-websocket/src/lib.rs:40-179](file://codex-rs/otel-trace-websocket/src/lib.rs#L40-L179)
- [codex-rs/exec-server-protocol/src/capabilities.rs:1-133](file://codex-rs/exec-server-protocol/src/capabilities.rs#L1-L133)
- [codex-rs/exec-server/client_refresh.rs:1-366](file://codex-rs/exec-server/src/client_refresh.rs#L1-L366)
- [codex-rs/exec-server/discoverV2/capability_manager.rs:1-184](file://codex-rs/exec-server/src/discoverV2/capability_manager.rs#L1-L184)

## 结论

Codex 的 WebSocket 实时协议以 `codex-api` 为核心，将多种协议变体统一为内部事件模型，并通过 `websocket-client` 提供安全的网络连接能力，通过 `websocket-auth` 提供灵活的升级前鉴权策略。连接建立过程强调策略校验、代理支持和 TLS 一致性；事件消费过程强调协议版本适配、活跃转录维护和清晰的错误分类。

线程协议中的 `use_search_mcp` 字段在当前快照中体现为 `thread/start`、`thread/resume` 和 `thread/fork` 请求参数的可选布尔值。它为上层提供了一个明确选择 Search MCP 或原生 web 搜索的请求级入口，而省略该字段时保持既有路由行为不变。文档需要特别注意：该字段本身并未在当前协议快照中定义为 effective 搜索模式、域名限制或会话持久化策略的完整载体；这些搜索上下文属性应视为服务端执行阶段的输入或后续协议扩展。

同时，exec-server 能力发现能力补齐了“实时事件之外”的 executor 库存可见性问题。通过 `capabilities/discoverV2`、`ExecutorCapabilityDiscoveryV2Snapshot`、`CapabilityManager` 和 `client_refresh.rs`，Codex 可以将 executor 的插件、技能和 MCP 配置纳入模型决策上下文，并在 executor 替换或文件 watcher 变更时刷新结果。线程级实时项 `ThreadRealtimeItem` 则为语音、转录和会话生命周期事件提供稳定的持久化格式。

在实际使用中，建议优先使用 `RealtimeWebsocketClient` 提供的标准接口，避免直接操作底层 WebSocket 流；对于需要高可靠性的场景，应在应用层实现有限的重连策略，并结合日志和诊断数据定位协议不匹配、鉴权失败和网络策略问题。executor 能力侧应结合 `force_reload`、沙箱上下文和 refresh_connection 控制缓存失效；若需要显式 Search MCP 行为，应在正确的线程参数中传入 `useSearchMcp`，同时谨慎对待 effective 搜索上下文、域名限制和持久化策略的后续扩展。

[本节为总结性内容，不直接分析具体源码行]

## 附录：消息类型与连接示例

### 事件类型参考

| 事件类别 | V1 示例类型 | Frameless Bidi 示例类型 | 说明 |
|---|---|---|---|
| 会话更新 | `session.updated` | `session.started`、`session.updated` | 会话建立或配置更新 |
| 输出音频 | `conversation.output_audio.delta` | `output_audio.delta` | 流式音频数据 |
| 用户转录增量 | `conversation.input_transcript.delta` | `input_transcript.added` | 用户语音转文字增量 |
| 助手转录增量 | `conversation.output_transcript.delta` | `output_transcript.added` | 助手输出转文字增量 |
| 转录完成 | `conversation.input_transcript.turn_marked` 等 | `turn.done` | 某一方转录结束 |
| 会话交接 | `conversation.handoff.requested` | `delegation.created` | 控制权交接请求 |
| 错误 | `error` | `error` | 协议或服务端错误 |

**章节来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:20-220](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L20-L220)

### 连接示例路径

- 线程启动、恢复或分叉中的搜索后端选择：  
  [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:60-190](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L60-L190)

- 线程实时项结构和转录段转换：  
  [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:20-220](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L20-L220)

- 建立 WebSocket 连接与网络策略：  
  [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

- OTel trace websocket 启动与批量转发：  
  [codex-rs/otel-trace-websocket/src/lib.rs:40-179](file://codex-rs/otel-trace-websocket/src/lib.rs#L40-L179)

- 能力发现方法名与数据结构：  
  [codex-rs/exec-server-protocol/src/capabilities.rs:1-133](file://codex-rs/exec-server-protocol/src/capabilities.rs#L1-L133)

- capability_manager 预热、缓存与刷新：  
  [codex-rs/exec-server/discoverV2/capability_manager.rs:60-184](file://codex-rs/exec-server/src/discoverV2/capability_manager.rs#L60-L184)

- 连接刷新与连接生命周期同步：  
  [codex-rs/exec-server/src/client_refresh.rs:120-320](file://codex-rs/exec-server/src/client_refresh.rs#L120-L320)

- watcher 失效与缓存语义测试：  
  [codex-rs/exec-server/discoverV2/tests/capability_watchers_tests.rs:1-200](file://codex-rs/exec-server/src/discoverV2/tests/capability_watchers_tests.rs#L1-L200)

- WebSocket 鉴权升级前校验：  
  [websocket-auth/lib.rs:300-420](file://codex-rs/websocket-auth/src/lib.rs#L300-L420)

- WebSocket 连接策略与 TLS 包装：  
  [websocket-client/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)

**章节来源**   
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:60-190](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L60-L190)
- [codex-rs/app-server-protocol/src/protocol/v2/realtime.rs:20-220](file://codex-rs/app-server-protocol/src/protocol/v2/realtime.rs#L20-L220)
- [codex-rs/websocket-client/src/lib.rs:120-220](file://codex-rs/websocket-client/src/lib.rs#L120-L220)
- [codex-rs/otel-trace-websocket/src/lib.rs:40-179](file://codex-rs/otel-trace-websocket/src/lib.rs#L40-L179)
- [codex-rs/exec-server-protocol/src/capabilities.rs:1-133](file://codex-rs/exec-server-protocol/src/capabilities.rs#L1-L133)
- [codex-rs/exec-server/discoverV2/capability_manager.rs:60-184](file://codex-rs/exec-server/src/discoverV2/capability_manager.rs#L60-L184)
- [codex-rs/exec-server/src/client_refresh.rs:120-320](file://codex-rs/exec-server/src/client_refresh.rs#L120-L320)
- [codex-rs/exec-server/discoverV2/tests/capability_watchers_tests.rs:1-200](file://codex-rs/exec-server/src/discoverV2/tests/capability_watchers_tests.rs#L1-L200)