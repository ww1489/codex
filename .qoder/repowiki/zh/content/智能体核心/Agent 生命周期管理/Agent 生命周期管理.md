# Agent 生命周期管理

<cite>
**本文引用的文件**   
- [agent/mod.rs](file://codex-rs/core/src/agent/mod.rs)
- [agent/types.rs](file://codex-rs/core/src/agent/types.rs)
- [agent/api.rs](file://codex-rs/core/src/agent/api.rs)
- [agent/control.rs](file://codex-rs/core/src/agent/control.rs)
- [agent/turn_metrics.rs](file://codex-rs/core/src/agent/turn_metrics.rs)
- [turn-milestones/lib.rs](file://codex-rs/turn-milestones/src/lib.rs)
- [turn-milestones/Cargo.toml](file://codex-rs/turn-milestones/Cargo.toml)
- [turn-milestones/BUILD.bazel](file://codex-rs/turn-milestones/BUILD.bazel)
- [turn-milestones/milestones_tests.rs](file://codex-rs/turn-milestones/src/milestones_tests.rs)
- [core/turn_timing/milestones.rs](file://codex-rs/core/src/turn_timing/milestones.rs)
- [core/turn_timing.rs](file://codex-rs/core/src/turn_timing.rs)
- [core/tasks/mod.rs](file://codex-rs/core/src/tasks/mod.rs)
- [context/realtime_delegation.rs](file://codex-rs/core/src/context/realtime_delegation.rs)
- [realtime_history/handoff.rs](file://codex-rs/core/src/realtime_history/handoff.rs)
- [guardian/attached_review.rs](file://codex-rs/core/src/guardian/attached_review.rs)
- [config/lib.rs](file://codex-rs/config/src/lib.rs)
- [protocol/src/protocol.rs](file://codex-rs/protocol/src/protocol.rs)
- [protocol/src/turn_input.rs](file://codex-rs/protocol/src/turn_input.rs)
- [app-server/request_processors/turn_processor.rs](file://codex-rs/app-server/src/request_processors/turn_processor.rs)
- [app-server/request_processors/daemon_snapshot.rs](file://codex-rs/app-server/src/request_processors/daemon_snapshot.rs)
- [app-server/request_processors/daemon_continuation.rs](file://codex-rs/app-server/src/request_processors/daemon_continuation.rs)
- [app-server/tests/suite/v2/daemon_update_recovery.rs](file://codex-rs/app-server/tests/suite/v2/daemon_update_recovery.rs)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [Turn 关键里程碑跟踪](#turn-关键里程碑跟踪)
7. [依赖关系分析](#依赖关系分析)
8. [性能与容量特性](#性能与容量特性)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)
11. [附录：配置参考](#附录配置参考)

## 引言
本文围绕 Codex Core 中的 Agent 生命周期管理进行系统性说明。重点覆盖以下方面：
- Agent 的创建、恢复、启动、运行和销毁流程；
- 子代理回合追踪，包括首次/后续/恢复回合及结束状态的遥测标记；
- Turn 关键里程碑观测 API（`codex-turn-milestones`），包括候选匹配、一次性抢占所有权与安全投递；
- 实时会话委托能力：从转录封送、传递到确认落盘的完整链路；
- AgentConfig 的关键配置维度，包括模型选择、权限、网络策略、沙箱等；
- Agent 状态转换机制，从初始化到活跃再到终止；
- Agent 与宿主环境的交互模式，包括消息传递、事件订阅、资源管理与驻留淘汰；
- 多 Agent 架构下的父子关系、资源共享和通信协议；
- Guardian 附属审查在请求审批时的上下文准备与调用；
- 生命周期钩子与扩展点，以及最佳实践建议；
- 守护进程恢复期间未完成 Turn 的中断记录，以及 Turn 开始、完成与中止事件携带的可选 `client_turn_id` 回溯字段。

本说明以 `codex-rs/core/src/agent` 为核心，结合新增的独立里程碑 crate `codex-rs/turn-milestones`、实时会话委托与附属审查的数据结构，同时保留对现有状态机、线程调度、驻留机制、配置系统和应用服务端恢复语义的说明。

## 项目结构
Agent 子系统位于 `codex-rs/core/src/agent`，并与其他核心模块协作：
- `mod.rs` 暴露公共子模块和导出项；
- `types.rs` 定义跨控制器共享的数据结构和枚举；
- `api.rs` 定义统一的 `AgentControl` 接口契约；
- `control.rs` 提供会话级本地控制器句柄 `LocalAgentControl`；
- `control/*` 子模块负责运行时、派生、投递、驻留、预算、中断等具体能力；
- `turn_metrics.rs` 记录原生子线程的首次、后续、恢复回合及其终态事件；
- `host/*` 面向外部 Host 侧的代理接入能力；
- `status.rs` 将底层事件映射为 Agent 状态；
- 配套通信基础设施在 `core/src/agent_communication.rs`。

本轮新增并纳入文档范围的里程碑观测体系由两个层次构成：
- `codex-rs/turn-milestones`：提供与 turn 执行路径解耦的里程碑注册、Watch 抢占与观察器投递；
- `core/src/turn_timing/milestones.rs`：在 turn 时序锁之上做候选捕获、采样文本关联和 `MilestoneObservation<TurnCriticalPath>` 构建。

除 Agent 本身外，本次新增文档能力还涉及：
- `context/realtime_delegation.rs`：封装实时委托的结构化用户片段、转义、截断与来源标注；
- `realtime_history/handoff.rs`：维护实时历史状态、话术封送、保留帧、预留/确认与回退；
- `guardian/attached_review.rs`：保存附属审查器准备结果、授权修订、预评估和最终裁决调用；
- `protocol/src/turn_input.rs` 中的 `TurnStartOptions.client_turn_id` 与 `TurnAttribution.client_turn_id`，作为可被持久化和恢复的客户端指定 turn ID；
- `protocol/src/protocol.rs` 中 `TurnCompleteEvent`、`TurnStartedEvent` 与 `TurnAbortedEvent` 上的可选 `client_turn_id` 字段，使 Turn 生命周期事件能够反向关联调用方传入的 ID，且旧格式仍可反序列化；
- `app-server/request_processors/turn_processor.rs`、`daemon_snapshot.rs`、`daemon_continuation.rs` 与相关测试，共同实现“关闭未完成 Turn 时写入 `TurnAbortedEvent.client_turn_id`”以及“从恢复快照重新提交 turn”的闭环。

```mermaid
graph TB
    subgraph "Agent 生命周期"
        AM["agent/mod.rs"]
        AT["agent/types.rs"]
        AA["agent/api.rs"]
        AC["agent/control.rs"]
        TMR["agent/turn_metrics.rs"]
        CSPAWN["agent/control/spawn.rs"]
        CRUNTIME["agent/control/runtime.rs"]
        CRESIDENCY["agent/control/residency.rs"]
        CDL["agent/control/delivery.rs"]
        COMM["agent_communication.rs"]
    end

    subgraph "Turn 关键里程碑"
        TMCRATE["turn-milestones<br/>codex_turn_milestones"]
        COREMS["core/turn_timing/milestones.rs"]
    end

    subgraph "实时会话委托"
        RTDEL["context/realtime_delegation.rs"]
        RTHANDOFF["realtime_history/handoff.rs"]
    end

    subgraph "审查与审批"
        ATTACHED["guardian/attached_review.rs"]
    end

    subgraph "协议与恢复"
        PTURNPROT["protocol/src/protocol.rs"]
        PTURNINPUT["protocol/src/turn_input.rs"]
        DSPROT["request_processors/daemon_snapshot.rs"]
        DCORRECT["request_processors/daemon_continuation.rs"]
        TURNPROC["request_processors/turn_processor.rs"]
    end

    CFG["config/lib.rs<br/>配置类型与能力开关"]

    AM --> AT
    AM --> AA
    AM --> AC
    AM --> TMR
    AC --> CSPAWN
    AC --> CRUNTIME
    AC --> CRESIDENCY
    AC --> CDL
    AC --> COMM
    AC --> RTDEL
    AC --> RTHANDOFF
    AC --> COREMS
    COREMS --> TMCRATE
    COREMS --> COREMS
    ATTACHED --> AC
    CSPAWN --> CFG
    CRUNTIME --> CFG
    PTURNINPUT --> PTURNPROT
    TURNPROC --> PTURNPROT
    TURNPROC --> PTURNINPUT
    DSPROT --> PTURNPROT
    DCORRECT --> PTURNPROT
```

**图表来源**  
- [agent/mod.rs:1-16](file://codex-rs/core/src/agent/mod.rs#L1-L16)
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)
- [turn-milestones/lib.rs:1-173](file://codex-rs/turn-milestones/src/lib.rs#L1-L173)
- [core/turn_timing/milestones.rs:1-279](file://codex-rs/core/src/turn_timing/milestones.rs#L1-L279)
- [context/realtime_delegation.rs:1-191](file://codex-rs/core/src/context/realtime_delegation.rs#L1-L191)
- [realtime_history/handoff.rs:1-543](file://codex-rs/core/src/realtime_history/handoff.rs#L1-L543)
- [guardian/attached_review.rs:1-238](file://codex-rs/core/src/guardian/attached_review.rs#L1-L238)
- [agent/control.rs:1-200](file://codex-rs/core/src/agent/control.rs#L1-L200)
- [protocol/src/protocol.rs:2496-2505](file://codex-rs/protocol/src/protocol.rs#L2496-L2505)
- [protocol/src/protocol.rs:2531-2539](file://codex-rs/protocol/src/protocol.rs#L2531-L2539)
- [protocol/src/protocol.rs:4777-4785](file://codex-rs/protocol/src/protocol.rs#L4777-L4785)
- [protocol/src/turn_input.rs:147-170](file://codex-rs/protocol/src/turn_input.rs#L147-L170)
- [app-server/request_processors/daemon_snapshot.rs:1-57](file://codex-rs/app-server/src/request_processors/daemon_snapshot.rs#L1-L57)
- [app-server/request_processors/daemon_continuation.rs:1-145](file://codex-rs/app-server/src/request_processors/daemon_continuation.rs#L1-L145)

**章节来源**  
- [agent/mod.rs:1-16](file://codex-rs/core/src/agent/mod.rs#L1-L16)

## 核心组件
本节聚焦 Agent 生命周期相关的最关键抽象，并补充本次新增的里程碑观测、追踪、委托、附属审查以及 Turn 事件中的可选 `client_turn_id` 溯源字段。

| 组件 | 职责 | 关键行为 |
|---|---|---|
| `AgentMetadata` / `LiveAgent` | 描述 Agent 的身份、路径、角色、当前状态 | 注册后拥有 `ThreadId`，未加载时仍保留元数据 |
| `SpawnAgentOptions` | 控制子 Agent 派生时的上下文继承 | 支持父线程/轮次 ID、环境快照、插件禁用列表、多 Agent 使用提示等 |
| `AgentControl` | 统一 Agent 操作接口 | 解析目标、派生子 Agent、发送输入或消息、取邮箱、观察邮箱、中断、列举、容量检查、用量上报、完成回调等 |
| `LocalAgentControl` | 本地 Agent 树控制器 | 持有 `LocalAgentRuntime`，封装会话级生命周期管理 |
| `LocalAgentRuntime` | 本地运行时共享状态 | 注册表、邮箱、驻留、执行限制器、关闭令牌、服务层级、Rollout 预算等 |
| `V2Residency` | V2 多 Agent 驻留与淘汰 | 维护常驻工作集，按 LRU 风格触达并尝试淘汰空闲线程 |
| `AgentMessage` / `MessageDeliveryMode` | 区分明文/加密消息及投递模式 | QueueOnly 不唤醒工作，TriggerTurn 可触发新轮次 |
| `PendingAgentMessage` / `MessageDelivery` | 持久化的待投递消息及其发布/消费生命周期 | 通过观察者回调记录消息生命周期 |
| `SubagentTurnTracker`（内部） | 跟踪原生 spawn 子线程的回合 | 区分初始、后续、恢复回合；仅在一次有效尝试中记录最多一个结束状态 |
| `TurnMilestoneWatches<T>` | 将一个注册分配给首个绑定它的 turn | 每个注册只能被 `take()` 一次，转为 `ActiveMilestoneWatches<T>` |
| `MilestoneWatches` | 注册 assistant_text 与 direct_apps_tool_start 观测 | 每项可选项各自绑定一个 `Watch<P>` |
| `AssistantTextCandidate` | Assistant 输出候选 | `text`、可选 `response_id`、稳定 `item_id` |
| `DirectAppsToolStart` | 直接应用工具调用的资源 URI 判定 | 快速、无副作用的匹配 |
| `MilestoneSourceId` | 带 source ID 的里程碑来源 | `AssistantText{response_id, item_id}` / `DirectToolStart{call_id, resource_uri, response_attempt_id}` |
| `MilestoneObservation<T>` | 携带 cutoff、elapsed 与 critical_path 的观察结果 | 在时序锁外同步交给 observer |
| `AssistantText` / `Watch<AssistantText>` | assistant 文本题材 Watch | `matches(candidate)` + 抢占式 `try_claim()` |
| `Watch<DirectAppsToolStart>` | 工具起始 Watch | `matches(resource_uri)` + 抢占式 `try_claim()` |
| `RealtimeDelegation` | 封装实时会话委托的用户片段 | 固定字节上限、转录转义、区间来源过滤、XML 序列化字段 |
| `RealtimeHistoryState` / `PreparedRealtimeInput` | 维护实时历史状态与已准备的委托输入 | 恢复会话、封送话术、分配源事件、预留与确认 handoff |
| `AttachedApproval` | 保存附属审查的准备结果与第一次授权 | 延迟预评估、重新保留、构建审阅轮次并最终执行裁决 |
| `TurnStartOptions` | 新生成 turn 的行为选项 | 包含 `client_turn_id`、`turn_trigger`、`final_output_json_schema`、`service_tier`、`parent_turn_id`、`initiating_agent_path`、`root_turn_id` 等 |
| `TurnAttribution` | 跨恢复、睡眠与 model-context 压缩保持的归属信息 | 携带 `turn_id`、可选 `client_turn_id`、`turn_trigger`、`parent_turn_id`、`initiating_agent_path`、`root_turn_id` |
| `TurnCompleteEvent` / `TurnStartedEvent` / `TurnAbortedEvent` | 描述 turn 结束、开始、中止的外层事件 | 均含可选 `client_turn_id`，旧事件缺失该字段仍可反序列化 |
| `InterruptedTurn` | 守护进程恢复快照中的未完成 turn | 携带 `turn_id`、`client_turn_id`、`output_schema`、`service_tier`、`cyber_access_program`、`local_environment` |

**章节来源**  
- [agent/types.rs:1-91](file://codex-rs/core/src/agent/types.rs#L1-L91)
- [agent/api.rs:1-200](file://codex-rs/core/src/agent/api.rs#L1-L200)
- [agent/control.rs:1-200](file://codex-rs/core/src/agent/control.rs#L1-L200)
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)
- [turn-milestones/lib.rs:1-173](file://codex-rs/turn-milestones/src/lib.rs#L1-L173)
- [core/turn_timing/milestones.rs:1-279](file://codex-rs/core/src/turn_timing/milestones.rs#L1-L279)
- [context/realtime_delegation.rs:1-191](file://codex-rs/core/src/context/realtime_delegation.rs#L1-L191)
- [realtime_history/handoff.rs:1-543](file://codex-rs/core/src/realtime_history/handoff.rs#L1-L543)
- [guardian/attached_review.rs:1-238](file://codex-rs/core/src/guardian/attached_review.rs#L1-L238)
- [protocol/src/turn_input.rs:147-170](file://codex-rs/protocol/src/turn_input.rs#L147-L170)
- [protocol/src/turn_input.rs:285-320](file://codex-rs/protocol/src/turn_input.rs#L285-L320)
- [protocol/src/protocol.rs:2496-2505](file://codex-rs/protocol/src/protocol.rs#L2496-L2505)
- [protocol/src/protocol.rs:2531-2539](file://codex-rs/protocol/src/protocol.rs#L2531-L2539)
- [protocol/src/protocol.rs:4777-4785](file://codex-rs/protocol/src/protocol.rs#L4777-L4785)

## 架构总览
Agent 的生命周期由三层协作驱动，本轮更新进一步引入子代理回合遥测、Turn 关键里程碑观测、实时会话委托、附属审查，以及 Turn 事件与恢复流程中的 `client_turn_id` 溯源增强：
1. 调用方通过 `AgentControl` 发起派生、恢复或消息；
2. `LocalAgentControl` 与 `LocalAgentRuntime` 准备父子关系、历史、工具、权限、执行策略、实时历史、附属审查与 Milestone 注册；
3. 子 Agent 创建过程中，`turn_metrics` 记录 native spawn 线程的回合开始与结束；
4. Turn 阶段通过 `bind_milestone_watches` 把注册转移至当前 turn，随后由 `track_sampled_text`、`match_published_assistant_text`、工具派发等路径调用匹配逻辑；
5. 真实输入经 `RealtimeHistoryState` 封送为委托文本，再通过 `FinishedRealtimeInput` 或手递过程写入历史；
6. 需要批准的操作由 `AttachedApproval` 准备 reviewer、授权修订与评审轮次；
7. 调用方提交的 `TurnStartOptions.client_turn_id` 会进入 `TurnAttribution.client_turn_id`，并在 `TurnCompleteEvent`、`TurnStartedEvent`、`TurnAbortedEvent` 上作为可选字段返回；
8. 守护进程恢复期间，若存在未完成 turn，会通过 `daemon_snapshot` 持久化快照，并通过 `daemon_continuation` 追加 `TurnAbortedEvent(client_turn_id)` 以关闭旧 turn，再启动恢复 continuation。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Control as "LocalAgentControl"
    participant Runtime as "LocalAgentRuntime"
    participant Manager as "ThreadManagerState"
    participant Thread as "CodexThread"
    participant Registry as "AgentRegistry"
    participant Residency as "V2Residency"
    participant Telemetry as "SubagentTurnStatus"
    participant Milestones as "TurnMilestoneWatches"
    participant TurnTiming as "TurnTimingState"
    participant History as "RealtimeHistoryState"
    participant Review as "AttachedApproval"
    participant DaemonSnapshot as "DaemonSnapshot"
    participant DaemonContinuation as "DaemonContinuation"
    participant Protocol as "TurnComplete/TurnAborted"

    Caller->>Control: "spawn/send/ensure_v2_agent_loaded"
    Control->>Runtime: "admit_start()"
    Runtime-->>Control: "AgentTreeMembership"
    Control->>Manager: "spawn_child_thread(...) / get_thread(...)"
    Manager-->>Control: "新线程或已存在线程"
    Control->>Registry: "reserve_spawn_slot() / commit(...)"
    alt V2 且使用驻留
        Control->>Residency: "reserve_slot()"
        Residency-->>Control: "V2ResidencySlot"
    end
    Note over Telemetry: "subagent 首次/后续/恢复回合与结束状态"
    Telemetry-->>Control: "Started/Completed/Failed/Interrupted/Suspended"
    Control->>Milestones: "注册 TurnMilestoneWatches"
    Milestones-->>TurnTiming: "首次 take() 得到 ActiveMilestoneWatches"
    Note over Milestones,TurnTiming: "cutoff/elapsed/critical_path 在观测阶段构造"
    History->>Control: "prepare_handoff()/prepare_carryover()"
    Control-->>Caller: "返回 LiveAgent / PreparedRealtimeInput / DeliveryReceipt"
    Review->>Control: "attempt(prepare_verdict_turn)"
    Control-->>Caller: "GuardianReviewOutcome"
    Note over Control,Residency: "可选地记录遥测与通知"
    DaemonSnapshot->>Thread: "list_thread_ids / interrupted_turn()"
    Thread-->>DaemonSnapshot: "thread + InterruptedTurn"
    DaemonSnapshot-->>DaemonContinuation: "saved(InterruptedTurn)"
    DaemonContinuation->>Thread: "append_rollout_items(TurnAborted(client_turn_id))"
    DaemonContinuation->>Thread: "continue_turn_if_idle(request)"
    Thread-->>Protocol: "TurnComplete/TurnAborted 携带 client_turn_id"
```

**图表来源**  
- [agent/control.rs:1-200](file://codex-rs/core/src/agent/control.rs#L1-L200)
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)
- [turn-milestones/lib.rs:84-173](file://codex-rs/turn-milestones/src/lib.rs#L84-L173)
- [core/turn_timing/milestones.rs:37-100](file://codex-rs/core/src/turn_timing/milestones.rs#L37-L100)
- [realtime_history/handoff.rs:100-543](file://codex-rs/core/src/realtime_history/handoff.rs#L100-L543)
- [guardian/attached_review.rs:1-238](file://codex-rs/core/src/guardian/attached_review.rs#L1-L238)
- [app-server/request_processors/daemon_snapshot.rs:1-57](file://codex-rs/app-server/src/request_processors/daemon_snapshot.rs#L1-L57)
- [app-server/request_processors/daemon_continuation.rs:1-145](file://codex-rs/app-server/src/request_processors/daemon_continuation.rs#L1-L145)
- [protocol/src/protocol.rs:2496-2505](file://codex-rs/protocol/src/protocol.rs#L2496-L2505)
- [protocol/src/protocol.rs:2531-2539](file://codex-rs/protocol/src/protocol.rs#L2531-L2539)
- [protocol/src/protocol.rs:4777-4785](file://codex-rs/protocol/src/protocol.rs#L4777-L4785)

## 详细组件分析

### Agent 创建与启动流程
Agent 的创建入口集中在 `LocalAgentControl::spawn_agent_internal`。其核心步骤如下：
- 进入运行时准入检查，获取 `AgentTreeMembership`；
- 确定多 Agent 版本（V1/V2）、是否启用 V2 驻留、最大线程数；
- 准备父子 SessionSource、Agent 元数据、继承的环境和执行策略；
- 若 fork 模式，准备初始历史；否则继承父线程历史模式与动态工具；
- 生成并预留子线程 ID，写入 spawn edge；
- 调用 `ThreadManagerState::spawn_child_thread` 创建线程；
- 向子线程提交初始输入或跨 Agent 通信；
- 提交注册配额、提交驻留槽位；
- 通知线程创建，必要时启动完成观察器；
- 返回 `LiveAgent` 和最终配置快照。

```mermaid
flowchart TD
    Start(["开始"]) --> Admit["准入检查<br/>获取成员资格"]
    Admit --> ResolveVersion["确定多 Agent 版本<br/>V1/V2"]
    ResolveVersion --> PrepareMeta["准备父子关系<br/>Agent 元数据"]
    PrepareMeta --> History{"是否 Fork 历史？"}
    History -->|是| BuildFork["构建 Fork 历史"]
    History -->|否| InheritTools["继承动态工具与历史模式"]
    BuildFork --> CreateId["生成并预留子线程 ID"]
    InheritTools --> CreateId
    CreateId --> PersistEdge["写入 spawn 边"]
    PersistEdge --> SpawnThread["创建子线程"]
    SpawnThread --> SubmitInput["提交初始输入或通信"]
    SubmitInput --> CommitReservation["提交注册配额"]
    CommitReservation --> CommitResidency["提交 V2 驻留槽位"]
    CommitResidency --> Notify["通知线程创建"]
    Notify --> Return(["返回 LiveAgent"])
```

**图表来源**  
- [agent/control/spawn.rs:600-972](file://codex-rs/core/src/agent/control/spawn.rs#L600-L972)

**章节来源**  
- [agent/control/spawn.rs:600-972](file://codex-rs/core/src/agent/control/spawn.rs#L600-L972)

### Agent 恢复与加载
对于 V2 Agent，系统支持“冷启动恢复”和“热驻留”两种模式：
- `ensure_v2_agent_loaded` 会校验父线程所有权、读取存储线程、恢复历史、应用角色与权限、合并环境绑定；
- 如果目标线程已在内存中且满足驻留条件，则直接 pin 住其 residency；
- 如果线程被卸载但仍在注册表中，则重建其配置、权限和网络策略，并从存储中恢复会话；
- 恢复成功后，允许后续消息投递而不必重新完整加载。

```mermaid
flowchart TD
    Enter(["ensure_v2_agent_loaded"]) --> CheckParent["校验父线程所有权"]
    CheckParent --> LoadThread["读取存储线程"]
    LoadThread --> ValidateHistory["校验多 Agent 版本与历史"]
    ValidateHistory --> ApplyRole["应用角色与权限"]
    ApplyRole --> MergeEnv["合并环境与权限边界"]
    MergeEnv --> IsLoaded{"是否已加载？"}
    IsLoaded -->|是| PinResidency["Pin 驻留保护"]
    IsLoaded -->|否| Rebuild["重建配置并恢复会话"]
    Rebuild --> Ready(["可用"])
    PinResidency --> Ready
```

**图表来源**  
- [agent/control/spawn.rs:237-600](file://codex-rs/core/src/agent/control/spawn.rs#L237-L600)

**章节来源**  
- [agent/control/spawn.rs:237-600](file://codex-rs/core/src/agent/control/spawn.rs#L237-L600)

### 子代理回合追踪与遥测
`agent/turn_metrics.rs` 用于记录原生 spawn 子线程的回合生命周期。该模块不替代主循环状态机，而是在扩展数据中对已识别的子线程 turn 附加结构化遥测标记。

关键点：
- `register_thread` 仅在 `SessionSource::SubAgent(SubAgentSource::ThreadSpawn{..})` 且通过 `InitialHistory` 携带信息时才注册 `SpawnedThread`；
- `New` 表示尚未看到该子线程的第一个 turn；`Resumed` 表示恢复历史中包含该线程；
- `record_start` 把首次 turn 标记为 `"initial"`，后续普通 turn 标记为 `"follow_up"`，恢复线程上的 attempt 标记为 `"resumed_thread"`，并把对应 `kind` 写入 `ActiveSubagentTurn`；
- 终端事件只处理 `TurnComplete` 和 `TurnAborted`，分别映射为 `Completed`、`Failed`、`Interrupted`；
- `record_suspension` 显式记录 `Suspended` 状态；
- `record_end` 移除 `ActiveSubagentTurn`，确保每次有效尝试最多记录一个结束状态，避免 suspension 后再 shutdown 导致重复计数。

```mermaid
stateDiagram-v2
    [*] --> 已注册
    已注册 --> 首个回合等待 : "InitialHistory::New/Cleared/Forked"
    已注册 --> 已恢复 : "InitialHistory::Resumed"
    首个回合等待 --> 初始 : "record_start()"
    首个回合等待 --> 后续 : "record_start()"
    已恢复 --> 恢复 : "record_start()"
    初始 --> 已结束
    后续 --> 已结束
    恢复 --> 已结束
    已结束 --> [*]
```

**图表来源**  
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)

**章节来源**  
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)

### 实时会话委托与历史交接
实时会话委托能力在两个层面协作：
- `context/realtime_delegation.rs` 构造带有 XML 标记、来源片段、转义和截断规则的统一用户片段；
- `realtime_history/handoff.rs` 维护 `RealtimeHistoryState`，负责封送可用转录、分配源事件、预留 handoff、确认投递以及与 Rollout 历史的对接。

#### 实时委托数据结构
`RealtimeDelegation` 的核心输出是 `ContentItemKind("realtime_conversation.delegation")`，并通过 `<realtime_delegation>` 包裹 `<input>` 与可选的 `<transcript_delta>`。它有两种来源：
- `RealtimeDelegationSource::Handoff`：来自手递请求；
- `RealtimeDelegationSource::TranscriptTailFlush`：来自尾部冲刷。

重要约束：
- 字段长度限制为 `FIELD_BYTES = 4 KiB`；超过时使用 “…” 标记保留开始或结尾部分；
- 转义使用安全的 XML 实体替换；
- 来源范围通过保留 `id` 的区间与输入原文匹配来过滤，使不可见转录不会误入“接受来源”列表。

```mermaid
flowchart TD
    Events["实时转录条目"] --> Escape["XML 转义<br/>&lt; &gt; &amp;"]
    Escape --> Range["保留开始/结尾范围"]
    Range --> Delegate["RealtimeDelegation"]
    Delegate --> Fields["<input> + <transcript_delta>"]
    Fields --> Types["ContentItemKind: realtime_conversation.delegation"]
```

**图表来源**  
- [context/realtime_delegation.rs:1-191](file://codex-rs/core/src/context/realtime_delegation.rs#L1-L191)

#### 手递准备与确认
`RealtimeHistoryState` 的职责不止是缓存转录；它还需要保证实时会话中的语音帧顺序、未消费帧隔离、手递输入与 Turn 的唯一绑定。

主要流程：
1. `recover_session`：恢复会话 ID、观察时间戳、committed handoff ID、pending transcript 与 recover frame id；
2. `remember_transcript`：追加新 Frame，并在 `preserve_transcript=false` 时按 `PENDING_TRANSCRIPT_BYTES=64 KiB` 裁剪旧帧；
3. `seal_available_transcripts`：合并未完成 V3 utterance 的帧，排除已由其它 handoff 保留的事件；
4. `prepare_handoff`：用 `RealtimeDelegation::from_events` 构建 input 与 sources，产出 `PreparedRealtimeInput`；
5. `prepare_carryover`：当会话结束时，用 instruction 构造会话尾 flush；
6. `reserve_handoff` + `bind_handoff_to_turn`：在队列前预留输入，并把输入绑到一个确定的 turn ID；
7. `finish_handoff`：成功确认后消费 transcript、frame 和 session-to-BEM mapping，并把 `handoff_id` 加入 committed 集合；
8. `reject_handoff`：拒绝时清理 reserved 状态，不确定结果则保留候选以避免丢失证据。

```mermaid
flowchart TD
    Incoming["传入 RealtimeItem / TranscriptEntry"] --> Recover["recover_session()"]
    Recover --> Remember["remember_transcript()"]
    Remember --> Seal["seal_available_transcripts()"]
    Seal --> Handoff["prepare_handoff() / prepare_carryover()"]
    Handoff --> Reserve["reserve_handoff()"]
    Reserve --> Bind["bind_handoff_to_turn()"]
    Bind --> Finish["finish_handoff()"]
    Reserve --> Reject["reject_handoff()"]
```

**图表来源**  
- [realtime_history/handoff.rs:100-543](file://codex-rs/core/src/realtime_history/handoff.rs#L100-L543)
- [context/realtime_delegation.rs:40-191](file://codex-rs/core/src/context/realtime_delegation.rs#L40-L191)

**章节来源**  
- [context/realtime_delegation.rs:1-191](file://codex-rs/core/src/context/realtime_delegation.rs#L1-L191)
- [realtime_history/handoff.rs:1-543](file://codex-rs/core/src/realtime_history/handoff.rs#L1-L543)

### Guardian 附属审查准备
`guardian/attached_review.rs` 实现每个动作的一次附属审查器准备对象。它的主要目的是：
- 第一次 `prepare` 时保存 BoundReviewer、会话配置和第一次 `(authorization, prepared_assessment)`；
- `attempt` 在需要时复用第一次预评估，否则重新 reserve；
- 在取消令牌和 `ReviewDeadline` 下准备验证轮次；
- 通过 `build_guardian_planned_action`、权限计算、`ComposedContext::for_pending_action` 构建评审上下文；
- 使用 `review_turn` 包装 `PreparedVerdictTurn`；
- 如果是 TrunkReused，则确保 follow-up reminder；
- 最后通过 `runtime.run_sync_verdict` 执行最终裁决，并处理超时、撤销、中止和回收暂定拒绝等边缘情况。

```mermaid
flowchart TD
    Start(["AttachedApproval::prepare"]) --> First["保存第一次 authorization 与 reservation"]
    First --> Attempt["attempt()"]
    Attempt --> MaybeReserve{"是否有第一次 reservation？"}
    MaybeReserve -->|有| UseFirst["复用第一次 prepared_assessment"]
    MaybeReserve -->|无| Reserve["重新 reserve 审核器"]
    UseFirst --> Build["构建评审请求/权限/上下文"]
    Reserve --> Build
    Build --> Verdict["run_sync_verdict(...)"]
    Verdict --> Outcome(["返回 GuardianReviewOutcome"])
```

**图表来源**  
- [guardian/attached_review.rs:1-238](file://codex-rs/core/src/guardian/attached_review.rs#L1-L238)

**章节来源**  
- [guardian/attached_review.rs:1-238](file://codex-rs/core/src/guardian/attached_review.rs#L1-L238)

### Agent 运行与消息传递
Agent 的运行由线程内的 turn 循环驱动，外部通过两类方式与 Agent 交互：
- 用户输入：`send_input` 启动或引导一个 turn；
- 跨 Agent 通信：`send_inter_agent_communication` 投递 `InterAgentCommunication`，可选择仅排队或触发新任务。

消息投递的关键约束：
- `MessageDeliveryMode::QueueOnly` 不会启动 idle Agent；
- `MessageDeliveryMode::TriggerTurn` 可以触发新轮次，但禁止 follow-up 消息直接指向根 Agent；
- 加密消息与普通消息在投递前会被转换为协议对象；
- 投递生命周期通过 `MessageDelivery` 和观察者回调记录发送与消费。

```mermaid
sequenceDiagram
    participant Sender as "发送方"
    participant Control as "LocalAgentControl"
    participant Mailbox as "邮箱"
    participant Receiver as "接收方线程"
    participant Observer as "消息生命周期观察者"

    Sender->>Control: "send(Message, mode)"
    Control->>Control: "校验目标与模式"
    alt 仅排队
        Control->>Mailbox: "入队 PendingAgentMessage"
        Mailbox-->>Observer: "on_publish"
    else 触发任务
        Control->>Receiver: "确保容量并提交通信"
        Receiver-->>Observer: "on_consumed"
    end
```

**图表来源**  
- [agent/control/delivery.rs:1-45](file://codex-rs/core/src/agent/control/delivery.rs#L1-L45)
- [agent_communication.rs:1-189](file://codex-rs/core/src/agent_communication.rs#L1-L189)
- [agent/api.rs:1-200](file://codex-rs/core/src/agent/api.rs#L1-L200)

**章节来源**  
- [agent/control/delivery.rs:1-45](file://codex-rs/core/src/agent/control/delivery.rs#L1-L45)
- [agent_communication.rs:1-189](file://codex-rs/core/src/agent_communication.rs#L1-L189)
- [agent/api.rs:1-200](file://codex-rs/core/src/agent/api.rs#L1-L200)

### Turn 事件与 `client_turn_id` 溯源
Turn 生命周期的三个顶层事件都增加了可选的 `client_turn_id` 字段：
- `TurnStartedEvent.client_turn_id`；
- `TurnCompleteEvent.client_turn_id`；
- `TurnAbortedEvent.client_turn_id`。

该字段的值来自调用方通过 `TurnStartOptions.client_turn_id` 提交的 opaque 客户端 ID。它会被记录进 `TurnAttribution.client_turn_id`，从而在恢复、sleep 与 model-context 压缩后仍然可追溯；恢复完成后，Turn 结束事件中也会回填该值。

协议设计保留了向前兼容约定：
- 字段均为 `Option<String>`；
- JSON 序列时跳过 `None`；
- 反序列化失败时允许旧事件缺少该字段，测试覆盖了不带 `client_turn_id` 的 `TurnComplete` 与 `TurnAborted` 仍能正确解析。

```mermaid
flowchart TD
    StartOptions["TurnStartOptions<br/>.client_turn_id"] --> Attribution["TurnAttribution<br/>.client_turn_id"]
    Attribution --> EventStart["TurnStartedEvent<br/>.client_turn_id"]
    Attribution --> EventComplete["TurnCompleteEvent<br/>.client_turn_id"]
    Attribution --> EventAborted["TurnAbortedEvent<br/>.client_turn_id"]
    EventComplete --> ReverseLink["调用方可根据 client_turn_id 关联历史事件"]
    EventAborted --> ReverseLink
```

**图表来源**  
- [protocol/src/turn_input.rs:147-170](file://codex-rs/protocol/src/turn_input.rs#L147-L170)
- [protocol/src/turn_input.rs:285-320](file://codex-rs/protocol/src/turn_input.rs#L285-L320)
- [protocol/src/protocol.rs:2496-2505](file://codex-rs/protocol/src/protocol.rs#L2496-L2505)
- [protocol/src/protocol.rs:2531-2539](file://codex-rs/protocol/src/protocol.rs#L2531-L2539)
- [protocol/src/protocol.rs:4777-4785](file://codex-rs/protocol/src/protocol.rs#L4777-L4785)

### 守护进程恢复期间的未完成 Turn 处理
守护进程恢复流程通过两个文件协作：
- `daemon_snapshot`：遍历管理器中的线程，跳过待卸载线程，筛选非 ephemeral、无 parent、且不属于非根 Agent 的线程；对每个线程先尝试持久化，再收集 `interrupted_turn()` 提供的 `(turn_id, options, environment)`；
- `daemon_continuation`：恢复后的第一步是先检查 rollout history，找到最近的 `TurnStarted` 且与 `saved.turn_id` 一致，并确保其后没有出现同 turn 的 `TurnComplete` 或 `TurnAborted`；之后用 previous context 恢复 permission profile 和 local executor 选择，再以 daemon recovery 身份重新提交 continuation。

关键行为：
1. 快照阶段从 `options.client_turn_id` 取出 `client_turn_id`，放入 `InterruptedTurn.client_turn_id`；
2. 恢复阶段先 `append_rollout_items` 追加 `TurnAborted { root_turn_id: None, turn_id: Some(saved.turn_id), client_turn_id: saved.client_turn_id, reason: TurnAbortReason::Interrupted }`；
3. 只有历史与 policy 完全匹配、且环境选择为本地环境时才真正 `continue_turn_if_idle`；
4. 提交成功后对外广播 “Resuming interrupted work”，失败或不符合条件时静默降级；
5. 测试验证了正常重启、强制退出时 active turn 优先完成、recovered thread 再次 resume 时不会重复提交已完成/已中止 turn 的边界场景。

```mermaid
flowchart TD
    List["列出所有线程"] --> Filter["跳过 pending_unloads<br/>过滤 non-root、non-ephemeral"]
    Filter --> Persist["persist_thread(Standard)"]
    Persist --> SaveSnapshot{"interrupted_turn()<br/>是否返回 (turn_id, options, env)？"}
    SaveSnapshot -->|是| AddInterrupted["写入 snapshot.interrupted<br/>携带 client_turn_id/output_schema/service_tier/local_environment"]
    SaveSnapshot -->|否| ContinueList["继续下一个线程"]
    AddInterrupted --> Next(["返回 RecoverySnapshot"])
    ContinueList --> Next
```

**图表来源**  
- [app-server/request_processors/daemon_snapshot.rs:1-57](file://codex-rs/app-server/src/request_processors/daemon_snapshot.rs#L1-L57)
- [app-server/request_processors/daemon_continuation.rs:1-145](file://codex-rs/app-server/src/request_processors/daemon_continuation.rs#L1-L145)
- [app-server/tests/suite/v2/daemon_update_recovery.rs:1-200](file://codex-rs/app-server/tests/suite/v2/daemon_update_recovery.rs#L1-L200)

**章节来源**  
- [app-server/request_processors/daemon_snapshot.rs:1-57](file://codex-rs/app-server/src/request_processors/daemon_snapshot.rs#L1-L57)
- [app-server/request_processors/daemon_continuation.rs:1-145](file://codex-rs/app-server/src/request_processors/daemon_continuation.rs#L1-L145)
- [app-server/tests/suite/v2/daemon_update_recovery.rs:1-200](file://codex-rs/app-server/tests/suite/v2/daemon_update_recovery.rs#L1-L200)

### Agent 状态转换
Agent 的状态由底层事件推导，主要状态包括：
- 初始化中；
- 运行中；
- 已完成；
- 错误；
- 已中断；
- 已关闭。

```mermaid
stateDiagram-v2
    [*] --> 初始化中
    初始化中 --> 运行中 : "TurnStarted"
    运行中 --> 已完成 : "TurnComplete(无错误)"
    运行中 --> 错误 : "TurnComplete(有错误)"
    运行中 --> 已中断 : "TurnAborted(中断/预算不足)"
    运行中 --> 错误 : "Error"
    运行中 --> 已关闭 : "ShutdownComplete"
    已完成 --> [*]
    错误 --> [*]
    已中断 --> [*]
    已关闭 --> [*]
```

**图表来源**  
- [agent/status.rs:1-31](file://codex-rs/core/src/agent/status.rs#L1-L31)

**章节来源**  
- [agent/status.rs:1-31](file://codex-rs/core/src/agent/status.rs#L1-L31)

### 多 Agent 协调与父子关系
多 Agent 场景下，父子关系通过 `SessionSource::SubAgent` 表达：
- 子 Agent 继承父线程的 history_mode、动态工具、环境变量、执行策略和插件选择；
- V2 引入驻留机制，允许空闲子 Agent 卸载但仍保持身份与邮箱；
- 父子间通信通过 `InterAgentCommunication` 携带作者、收件人、内容、是否触发任务等语义；
- 资源隔离体现在权限配置文件、工作区根、网络策略和环境绑定上；
- 根 Agent 不能成为 follow-up 的目标，避免循环唤醒。

```mermaid
graph LR
    Root["根 Agent"] --> ChildA["子 Agent A"]
    Root --> ChildB["子 Agent B"]
    ChildA --> GrandchildA1["孙 Agent A1"]
    ChildB --> GrandchildB1["孙 Agent B1"]

    style Root fill:#fff,stroke:#333
```

**图表来源**  
- [agent/control/spawn.rs:600-972](file://codex-rs/core/src/agent/control/spawn.rs#L600-L972)
- [agent_communication.rs:1-189](file://codex-rs/core/src/agent_communication.rs#L1-L189)

**章节来源**  
- [agent/control/spawn.rs:600-972](file://codex-rs/core/src/agent/control/spawn.rs#L600-L972)
- [agent_communication.rs:1-189](file://codex-rs/core/src/agent_communication.rs#L1-L189)

### Agent 销毁与关闭
Agent 树的关闭由 `LocalAgentRuntime` 管理：
- 关闭入口关闭 TaskTracker、取消 Token、关闭邮箱；
- 每个子线程通过 `AgentTreeTeardownGuard` 记录 teardown 阶段失败；
- V2 驻留线程可被主动淘汰：系统尝试停止线程、收集邮箱、保存环境绑定、从线程表移除并清理 residency。

```mermaid
flowchart TD
    ShutdownStart["请求关闭"] --> CloseMembers["关闭成员跟踪"]
    CloseMembers --> CancelToken["取消运行令牌"]
    CancelToken --> CloseMailboxes["关闭邮箱"]
    CloseMailboxes --> EvictResidents["尝试淘汰驻留线程"]
    EvictResidents --> CollectMail["收集邮箱并转存"]
    CollectMail --> RemoveThread["从线程表移除"]
    RemoveThread --> CleanupResidency["清理 residency"]
    CleanupResidency --> ReportFailures["汇总 teardown 失败"]
    ReportFailures --> Done(["关闭完成"])
```

**图表来源**  
- [agent/control/runtime.rs:200-385](file://codex-rs/core/src/agent/control/runtime.rs#L200-L385)
- [agent/control/residency.rs:1-200](file://codex-rs/core/src/agent/control/residency.rs#L1-L200)

**章节来源**  
- [agent/control/runtime.rs:200-385](file://codex-rs/core/src/agent/control/runtime.rs#L200-L385)
- [agent/control/residency.rs:1-200](file://codex-rs/core/src/agent/control/residency.rs#L1-L200)

## Turn 关键里程碑跟踪
本轮新增独立 crate `codex-turn-milestones`（包名 `codex_turn_milestones`），对外暴露一组 minimal 且线程安全的里程碑观测 API，使主机端可以在不修改 turn 主路径时序锁的情况下插入自定义观测点。

### 设计边界
该 crate 的定位是“单个 turn 上一个里程碑源一条可选 Watch”：
- 每条 Watch 保存谓词和独立的 one-shot latch；
- 多个并发候选可以同时通过谓词判定，只有其中一个能通过抢占取得该 Watch 的所有权；
- `MilestoneObservation<T>` 持有 `thread_id`、`turn_id`、`source`、`cutoff`、`elapsed` 和 `critical_path`，由调用方在时序锁之外同步调用 `deliver`，再交由注册的 observer 处理。

crate 的编译依赖仅为 `codex-protocol::ThreadId`，因此不包含任何 turn 时序锁、analytics 或 tokio 细节；这些由上层 `core` 层补齐。

```mermaid
flowchart TD
    Register["TurnMilestoneWatches::new(watches, observer)"] --> Bind["首个绑定 turn.take()<br/>转为 ActiveMilestoneWatches"]
    Bind --> Access["assistant_text() / direct_apps_tool_start()"]
    Access --> Match["Watch<P>::matches(candidate)"]
    Match --> Claim{"try_claim() 抢占"}
    Claim -->|成功| Deliver["deliver(MilestoneObservation)"]
    Claim -->|失败| Skip["丢弃本候选"]
    Deliver --> Observer["调用方注册的 observer"]
```

**图表来源**  
- [turn-milestones/lib.rs:84-173](file://codex-rs/turn-milestones/src/lib.rs#L84-L173)

### 对外数据类型与 API

| 名称 | 类型 | 作用 |
|---|---|---|
| `MilestoneWatches` | struct | 每个 field 都是 `Option<...>`，分别代表 assistant text 与 direct apps tool 起点 |
| `AssistantText` | new(predicate) | 用 `Fn(AssistantTextCandidate<'_>) -> bool` 构造 |
| `AssistantTextCandidate` | struct | 保存 `text`、可选 `response_id`、稳定 `item_id` |
| `DirectAppsToolStart` | new(predicate) | 用 `Fn(&str) -> bool` 构造资源 URI 判定 |
| `MilestoneSourceId` | enum | 携带 `AssistantText{response_id, item_id}` 或 `DirectToolStart{call_id, resource_uri, response_attempt_id}` |
| `MilestoneObservation<T>` | struct | 含 `thread_id`、`turn_id`、`source`、`cutoff`、`elapsed`、`critical_path` |
| `TurnMilestoneWatches<T>` | new + take | 把一个注册提供给首个取得它的 turn |
| `ActiveMilestoneWatches<T>` | assistant_text / direct_apps_tool_start / deliver | 取出后的激活态，保存 predicate、one-shot latch 与 observer |
| `Watch<P>` | matches + try_claim | predicate 匹配 + 抢占式原子 latch |

**章节来源**  
- [turn-milestones/lib.rs:1-173](file://codex-rs/turn-milestones/src/lib.rs#L1-L173)
- [turn-milestones/Cargo.toml:1-17](file://codex-rs/turn-milestones/Cargo.toml#L1-L17)
- [turn-milestones/BUILD.bazel:1-6](file://codex-rs/turn-milestones/BUILD.bazel#L1-L6)

### 抢占与观测者语义
`Watch<AssistantText>` 与 `Watch<DirectAppsToolStart>` 的行为遵循以下约定：
- `matches` 不负责改变状态，可在时序锁内安全反复调用；
- `try_claim` 使用 `AtomicBool::swap(false, Relaxed)` 决定唯一消费者；
- 一旦被占用，对应的 `ActiveMilestoneWatches` getter 会通过 `is_pending()` 返回 `None`；
- 观测者的回调必须尽快返回；耗时异步工作应在 observer 内部继续派发，不应阻塞 turn 主线；
- 测试覆盖了单次 `take()` 只能被一个 turn 取得，以及同一 watch 被并发 `matches` 后只有一个线程能成功 `try_claim` 的场景。

**章节来源**  
- [turn-milestones/src/milestones_tests.rs:1-64](file://codex-rs/turn-milestones/src/milestones_tests.rs#L1-L64)

### 与原 `core/src/turn_timing/milestones.rs` 的关系
上层 `core/turn_timing/milestones.rs` 是里程碑 API 的消费者和 turn 绑定层：
- 通过 `pub use` 导出 `AssistantText`、`AssistantTextCandidate`、`DirectAppsToolStart`、`MilestoneSourceId`、`MilestoneWatches`；
- 定义类型别名：
  - `TurnMilestoneWatches = codex_turn_milestones::TurnMilestoneWatches<TurnCriticalPath>`；
  - `MilestoneObservation = codex_turn_milestones::MilestoneObservation<TurnCriticalPath>`；
  - `ActiveMilestoneWatches = codex_turn_milestones::ActiveMilestoneWatches<TurnCriticalPath>`。
- `TurnTimingState::bind_milestone_watches` 调用 `registration.take()`，并把结果存入 `OnceLock<Box<BoundMilestoneWatches>>`，从而保证每个 turn 最多绑定一次；
- `MilestoneCapture::capture` 在 turn profile state 的临界区内判断 `completed_profile`、最近一次迁移时间、最近一次里程碑时间和取消信号，只有在截止窗口内且 `watch.try_claim()` 成功时才构造 `MilestoneObservation<TurnCriticalPath>`；
- `SampledTextScope` 负责在 response_id 到达前后维护采样响应，并阻止重复项进入候选；
- `match_published_assistant_text` 在 Agent 消息 delta、ItemStarted/ItemCompleted 事件中构建 `AssistantTextCandidate`，并由 `MatchedAssistantText::capture` 调用 `milestones.rs` 内部的 `MilestoneCapture`；
- 工具起止路径由 `MilestoneSourceId::DirectToolStart` 承载，包含 call_id、resource_uri 以及 provider response ID 可能稍晚到达时的 local `response_attempt_id`。

```mermaid
graph TB
    Caller["调用方<br/>tasks/session"] --> TM["TurnMilestoneWatches<T>"]
    TM --> Take["首次 bind_milestone_watches().take()"]
    Take --> BW["BoundMilestoneWatches"]
    BW --> AT["assistant_text()<br/>Watch&lt;AssistantText&gt;"]
    BW --> DT["direct_apps_tool_start()<br/>Watch&lt;DirectAppsToolStart&gt;"]
    AT --> MC["MilestoneCapture::capture"]
    DT --> MC
    MC --> MS["MilestoneSourceId"]
    MC --> MO["MilestoneObservation&lt;TurnCriticalPath&gt;"]
    MO --> Obs["observer"]
```

**图表来源**  
- [core/turn_timing/milestones.rs:1-279](file://codex-rs/core/src/turn_timing/milestones.rs#L1-L279)

### 集成位置与引用点
- 独立 crate：`codex-rs/turn-milestones`，`Cargo.toml` 依赖 `codex-protocol`，`BUILD.bazel` 声明为 `turn-milestones` / `codex_turn_milestones`；
- 绑定层：`codex-rs/core/src/turn_timing/milestones.rs`，通过 `bind_milestone_watches` 把注册转入 `TurnTimingState`，并通过 `TrackSampledText` 辅助文本采样；
- 引用位置：
  - `core/src/turn_timing.rs` 中的 `TurnTimingState` 持有 `once_cell::sync::OnceLock<Box<milestones::BoundMilestoneWatches>>`；
  - `core/src/tasks/mod.rs` 通过 `use crate::turn_milestones::TurnMilestoneWatches` 并将注册传入 `bind_milestone_watches`；
  - `core/src/session/turn.rs` 在 turn 上下文中调用 `track_sampled_text(&cancellation_token)`；
  - `core/tests/suite/turn_input_submission.rs` 使用 `AssistantText`、`MilestoneSourceId`、`MilestoneWatches`、`TurnMilestoneWatches` 完成端到端验证。

**章节来源**  
- [turn-milestones/lib.rs:1-173](file://codex-rs/turn-milestones/src/lib.rs#L1-L173)
- [turn-milestones/Cargo.toml:1-17](file://codex-rs/turn-milestones/Cargo.toml#L1-L17)
- [turn-milestones/BUILD.bazel:1-6](file://codex-rs/turn-milestones/BUILD.bazel#L1-L6)
- [core/turn_timing/milestones.rs:1-279](file://codex-rs/core/src/turn_timing/milestones.rs#L1-L279)
- [core/turn_timing.rs:90-105](file://codex-rs/core/src/turn_timing.rs#L90-L105)
- [core/tasks/mod.rs:40-60](file://codex-rs/core/src/tasks/mod.rs#L40-L60)
- [core/tasks/mod.rs:410-425](file://codex-rs/core/src/tasks/mod.rs#L410-L425)
- [core/tests/suite/turn_input_submission.rs:16-20](file://codex-rs/core/tests/suite/turn_input_submission.rs#L16-L20)

### 使用方式与最佳实践
1. **注册**：在 turn 构建期通过 `TurnMilestoneWatches::new` 传入 `MilestoneWatches` 和 observer；
2. **绑定**：由绑定层在 turn 开始时调用 `take()`，获得 `ActiveMilestoneWatches<TurnCriticalPath>`；
3. **候选**：在发布助手文本或调度直启工具的路径中，调用 `assistant_text()` / `direct_apps_tool_start()` 取得 Watch，并用 `matches` 判定；
4. **抢占**：通过 `try_claim()` 抢占；只有第一个成功的调用方能继续；
5. **观测**：构造 `MilestoneObservation<TurnCriticalPath>`，其中 `source` 携带精确来源 ID，`cutoff` 表示候选被评估的时间点，`elapsed` 是从 turn 开始到此点的单调时钟差，`critical_path` 由上层报告层生成；
6. **投递**：调用 `deliver(observation)`，再由 observer 把观测值转发到外部采集系统。

实践中需要注意：
- 预测函数应快速且无副作用；
- 同一个 Watch 可以被并发评估，但必须由竞争获胜者负责投递；
- 一旦 `deliver` 后再次访问对应 getter，会得到 `None`；
- 观测者在 turn 生命周期之外继续持有 `MilestoneObservation` 也是安全的。

**章节来源**  
- [turn-milestones/lib.rs:84-173](file://codex-rs/turn-milestones/src/lib.rs#L84-L173)
- [core/turn_timing/milestones.rs:37-279](file://codex-rs/core/src/turn_timing/milestones.rs#L37-L279)

## 依赖关系分析
Agent 生命周期涉及的核心依赖包括：
- `config::Config`：决定模型、权限、网络、沙箱、功能开关等；
- `thread_manager`：线程创建、状态同步、通知；
- `session`：会话上下文、历史、动态工具、Rollout 追踪；
- `registry`：Agent 注册、配额、路径解析；
- `residency`：V2 驻留与淘汰；
- `communication`：跨 Agent 消息与生命周期观测；
- 新增/强化依赖：
  - `SubagentTurnStatus`：编码子代理首次/后续/恢复与结束状态；
  - `codex_turn_milestones::{TurnMilestoneWatches, ActiveMilestoneWatches, Watch, MilestoneSourceId, MilestoneObservation, MilestoneWatches, AssistantTextCandidate}`：turn 级里程碑候选、抢占与观察；
  - `TurnCriticalPath`：上层绑定的 critical path 泛型参数；
  - `RealtimeDelegation`：将实时转录与输入格式化为稳定、可审计的用户片段；
  - `RealtimeHistoryState`：维护语音帧、utterance、handoff 预留与历史确认；
  - `AttachedApproval`：连接权限准备、审查器准备与审核轮次执行；
  - `protocol::{TurnStartOptions, TurnAttribution, TurnStartedEvent, TurnCompleteEvent, TurnAbortedEvent}`：支撑可选 `client_turn_id` 的可恢复溯源；
  - `app_server::request_processors::{daemon_snapshot, daemon_continuation}`：完成“快照保存 + 中止旧 turn + 重新启动”的完整恢复链路。

```mermaid
graph TB
    Config["config::Config"] --> Control["LocalAgentControl"]
    ThreadMgr["ThreadManagerState"] --> Control
    Session["Session"] --> ThreadMgr
    Registry["AgentRegistry"] --> Control
    Residency["V2Residency"] --> Control
    Comm["agent_communication"] --> Control
    Telemetry["SubagentTurnStatus"] --> Control
    TM["codex_turn_milestones"] --> Timing["TurnTimingState"]
    Timing --> Control
    RTDel["RealtimeDelegation"] --> Hist["RealtimeHistoryState"]
    Hist --> Control
    Review["AttachedApproval"] --> Control
    Proto["protocol/{turn_input, protocol}"] --> Control
    DSnap["request_processors/daemon_snapshot"] --> Proto
    DCont["request_processors/daemon_continuation"] --> Proto
```

**图表来源**  
- [agent/control.rs:1-200](file://codex-rs/core/src/agent/control.rs#L1-L200)
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)
- [turn-milestones/lib.rs:1-173](file://codex-rs/turn-milestones/src/lib.rs#L1-L173)
- [core/turn_timing/milestones.rs:1-279](file://codex-rs/core/src/turn_timing/milestones.rs#L1-L279)
- [context/realtime_delegation.rs:1-191](file://codex-rs/core/src/context/realtime_delegation.rs#L1-L191)
- [realtime_history/handoff.rs:1-543](file://codex-rs/core/src/realtime_history/handoff.rs#L1-L543)
- [guardian/attached_review.rs:1-238](file://codex-rs/core/src/guardian/attached_review.rs#L1-L238)
- [agent_communication.rs:1-189](file://codex-rs/core/src/agent_communication.rs#L1-L189)
- [protocol/src/turn_input.rs:147-170](file://codex-rs/protocol/src/turn_input.rs#L147-L170)
- [protocol/src/protocol.rs:2496-2505](file://codex-rs/protocol/src/protocol.rs#L2496-L2505)
- [app-server/request_processors/daemon_snapshot.rs:1-57](file://codex-rs/app-server/src/request_processors/daemon_snapshot.rs#L1-L57)
- [app-server/request_processors/daemon_continuation.rs:1-145](file://codex-rs/app-server/src/request_processors/daemon_continuation.rs#L1-L145)

**章节来源**  
- [agent/control.rs:1-200](file://codex-rs/core/src/agent/control.rs#L1-L200)
- [agent/control/runtime.rs:1-200](file://codex-rs/core/src/agent/control/runtime.rs#L1-L200)

## 性能与容量特性
- 执行限制器：`AgentExecutionLimiter` 用于限制并发 turn 数量，防止过度负载；
- 驻留容量：V2 驻留槽位受 `effective_agent_max_threads` 限制，超出时会尝试淘汰最久未使用的空闲线程；
- 邮箱容量：邮箱支持 watch 与 take，避免丢失未读消息；
- 资源隔离：权限与环境绑定在恢复与 fork 过程中严格校验，避免越权；
- 遥测：派生成功时记录多种耗时指标；子代理回合遥测区分 initial/follow_up/resumed_thread 并限制每尝试一次最多一个结束事件；
- 里程碑观测开销：
  - predicate 在竞争阶段只承担快速布尔判定；
  - 抢占只在第一个成功者处产生 `MilestoneObservation`，其余分支早期返回；
  - 文本采样通过 `SampledTextScope` 抑制重复 item 并支持重试时重置，降低无效候选统计成本；
- 实时转录：待 transcript 保留大小受 64 KiB 限制，委派输入字段上限为 4 KiB，避免长时间会话无限增长；
- 附属审查：首次预评估可复用，第二次 sample 可回收暂定拒绝，减少不必要重试成本；
- 守护进程恢复开销：
  - 快照遍历受 `pending_thread_unloads` 串行保护，避免与 unload 竞态；
  - 仅在 `interrupted_turn()` 返回 true 时才写出 `InterruptedTurn`，无需持久化或恢复时无额外代价；
  - 恢复延续前必须先追加 `TurnAborted`，避免旧 turn 同时处于活跃与已结束的不一致状态。

**章节来源**  
- [agent/control/runtime.rs:200-385](file://codex-rs/core/src/agent/control/runtime.rs#L200-L385)
- [agent/control/residency.rs:200-350](file://codex-rs/core/src/agent/control/residency.rs#L200-L350)
- [agent/control/spawn.rs:600-972](file://codex-rs/core/src/agent/control/spawn.rs#L600-L972)
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)
- [turn-milestones/lib.rs:1-173](file://codex-rs/turn-milestones/src/lib.rs#L1-L173)
- [core/turn_timing/milestones.rs:100-279](file://codex-rs/core/src/turn_timing/milestones.rs#L100-L279)
- [context/realtime_delegation.rs:40-191](file://codex-rs/core/src/context/realtime_delegation.rs#L40-L191)
- [realtime_history/handoff.rs:300-543](file://codex-rs/core/src/realtime_history/handoff.rs#L300-L543)
- [app-server/request_processors/daemon_snapshot.rs:1-57](file://codex-rs/app-server/src/request_processors/daemon_snapshot.rs#L1-L57)
- [app-server/request_processors/daemon_continuation.rs:1-145](file://codex-rs/app-server/src/request_processors/daemon_continuation.rs#L1-L145)

## 故障排查指南
常见问题与定位建议：
- 子线程 ID 冲突：创建前会检查是否已存在对应 ID；
- 无法恢复子 Agent：检查父线程所有权、历史记录版本、环境绑定是否一致；
- 消息投递失败：确认接收方是否已加载、是否为 root、投递模式是否合法；
- 驻留淘汰失败：查看线程是否处于 Busy 状态、是否有未完成的 durable sleep 或待处理 trigger mail；
- 关闭未完成：检查 teardown guard 是否记录失败，关注 phase 与 error_kind；
- 子代理回合遥测缺失：确认 source 是 `SubAgent(ThreadSpawn{..})`，且 `InitialHistory` 不是纯恢复分支之外的无效组合；
- 里程碑未被捕获：
  - 确认 `TurnMilestoneWatches::take()` 在 turn 绑定之前被调用，且在 turn 结束后不会再取；
  - 检查 `cutoff` 是否晚于 `last_transition_at` / `last_milestone_at`，或 turn 是否已经完成、已被取消；
  - 确认 `response_id` 已通过 `set_response_id` / `fill_response_id` 记录，且 item_id 出现在 `items` 集合中；
  - 注意 `try_claim()` 的独占语义：第二个匹配者会拿到 false，而不是 panic；
- 实时转录重复或缺失：检查是否先 `consume_recorded_chunk()` 消费了已封缄帧；注意 V3 utterance 按位置而非文本匹配；
- handoff 反复出现或丢失：检查是否先 `reserve_handoff()`，再 `bind_handoff_to_turn()`，最后在 `finish_handoff()` 确认；
- 附属审查超时或被撤销：关注 `ReviewDeadline`、`CancellationToken`、`authorization.invalidation` 与最终裁决结果；
- `client_turn_id` 关联失败：
  - 检查调用方提交的 `TurnStartOptions.client_turn_id` 是否为空；
  - 注意 `TurnCompleteEvent.client_turn_id`、`TurnStartedEvent.client_turn_id`、`TurnAbortedEvent.client_turn_id` 都是可选字段，旧事件可能没有该字段；
  - 守护进程恢复场景中，只有通过 `daemon_snapshot` 选出并可持久化、且 `interrupted_turn()` 非空的线程，才能在 `TurnAborted` 中写入 `client_turn_id`；
  - 若恢复 continuation 的 policy 或 environment 不匹配，会继续直接放弃，而不会改写 `client_turn_id`。

**章节来源**  
- [agent/control/spawn.rs:600-972](file://codex-rs/core/src/agent/control/spawn.rs#L600-L972)
- [agent/control/residency.rs:200-350](file://codex-rs/core/src/agent/control/residency.rs#L200-L350)
- [agent/control/runtime.rs:200-385](file://codex-rs/core/src/agent/control/runtime.rs#L200-L385)
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)
- [turn-milestones/lib.rs:84-173](file://codex-rs/turn-milestones/src/lib.rs#L84-L173)
- [core/turn_timing/milestones.rs:60-279](file://codex-rs/core/src/turn_timing/milestones.rs#L60-L279)
- [realtime_history/handoff.rs:300-543](file://codex-rs/core/src/realtime_history/handoff.rs#L300-L543)
- [guardian/attached_review.rs:1-238](file://codex-rs/core/src/guardian/attached_review.rs#L1-L238)
- [protocol/src/protocol.rs:6711-6743](file://codex-rs/protocol/src/protocol.rs#L6711-L6743)
- [app-server/request_processors/daemon_snapshot.rs:1-57](file://codex-rs/app-server/src/request_processors/daemon_snapshot.rs#L1-L57)
- [app-server/request_processors/daemon_continuation.rs:1-145](file://codex-rs/app-server/src/request_processors/daemon_continuation.rs#L1-L145)

## 结论
Agent 生命周期管理在 Codex Core 中通过清晰的接口契约、严格的父子关系与权限继承、以及 V2 驻留机制实现高内聚、可扩展的设计。本轮更新进一步增强了四处关键能力：
- `agent/turn_metrics.rs` 让原生 spawn 子线程的回合生命周期具备更细粒度的遥测语义；
- `codex-turn-milestones` 提供了轻量、线程安全、与 turn 主路径解耦的里程碑候选匹配与一次性观测投递；
- `core/src/turn_timing/milestones.rs` 把里程碑 API 绑定到 turn profile state，完成候选捕获、采样文本关联和 `MilestoneObservation<TurnCriticalPath>` 的临界路径报告；
- `context/realtime_delegation.rs` 与 `realtime_history/handoff.rs` 将实时转录转化为可追溯、可截断、可确认的委托输入；
- `guardian/attached_review.rs` 将附属审查器的准备、授权失效检测与最终裁决整合进 Agent 的执行路径；
- 协议与应用服务端协作将 `client_turn_id` 从 `TurnStartOptions` 贯穿至 `TurnStartedEvent`、`TurnCompleteEvent` 和 `TurnAbortedEvent`，并通过 `daemon_snapshot` 与 `daemon_continuation` 在恢复时写出中止事件，形成完整的可回溯闭环。

这些能力共同完善了从 Agent 创建、执行、可观测性到会话与审查，再到守护进程恢复与事件溯源的全生命周期说明。

## 附录：配置参考
Agent 的配置来源于 `config` 层，关键维度包括：
- 模型选择：模型名称、模型提供者、推理强度；
- 权限配置：权限配置文件、审批策略、审批审查者、工作区根；
- 网络策略：域名许可、Unix Socket 许可、MCP 服务器策略、网络头注入；
- 沙箱模式：沙箱实现、远程沙箱配置、Windows 沙箱实现；
- 功能开关：多 Agent V2、动态工具、Web Search 模式、浏览器使用要求等；
- 其他：Hook 配置、Skills 配置、OTel 配置、TUI 渲染设置等。

这些配置在 Agent 派生、恢复、fork、权限交叉、附属审查、实时会话以及里程碑观测的 turn context 中均被严格应用；此外，调用方可通过 `TurnStartOptions` 注入 `client_turn_id`、`turn_trigger`、`final_output_json_schema`、`service_tier`、`direct_only_tool_namespaces`、`prompt_cache_ttl`、`parent_turn_id`、`initiating_agent_path` 与 `root_turn_id` 等 turn 级选项，用于下游事件、审计、结构化输出策略和因果链路标注。

**章节来源**  
- [config/lib.rs:1-252](file://codex-rs/config/src/lib.rs#L1-L252)
- [protocol/src/turn_input.rs:147-170](file://codex-rs/protocol/src/turn_input.rs#L147-L170)
- [protocol/src/turn_input.rs:285-320](file://codex-rs/protocol/src/turn_input.rs#L285-L320)