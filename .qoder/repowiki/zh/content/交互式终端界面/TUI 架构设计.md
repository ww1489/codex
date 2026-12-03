# TUI 架构设计

<cite>
**本文引用的文件**   
- [main.rs](file://codex-rs/tui/src/main.rs)
- [lib.rs](file://codex-rs/tui/src/lib.rs)
- [app.rs](file://codex-rs/tui/src/app.rs)
- [backend_events.rs](file://codex-rs/tui/src/app/backend_events.rs)
- [startup.rs](file://codex-rs/tui/src/app/startup.rs)
- [agents_overview_discovery.rs](file://codex-rs/tui/src/app/agents_overview_discovery.rs)
- [agents_overview.rs](file://codex-rs/tui/src/app/agents_overview.rs)
- [agents_overview_threads.rs](file://codex-rs/tui/src/app/agents_overview_threads.rs)
- [event_stream.rs](file://codex-rs/tui/src/tui/event_stream.rs)
- [frame_requester.rs](file://codex-rs/tui/src/tui/frame_requester.rs)
- [screen_size.rs](file://codex-rs/tui/src/tui/screen_size.rs)
- [backend_registry.rs](file://codex-rs/tui/src/app/backend_registry.rs)
- [Cargo.toml](file://codex-rs/tui/Cargo.toml)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [云线程与 Agent 概览实时同步机制](#云线程与-agent-概览实时同步机制)
7. [依赖关系分析](#依赖关系分析)
8. [性能与渲染特性](#性能与渲染特性)
9. [终端适配与响应式设计](#终端适配与响应式设计)
10. [扩展点与自定义组件指南](#扩展点与自定义组件指南)
11. [故障排查](#故障排查)
12. [结论](#结论)

## 引言
本文面向 codex-rs 的 `codex-tui` 模块，系统梳理基于 ratatui 的终端用户界面架构。重点说明应用生命周期、事件循环、组件树组织、主入口与核心应用模块的职责划分、初始化流程、渲染循环、事件处理机制、状态管理、通信模式、终端适配策略以及扩展点。文档同时覆盖 Agent 概览在远端会话变化下的实时刷新与后台补全逻辑，帮助开发者理解“云端列表—历史显示—Show more 游标—轮询刷新”之间的边界行为。

## 项目结构
`codex-tui` 是一个 Rust crate，同时提供二进制可执行文件和库接口：
- 二进制入口：`src/main.rs`，负责命令行解析、调用库层启动函数、输出退出消息。
- 库根：`src/lib.rs`，暴露 `run_main`、`Cli`、`ExitReason`、`AppExitInfo` 等公共接口，并编排启动阶段、嵌入式/远程 App Server、会话恢复、日志、遥测、更新提示等。
- 顶层应用状态与主循环：`src/app.rs`，定义 `App` 结构体、`handle_tui_event`、渲染协调、键盘/鼠标/粘贴事件分发、侧边栏与会话状态协调等。
- 后端事件与启动调度：`src/app/backend_events.rs`、`src/app/startup.rs` 负责将 App Server 事件映射到 UI 刷新，并通过周期 tick 驱动云清单轮询。
- Agent 概览：`src/app/agents_overview.rs` 及其子模块与 `src/app/agents_overview_discovery.rs`、`src/app/agents_overview_threads.rs` 共同实现任务列表、搜索、展示状态、后台刷新与线程选择。
- TUI 基础设施：`src/tui/` 下包含事件流、帧请求器、屏幕尺寸、备用屏幕、tmux/WSL/Vim 兼容、Windows 输入序列等。
- 业务组件：`src/chatwidget/`、`src/transcript_view/`、`src/bottom_pane/`、`src/history_cell/`、`src/streaming/`、`src/markdown_render/` 等，构成以聊天为中心的交互视图。
- 构建与依赖：`Cargo.toml` 声明 ratatui、crossterm、tokio、tracing、app-server-client、config、state 等关键依赖。

```mermaid
graph TB
    Binary["二进制 main.rs"] --> Library["库 lib.rs<br/>run_main / 启动编排"]
    Library --> AppState["应用状态 app.rs<br/>App / 主事件循环"]
    AppState --> BackendEvents["后端事件 backend_events.rs<br/>Thread 通知 → 概览刷新"]
    AppState --> Startup["启动调度 startup.rs<br/>周期 tick / 速率限制 / 标题刷新"]
    AppState --> AgentsOverview["Agent 概览 agents_overview*.rs"]
    AgentsOverview --> Discovery["发现与分页 agents_overview_discovery.rs"]
    AgentsOverview --> ThreadOps["线程操作 agents_overview_threads.rs"]
    AppState --> ChatWidget["聊天组件 chatwidget"]
    AppState --> TranscriptView["转录视图 transcript_view"]
    AppState --> BottomPane["底部面板 bottom_pane"]
    AppState --> HistoryCell["历史单元格 history_cell"]
    AppState --> Streaming["流式渲染 streaming"]
    AppState --> MarkdownRender["Markdown 渲染 markdown_render"]
    AppState --> TuiCore["TUI 核心 tui/*<br/>事件流/帧请求/尺寸"]
    TuiCore --> Crossterm["crossterm 终端输入输出"]
    Crossterm --> Terminal["操作系统终端"]
```

**图表来源**
- [main.rs:1-59](file://codex-rs/tui/src/main.rs#L1-L59)
- [lib.rs:1180-1420](file://codex-rs/tui/src/lib.rs#L1180-L1420)
- [app.rs:817-1483](file://codex-rs/tui/src/app.rs#L817-L1483)
- [backend_events.rs:90-154](file://codex-rs/tui/src/app/backend_events.rs#L90-L154)
- [startup.rs:1850-1890](file://codex-rs/tui/src/app/startup.rs#L1850-L1890)
- [event_stream.rs:1-200](file://codex-rs/tui/src/tui/event_stream.rs#L1-L200)

**章节来源**
- [Cargo.toml:1-196](file://codex-rs/tui/Cargo.toml#L1-L196)

## 核心组件
- **二进制入口 main.rs**：解析顶层 CLI，合并配置覆盖项，调用 `run_main`，根据 `ExitReason` 决定退出码并格式化退出消息。
- **库层 lib.rs**：
  - 暴露 `run_main`，封装启动恢复作用域、错误恢复、致命退出时终端还原。
  - 内部 `run_ratatui_app` 完成颜色支持、panic 钩子、更新提示、会话日志、App Server 连接、登录状态、工作区与模型选择、会话恢复等。
  - 导出 `AppExitInfo`、`ExitReason`、`TokenUsage`、`Terminal`、`ComposerAction`、`ComposerInput` 等供上层使用。
- **应用状态 app.rs**：
  - `App` 持有聊天组件、转录视图、底部面板、历史单元格、键绑定、重连状态、回退浏览状态、后台语音任务、Agent 概览状态与后端注册表等。
  - `handle_tui_event` 是主事件循环中的统一处理器，负责事件路由、模态优先、快捷键组合、离线模式、侧边栏交互、粘贴归一化、绘制前预渲染、历史可见性同步等。
  - `render_chat_widget_frame` 负责按当前上下文（独立终端或内联）渲染聊天组件，并协调光标位置、图像放置、视口重排。
- **后端事件与启动调度**：
  - `backend_events.rs` 把 App Server 的 Thread 生命周期通知映射到 Agent 概览，判断是否需要触发“云清单脏标记 + 延迟刷新”。
  - `startup.rs` 在主循环中通过周期 tick 对云端后台发起库存轮询，避免远端会话变化后长时间陈旧。
- **Agent 概览与发现**：
  - `agents_overview.rs` 维护线程元数据、未读集合、展示状态、可见线程 ID、活跃刷新任务、清理删除记录等。
  - `agents_overview_discovery.rs` 负责分页发现、排序降级、“Show more” 游标和 Cloud refresh frontier。
  - `agents_overview_threads.rs` 负责具体的线程刷新队列、分片填充、Show more 排队与可见行保持。
- **后端注册表 backend_registry.rs**：跟踪线程归属、后端标识、已连接的请求句柄，并为每个后端提供 `request_handle`。
- **TUI 基础设施 tui/**：
  - `event_stream.rs`：抽象事件源、共享 crossterm 输入、暂停/恢复事件流、draw 广播、tmux 尺寸监控。
  - `frame_requester.rs`：异步帧调度器，用于按需刷新 UI。
  - `screen_size.rs`：屏幕尺寸计算与延迟刷新策略。

**章节来源**
- [main.rs:1-59](file://codex-rs/tui/src/main.rs#L1-L59)
- [lib.rs:1180-1420](file://codex-rs/tui/src/lib.rs#L1180-L1420)
- [app.rs:817-1483](file://codex-rs/tui/src/app.rs#L817-L1483)
- [backend_events.rs:90-154](file://codex-rs/tui/src/app/backend_events.rs#L90-L154)
- [agents_overview_discovery.rs:1-200](file://codex-rs/tui/src/app/agents_overview_discovery.rs#L1-L200)
- [agents_overview.rs:201-574](file://codex-rs/tui/src/app/agents_overview.rs#L201-L574)
- [agents_overview_threads.rs:370-450](file://codex-rs/tui/src/app/agents_overview_threads.rs#L370-L450)

## 架构总览
TUI 采用分层架构：
- 入口层：`main.rs` 负责 CLI 与进程退出。
- 编排层：`lib.rs` 的 `run_main` 和 `run_ratatui_app` 负责环境初始化、App Server 连接、会话恢复、日志与遥测、更新提示、登录与工作区协商。
- 应用层：`app.rs` 的 `App` 作为状态机与事件中枢，协调聊天、转录、底部面板、历史、侧边栏、语音、重连、Agent 概览、后端事件等子系统。
- 后端同步层：`backend_events.rs` 和 `startup.rs` 将远端线程状态变化转换为概览刷新与后台轮询。
- 组件层：`chatwidget`、`transcript_view`、`bottom_pane`、`history_cell`、`streaming`、`markdown_render` 等实现具体视图逻辑。
- TUI 基础层：`tui/*` 封装终端事件、帧调度、尺寸、备用屏幕、平台差异。

```mermaid
sequenceDiagram
    participant Main as "main.rs"
    participant Lib as "lib.rs run_main"
    participant App as "app.rs App"
    participant BackendEvents as "backend_events.rs"
    participant Startup as "startup.rs"
    participant Overview as "agents_overview*"
    participant Backend as "App Server / 云端"

    Main->>Lib: 解析 CLI 并调用 run_main
    Lib->>Lib: 启动恢复作用域 / panic 钩子 / 更新提示
    Lib->>Backend: 连接嵌入式或远程 App Server
    Lib->>App: 创建 App 并进入事件循环
    loop 启动与运行时
        Startup->>App: 周期 tick（时钟/标题/提交/速率限制）
        Startup->>App: 调用 poll_cloud_inventory（Cloud 所有者）
        Backend-->>BackendEvents: Thread 通知/状态变更
        BackendEvents->>Overview: 插入 cloud_inventory_dirty / refresh_recent_backends
        Overview->>Backend: 请求线程列表 / 历史 / 使用量
    end
    loop 事件循环
        App->>App: handle_tui_event 路由与状态更新
        App->>ChatWidget: 渲染聊天组件
        App->>TranscriptView: 同步历史与阅读确认
        App->>BottomPane: 审批/命令/对话编辑器
        App->>Backend: 发送请求 / 订阅通知
        App->>Tui: 请求下一帧 / 更新光标
    end
    App-->>Lib: 返回 AppExitInfo
    Lib-->>Main: 格式化退出消息并设置退出码
```

**图表来源**
- [main.rs:1-59](file://codex-rs/tui/src/main.rs#L1-L59)
- [lib.rs:1180-1420](file://codex-rs/tui/src/lib.rs#L1180-L1420)
- [app.rs:817-1483](file://codex-ri/s/tui/src/app.rs#L817-L1483)
- [backend_events.rs:90-154](file://codex-rs/tui/src/app/backend_events.rs#L90-L154)
- [startup.rs:1850-1890](file://codex-rs/tui/src/app/startup.rs#L1850-L1890)

## 详细组件分析

### 主应用入口 main.rs
职责：
- 解析顶层 CLI，合并配置覆盖项。
- 调用 `run_main`，获得 `ExitInfo`。
- 根据 `ExitReason` 判断是否致命错误，打印退出消息，设置退出码。

关键点：
- 使用 `supports_color` 控制颜色输出。
- 将 `ExitReason::Fatal` 映射为非零退出码。

**章节来源**
- [main.rs:1-59](file://codex-rs/tui/src/main.rs#L1-L59)

### 核心库 lib.rs 与运行入口
职责：
- 暴露 `run_main`，包装启动恢复作用域，捕获致命错误并恢复终端。
- 内部 `run_ratatui_app` 完成：
  - 颜色支持与 panic 钩子链式注册。
  - 更新提示（非 debug 构建）。
  - 高保真会话事件日志。
  - 启动 App Server（嵌入式/本地守护/远程/云端），并根据目标设置遥测标签。
  - 登录状态获取、工作区信任、OSS Provider 写入、模型提供者覆盖。
  - 会话恢复、重新连接、侧边栏与回放、外部编辑器启动。
  - 最终返回 `AppExitInfo`，包括 token 用量、线程 ID、断开信息、更新动作、退出原因。

关键数据结构与流程：
- `AppServerTarget` 枚举：Embedded / Cloud / LocalDaemon / Remote。
- `start_embedded_app_server` 与 `init_state_db_for_app_server_target` 负责嵌入式服务与状态数据库初始化。
- `run_ratatui_app` 中多次通过 `startup_draft.run_until` 与 UI 协作进行耗时操作。

**章节来源**
- [lib.rs:1180-1420](file://codex-rs/tui/src/lib.rs#L1180-L1420)

### 应用状态与主事件循环 app.rs
职责：
- `App` 聚合聊天组件、转录视图、底部面板、历史单元格、键绑定、重连状态、回退浏览、语音任务、Agent 概览等。
- `handle_tui_event` 是统一事件处理器，负责：
  - 模态优先与焦点边界：确保未绘制的选择器不抢占模态输入。
  - 快捷键组合与全局短键：如工作区 leader、语音切换、Vim 插入 Esc 恢复。
  - 离线模式限制：限制部分输入，允许特定视图继续交互。
  - 侧边栏与被动转录交互：点击、拖拽、URL 打开。
  - 粘贴文本规范化：CRLF 到 LF。
  - 绘制前预渲染：清空标题、准备图像、同步警告、调度重排。
  - 历史可见性与阅读确认：根据焦点与遮罩决定是否订阅历史。
  - 空闲绘制时的剪贴板推进与外部编辑器触发。

渲染流程：
- `render_chat_widget_frame` 区分独立终端与内联视图。
- 当处于独立终端时直接渲染“拥有转录”；否则准备图像、暂停空状态动画、同步警告、计算期望高度、调用 `draw_with_resize_reflow` 绘制聊天组件，并设置光标位置与图像放置。
- 在非仪表盘模式下可能触发即时重排，避免全屏内联遮罩导致历史滚动异常。

```mermaid
flowchart TD
    Start(["进入 handle_tui_event"]) --> ModalCheck{"存在活跃模态或未绘制选择器?"}
    ModalCheck -->|是| SuppressInput["抑制输入并请求下一帧"] --> Continue(["返回继续"])
    ModalCheck -->|否| RouteChord["路由快捷键组合"]
    RouteChord --> SideFocus{"侧边栏焦点事件?"}
    SideFocus -->|是| HandleSide["处理侧边栏事件"] --> Continue
    SideFocus -->|否| MouseClick{"鼠标点击命中对话区域?"}
    MouseClick -->|是| PassiveDrag["被动转录拖拽/URL 打开"] --> Continue
    MouseClick -->|否| OfflineCheck{"离线模式且输入受限?"}
    OfflineCheck -->|是| RestrictedMode["进入受限输入模式"] --> Continue
    OfflineCheck -->|否| DrawPrep["绘制前预渲染 / 清空标题 / 准备图像"]
    DrawPrep --> RenderFrame["render_chat_widget_frame 渲染聊天组件"]
    RenderFrame --> HistorySync["同步历史可见性与阅读确认"]
    HistorySync --> IdleClipboard{"空闲绘制?"}
    IdleClipboard -->|是| ClipboardAdvance["推进剪贴板"] --> Continue
    IdleClipboard -->|否| Continue
```

**图表来源**
- [app.rs:817-1483](file://codex-rs/tui/src/app.rs#L817-L1483)

**章节来源**
- [app.rs:817-1483](file://codex-rs/tui/src/app.rs#L817-L1483)

### TUI 基础设施 tui/*
事件流与帧调度：
- `event_stream.rs` 定义 `EventBroker`、`TuiEventStream`、`EventSource`：
  - 共享 crossterm 输入源，支持暂停/恢复，避免 stdin 被其他进程窃取。
  - 将 crossterm 事件映射为 `TuiEvent`，并提供 draw 广播通道。
  - tmux 尺寸监控会在尺寸变化时唤醒 draw 订阅，使其成为 resize 事件。
  - Windows 上需要确保控制台输入记录模式，避免导航键以转义字节到达。
- `frame_requester.rs` 提供异步帧调度器，允许组件请求下一帧而不阻塞事件循环。
- `screen_size.rs` 负责屏幕尺寸计算与延迟刷新，结合 `frame_requester.schedule_frame_in` 平滑过渡。

```mermaid
classDiagram
    class EventBroker {
        +pause_events()
        +resume_events()
        +resume_events_rx()
        -state : Mutex<EventBrokerState>
        -size_monitor : Option<SizeMonitor>
    }

    class TuiEventStream {
        +new(broker, draw_rx, terminal_focused)
        -broker : Arc<EventBroker>
        -draw_stream : BroadcastStream
        -resume_stream : WatchStream
        -terminal_focused : AtomicBool
    }

    class EventSource {
        <<trait>>
        +poll_next(cx) -> Poll<Option<EventResult>>
    }

    class CrosstermEventSource {
        +events : EventStream
    }

    EventBroker --> SizeMonitor : "可选尺寸监控"
    TuiEventStream --> EventBroker : "共享输入源"
    CrosstermEventSource ..|> EventSource
```

**图表来源**
- [event_stream.rs:1-200](file://codex-rs/tui/src/tui/event_stream.rs#L1-L200)

**章节来源**
- [event_stream.rs:1-200](file://codex-rs/tui/src/tui/event_stream.rs#L1-L200)
- [frame_requester.rs:96-120](file://codex-rs/tui/src/tui/frame_requester.rs#L96-L120)
- [screen_size.rs:20-70](file://codex-rs/tui/src/tui/screen_size.rs#L20-L70)

## 云线程与 Agent 概览实时同步机制
这部分专门说明 Agent 概览如何在远端会话变化后保持最新，以及 Show more 与后台轮询如何协同工作。

### 整体行为
- Agent 概览不是静态快照，而是“由后端注册表追踪 ownership + 云清单 discovery + 线程状态通知 + 后台轮询”构成的增量视图。
- 当后端收到 Thread 相关通知（存档/反存档/状态变化）时：
  - 若该线程仍属于本后端：直接更新概览状态并刷新 UI。
  - 若该线程属于云后端且云刷新尚未完成，则标记 `cloud_inventory_dirty`，等待 Cloud refresh 结束再刷新。
  - 否则立即加入 `refresh_recent_backends`，并在云清单可见时启动一次后端专属刷新。
- 在 App Server 会话建立后，`startup.rs` 会通过一个周期 tick 触发 `poll_cloud_inventory(session, attached)`，在未附加 conversation stream 的情况下让 Cloud 清单保持周期性拉取。

```mermaid
flowchart TD
    Start(["App Server 连接"]) --> Attached{"已附加 conversation stream?"}
    Attached -->|是| Subscribe["订阅 Thread 通知"]
    Attached -->|否| NoStream["无 stream 监听"]
    Start --> Tick["启动周期 tick"]
    Tick --> Poll["poll_cloud_inventory(session, has_attachment)"]
    Poll --> Filter{"已有活跃刷新?<br/>不在预览页?<br/>未标记 dirty?<br/>已初始化且 no attachment?"}
    Filter -->|全部满足| Skip["跳过本轮轮询"]
    Filter -->|任一失败| Mark["插入 refresh_recent_backends"]
    Mark --> Visible{"AgentsOverview 正位于底部 pane?"}
    Visible -->|是| StartRefresh["start_agents_overview_refresh_for_backend"]
    Visible -->|否| Wait["暂不调度刷新"]
```

**图表来源**
- [startup.rs:1850-1890](file://codex-rs/tui/src/app/startup.rs#L1850-L1890)
- [backend_events.rs:90-154](file://codex-rs/tui/src/app/backend_events.rs#L90-L154)

### 后端事件驱动的刷新条件
`backend_events.rs` 的核心逻辑如下：
- 如果是 Thread 生命周期通知（归档/反归档/状态变化）且线程属于本后端：
  - 跟踪通知、刷新 UI。
  - 如果线程当前已经显示且只是状态变化，则不再重复触发完整刷新，因为线程行已在列表中。
- 如果不是线程自身显示的场景，或者云刷新仍在进行中：
  - 标记 `cloud_inventory_dirty`，让下一次刷新有机会重建完整清单，而不是只增量补充线程详情。
- 如果云刷新未完成且后端有 Cloud 请求句柄，则直接进入延迟刷新路径。
- 如果 Cloud 清单可见（即当前后端就是 App Server 后端、未离线、且 AgentsOverview 是当前底部 pane），则直接调用 `start_agents_overview_refresh_for_backend`。

**代码依据**
- [backend_events.rs:90-154](file://codex-rs/tui/src/app/backend_events.rs#L90-L154)

### 周期轮询与无 stream 场景
`startup.rs` 的主运行循环中包含多个 tick：
- 速率限制轮询。
- 标题与目标状态刷新。
- 提交动画。
- **Cloud 清单轮询**：当 `cloud_owner.is_some()` 时，通过 `cloud_inventory_poll.tick()` 触发 `app.poll_cloud_inventory(session, handle.has_attachment())`。

`poll_cloud_inventory` 的关键决策：
- 如果已有活跃刷新，或直接忽略：返回。
- 若满足以下条件，则跳过本轮轮询：
  - 当前没有 pending Cloud refresh。
  - 当前也没有 `cloud_inventory_dirty`。
  - 当前没有 `refresh_recent_backends` 标记。
  - 后端已初始化。
  - 本次 has_attachment 为假。
- 否则将后端插入 `refresh_recent_backends`，并在 `cloud_inventory_visible` 条件下立即调度刷新。

因此，“每 10 秒轮询”更准确的理解是：**在 Cloud 所有者存在且周期 tick 到达时，若上次轮询被跳过，下一次 tick 会再次检查；一旦 session 未附加 stream 但满足刷新条件，就会把后端排队进入刷新队列。** 这并不等价于无条件每 10 秒发起完整请求，而是“无 stream 监听场景下的一种兜底刷新方式”，受 visible/initialized/dirty/pending 多重约束。

**代码依据**
- [startup.rs:1850-1890](file://codex-rs/tui/src/app/startup.rs#L1850-L1890)
- [backend_events.rs:125-144](file://codex-rs/tui/src/app/backend_events.rs#L125-L144)

### Cloud 发现与 “Show more” 游标
`agents_overview_discovery.rs` 中 `AgentsOverviewDiscovery` 维护：
- `sources`：最多两个 SourcePage，第一个对应交互式后端，第二个对应 Exec/AppServer 分类。
- `cloud_frontier`：Cloud 首次非空刷新中最旧行的时间戳与 thread id，用来界定 “Show more” 可见边界。
- `cloud_refresh`：未消费的 Cloud refresh page，用于后续刷新。
- `fresh_cloud_page_ids`：最近一次 Cloud 清单刷新的线程 id 集合，用于恢复可能错过的反归档。

Cloud 列表刷新流程要点：
1. 普通后端直接调用 `next_batch`，分别拉取交互式与 other 两类后端。
2. Cloud 后端会把 `other` 置为 exhausted，只拉取 Cloud 自身。
3. 若非 recent 刷新，则复用 `sources[0]`；若 recent 刷新且有缓存的 `cloud_refresh`，则先恢复缓存。
4. 设置 `page.size = limit`，sort_key 固定为 `UpdatedAt`。
5. 若正在 recent 刷新且有 `cloud_frontier`：
   - 扫描已取到的行，找到第一行其 `updated_at < frontier.updated_at`，或相同时间戳且 thread id 等于 frontier id，再向后切一刀。
   - 这样保证“Show more”最后到达的行不会再次出现，即使该行移动或归档后边界仍然有效。
6. 如果页面仍有剩余内容，放入 `cloud_refresh` 供下次使用。
7. 若第一次非空 refresh 列表为空，也 seed frontier。
8. 最终用新行集合的 thread id 更新 `fresh_cloud_page_ids`。

**代码依据**
- [agents_overview_discovery.rs:201-451](file://codex-rs/tui/src/app/agents_overview_discovery.rs#L201-L451)

### 后台刷新与历史保持
`agents_overview.rs` 与 `agents_overview_threads.rs` 共同维持：
- `visible_thread_ids`：当前展示的线程 id 顺序。
- `refill_by_backend`：因生命周期移除造成的空缺数量。
- `show_more_backends`：应显示 “Show more” 的后端。
- `pending_refresh_backends`：排队待运行的后端刷新。
- `active_refresh_recent`：是否正在进行 Cloud recent 刷新。
- `refresh_show_more`：本次刷新结果是否包含 Show more 请求。
- `refresh_task`：当前后台刷新 task。

刷新结果回调 `apply_agents_overview_thread_refresh`：
- 清除当前 active refresh 与 thread ids。
- 根据 `refill_succeeded` 设置 initialized 状态。
- 使用 `discovery.fresh_cloud_page_ids` 恢复可能被漏掉的反归档线程。
- 如果 discovery 不再有更多内容，则移除 vacancy 与 Show more 标志。
- 合并 threads、last_messages、unread、usage、activity。
- 如果 refill succeeded，并且某后端 discovery 还有更多、且有 vacancy 或 show more backends 标记，则将该后端加入 `pending_refresh_backends`。
- 最后调用 `drain_agents_overview_refresh_queue`，尝试执行下一个后端刷新。

`drain_agents_overview_refresh_queue`：
- 若已有活跃刷新或离线模式，则不执行。
- 检查当前底部 pane 是否选中 AgentsOverview，或后端尚未初始化。
- 从 `pending_refresh_backends` 选择一个可用后端，并发出刷新。

这样保证了：
- 已显示的线程在远端变化后不会被整个列表替换；
- 空缺会通过 backlog 自动补充；
- “Show more” 游标只在 discovery 真正还有内容时显示；
- Cloud refresh 与 metadata refresh 解耦，但共享后端刷新槽位。

**代码依据**
- [agents_overview.rs:184-574](file://codex-rs/tui/src/app/agents_overview.rs#L184-L574)
- [agents_overview_threads.rs:370-450](file://codex-rs/tui/src/app/agents_overview_threads.rs#L370-L450)

### 线程所有权与后端注册表
`backend_registry.rs` 是概览刷新的重要边界：
- `thread_label_style`：标记 cloud 后端线程标签样式。
- `owner(thread_id)`：查线程归属后端。
- `register_started`：校验新建会话归属与观察到的后端一致。
- `observe`：防止冲突的归属；不一致时记录 warn 并拒绝。
- `connect/disconnect`：注册或丢弃后端请求句柄。
- `request_handle(owner)`：供 overview 查询某个后端是否能发起 Cloud/list 请求。

这意味着：
- 概览中保留的历史线程，只有在其 `owner` 仍可查到 `AppServerRequestHandle` 时，才会继续被视为有效候选。
- 断开后端时，只丢弃 request handle，不删除已经标注归属的 thread id；因此过期列表仍可在短时间内保持稳定，直到下一次完整刷新。

**代码依据**
- [backend_registry.rs:1-77](file://codex-rs/tui/src/app/backend_registry.rs#L1-L77)

### 时序图：云会话变化后的概览更新
```mermaid
sequenceDiagram
    participant Startup as "startup.rs tick"
    participant Events as "backend_events.rs"
    participant Overview as "agents_overview*"
    participant Discovery as "agents_overview_discovery.rs"
    participant Registry as "backend_registry.rs"
    participant Server as "App Server"

    Startup->>Startup: cloud_inventory_poll.tick()
    Startup->>Events: poll_cloud_inventory(session, attached)
    alt 有活跃刷新或不可见
        Events->>Startup: 跳本轮
    else 满足刷新条件
        Events->>Overview: refresh_recent_backends.insert(owner)
        Events->>Overview: start_agents_overview_refresh_for_backend
        Overview->>Registry: request_handle(owner)
        Registry-->>Overview: AppServerRequestHandle
        Overview->>Server: ThreadList / ThreadDetails / Usage
        Server-->>Overview: ThreadListResponse / Thread / Metrics
        Overview->>Discovery: next_overview_page / fill
        Discovery-->>Overview: rows / fresh_cloud_page_ids
        Overview->>Overview: apply_agents_overview_thread_refresh
        Overview->>Overview: drain_agents_overview_refresh_queue
    end
```

**图表来源**
- [startup.rs:1850-1890](file://codex-rs/tui/src/app/startup.rs#L1850-L1890)
- [backend_events.rs:125-154](file://codex-rs/tui/src/app/backend_events.rs#L125-L154)
- [agents_overview.rs:374-574](file://codex-rs/tui/src/app/agents_overview.rs#L374-L574)
- [agents_overview_discovery.rs:201-451](file://codex-rs/tui/src/app/agents_overview_discovery.rs#L201-L451)
- [backend_registry.rs:44-77](file://codex-rs/tui/src/app/backend_registry.rs#L44-L77)

**章节来源**
- [startup.rs:1850-1890](file://codex-rs/tui/src/app/startup.rs#L1850-L1890)
- [backend_events.rs:90-154](file://codex-rs/tui/src/app/backend_events.rs#L90-L154)
- [agents_overview_discovery.rs:1-451](file://codex-rs/tui/src/app/agents_overview_discovery.rs#L1-L451)
- [agents_overview.rs:201-574](file://codex-rs/tui/src/app/agents_overview.rs#L201-L574)
- [agents_overview_threads.rs:370-450](file://codex-rs/tui/src/app/agents_overview_threads.rs#L370-L450)
- [backend_registry.rs:1-77](file://codex-rs/tui/src/app/backend_registry.rs#L1-L77)

## 依赖关系分析
- 构建依赖：ratatui（启用滚动区域、不稳定渲染器行信息、不稳定 widget 引用）、crossterm（启用 bracketed-paste、event-stream）、tokio（多核运行时、信号、时间、IO）、tracing（日志）、syntect/two-face（语法高亮）、image（图片解码）、arboard（剪贴板，排除 Android）、platform-specific 依赖（macOS accessibility、Linux zbus、Windows sys）。
- 运行时依赖：
  - `codex-app-server-client`：嵌入或连接 App Server，发送请求、接收通知。
  - `codex-config` / `codex-cloud-config`：加载配置、云端配置包。
  - `codex-state` / `codex-rollout`：状态数据库、灰度与发布相关。
  - `codex-login`：认证与账户信息。
  - `codex-exec-server`：执行服务器与环境管理。
  - `codex-history` / `codex-message-history`：历史与消息持久化。
  - `codex-model-provider` / `codex-models-manager`：模型与预设。
  - `codex-terminal-detection`：终端检测与 UA。
  - `codex-worktree`：工作区管理。
  - `codex-utils-*`：路径、缓存、沙箱摘要、睡眠抑制等工具。

耦合与内聚：
- `lib.rs` 与 `app.rs` 强耦合于 App Server 协议与配置模型，但通过 `AppServerSession` 与 `AppServerClient` 解耦底层通信。
- `app.rs` 对 `tui/*` 弱耦合，仅通过 `TuiEvent`、`frame_requester`、屏幕尺寸等接口交互。
- `backend_events.rs` 与 `agents_overview*` 通过 App 状态字段协作，但不直接引入复杂组件依赖。
- `backend_registry.rs` 为所有后端行为提供统一 ownership 查询点。

潜在循环依赖：
- 组件层尽量通过 trait 与事件总线解耦，避免直接双向依赖。
- `tui/*` 不依赖业务组件，保证基础设施稳定。

外部集成点：
- App Server（嵌入式/本地守护/远程/云端）
- 文件系统与工作区
- 终端输入输出（crossterm）
- 剪贴板（arboard）
- 图片解码（image/syntect）
- 日志与遥测（tracing/opentelemetry）

**章节来源**
- [Cargo.toml:1-196](file://codex-rs/tui/Cargo.toml#L1-L196)
- [lib.rs:1180-1420](file://codex-rs/tui/src/lib.rs#L1180-L1420)
- [app.rs:817-1483](file://codex-rs/tui/src/app.rs#L817-L1483)
- [backend_events.rs:90-154](file://codex-rs/tui/src/app/backend_events.rs#L90-L154)
- [backend_registry.rs:1-77](file://codex-rs/tui/src/app/backend_registry.rs#L1-L77)

## 性能与渲染特性
- 帧调度：通过 `frame_requester.schedule_frame()` 与 `schedule_frame_in` 精确控制刷新时机，避免无谓重绘。
- 滚动区域与渲染优化：ratatui 的 `scrolling-regions` 与 `unstable-rendered-line-info` 提升大文档渲染性能。
- 图像放置：在聊天组件渲染后注入图像布局，减少重复计算。
- 粘贴批处理：`paste_burst_tick` 合并短时大量粘贴，降低频繁重排。
- 尺寸重排：`draw_with_resize_reflow` 仅在必要时触发重排，避免全屏遮罩导致的无限重绘。
- 历史记录可见性：仅在终端聚焦且无遮罩时订阅历史，减少不必要的数据传输与渲染。
- Agent 概览刷新节流：共享 `pending_refresh_backends`，避免同一时刻多个后端同时刷新。
- Cloud 分页保护：通过 `cloud_frontier` 与 `cloud_refresh` 避免重复列出或丢失最近变化。

**章节来源**
- [app.rs:1365-1483](file://codex-rs/tui/src/app.rs#L1365-L1483)
- [agents_overview_discovery.rs:201-451](file://codex-rs/tui/src/app/agents_overview_discovery.rs#L201-L451)
- [agents_overview.rs:374-574](file://codex-rs/tui/src/app/agents_overview.rs#L374-L574)
- [screen_size.rs:20-70](file://codex-rs/tui/src/tui/screen_size.rs#L20-L70)

## 终端适配与响应式设计
- 备用屏幕与独立终端：在独立终端模式下，TUI 接管整个屏幕；在内联模式中，TUI 以固定高度渲染，避免干扰宿主终端。
- tmux 与 WSL：尺寸监控与键盘模式检测确保在不同终端环境中正确响应 resize 与特殊键序列。
- Vim 与 VSCode 终端：Esc 行为与按键映射在 Vim 插入模式与 VSCode 终端中有特殊处理，避免误消费导航键。
- Windows 控制台：确保输入记录模式，避免 VT 输入继承导致键值异常。
- 响应式布局：根据屏幕尺寸动态计算聊天组件期望高度，并在仪表盘与内容高度之间切换，避免历史滚动错位。
- Agent 概览可见性：仅当 AgentsOverview 是当前底部 pane 时触发完整 Cloud inventory 刷新，减少无关上下文带来的负载。

**章节来源**
- [event_stream.rs:1-200](file://codex-rs/tui/src/tui/event_stream.rs#L1-L200)
- [app.rs:1365-1483](file://codex-rs/tui/src/app.rs#L1365-L1483)
- [backend_events.rs:146-154](file://codex-rs/tui/src/app/backend_events.rs#L146-L154)

## 扩展点与自定义组件指南
扩展点：
- 组件树扩展：在 `app.rs` 的 `render_chat_widget_frame` 中，通过 `chat_widget.render(area, frame.buffer)` 注入自定义组件逻辑。
- 事件路由扩展：在 `handle_tui_event` 中添加新的事件分支，处理自定义快捷键或鼠标行为。
- App Event 扩展：新增 `AppEvent` 变体并通过 `AppEventSender` 发送，供其他组件订阅。
- TUI 基础设施扩展：在 `tui/*` 中增加新的事件源、尺寸监控或帧调度策略。
- Agent 概览扩展：通过 `backend_events.rs` 的 App Server 事件链路接入新的后端通知类型，或扩展 `agents_overview_discovery.rs` 的分页来源。

自定义组件开发步骤：
1. 定义组件状态与渲染逻辑，实现 `Renderable` 或 ratatui `Widget`。
2. 在 `App` 中持有组件实例，并在 `render_chat_widget_frame` 中调用其渲染方法。
3. 如需处理用户输入，在 `handle_tui_event` 中分派到组件的事件处理方法。
4. 使用 `AppEventSender` 与其他模块通信，避免直接耦合。
5. 在测试中使用 `test_support` 提供的辅助函数构造 `Tui` 与 `Buffer`，验证渲染快照。

最佳实践：
- 保持组件职责单一，避免在单个组件中混合过多状态。
- 使用 `frame_requester` 按需刷新，避免全局频繁重绘。
- 对大文档与长列表使用分页与虚拟滚动策略。
- 对图像与 Markdown 渲染进行懒加载与缓存。
- 对新后端同步逻辑，优先考虑 `backend_events.rs` 的通知路径，再通过 `agents_overview` 状态字段驱动刷新。

**章节来源**
- [app.rs:1365-1483](file://codex-rs/tui/src/app.rs#L1365-L1483)
- [lib.rs:201-450](file://codex-rs/tui/src/lib.rs#L201-L450)
- [backend_events.rs:90-154](file://codex-rs/tui/src/app/backend_events.rs#L90-L154)
- [test_support.rs:1-100](file://codex-rs/tui/src/app/test_support.rs#L1-L100)

## 故障排查
常见问题与定位：
- 终端无法恢复：检查 `restore_terminal_before_fatal_exit` 与 panic 钩子是否正确安装。
- 输入被其他进程窃取：确认 `EventBroker.pause_events` 与 `resume_events` 调用时机，避免 crossterm 事件流常驻 stdin。
- 键盘行为异常：检查 Windows 控制台输入记录模式与 tmux/WSL/Vim 键盘模式检测。
- 渲染卡顿：检查 `frame_requester.schedule_frame_in` 是否过度频繁，图像放置是否重复计算。
- 历史不更新：确认历史可见性条件满足，阅读确认是否成功发送。
- Agent 概览不刷新：
  - 检查当前是否位于 AgentsOverview 底部 pane。
  - 检查 `refresh_recent_backends` 与 `cloud_inventory_dirty` 是否有对应后端。
  - 检查后端是否已通过 `backend_registry.connect` 注册 request handle。
  - 检查 `app_server_backend_id` 是否与后端 owner 一致。
  - 对于 Cloud 列表，检查 `discovery.has_more()` 与 `cloud_frontier` 是否仍阻止刷新完成。

建议日志：
- 启用 tracing 与 session log，记录 App Server 连接、登录状态、历史请求、渲染帧数。
- 在关键分支添加 trace/warn/error，便于快速定位问题。
- 针对 Cloud 列表刷新，关注 `failed to list more agent threads`、`ignoring conflicting thread ownership` 等告警。

**章节来源**
- [lib.rs:1180-1420](file://codex-rs/tui/src/lib.rs#L1180-L1420)
- [event_stream.rs:1-200](file://codex-rs/tui/src/tui/event_stream.rs#L1-L200)
- [agents_overview_discovery.rs:201-451](file://codex-rs/tui/src/app/agents_overview_discovery.rs#L201-L451)
- [backend_registry.rs:15-43](file://codex-rs/tui/src/app/backend_registry.rs#L15-L43)

## 结论
`codex-tui` 以 `main.rs` 为入口、`lib.rs` 为编排中心、`app.rs` 为核心状态与事件循环、`tui/*` 为基础设施、组件层实现具体视图的方式，构建了可扩展、高性能、终端友好的 TUI 架构。在 Agent 概览方面，代码通过后端事件驱动与 Cloud 清单轮询相结合的方式，使“远端会话变化 — 历史展示 — Show more 游标 — 后台补全”形成闭环：既不会因为一次网络变更重置已显示的内容，也能在缺少实时 stream 的场景下通过定期轮询缓解陈旧问题。扩展点清晰，便于开发者在不破坏现有结构的前提下添加新功能、新后端或自定义组件。