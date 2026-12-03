# Agent 生命周期管理

<cite>
**本文引用的文件**   
- [agent/mod.rs](file://codex-rs/core/src/agent/mod.rs)
- [agent/types.rs](file://codex-rs/core/src/agent/types.rs)
- [agent/api.rs](file://codex-rs/core/src/agent/api.rs)
- [agent/control.rs](file://codex-rs/core/src/agent/control.rs)
- [agent/turn_metrics.rs](file://codex-rs/core/src/agent/turn_metrics.rs)
- [agent/control/spawn.rs](file://codex-rs/core/src/agent/control/spawn.rs)
- [agent/control/runtime.rs](file://codex-rs/core/src/agent/control/runtime.rs)
- [agent/control/residency.rs](file://codex-rs/core/src/agent/control/residency.rs)
- [agent/control/delivery.rs](file://codex-rs/core/src/agent/control/delivery.rs)
- [agent_communication.rs](file://codex-rs/core/src/agent_communication.rs)
- [context/realtime_delegation.rs](file://codex-rs/core/src/context/realtime_delegation.rs)
- [realtime_history/handoff.rs](file://codex-rs/core/src/realtime_history/handoff.rs)
- [guardian/attached_review.rs](file://codex-rs/core/src/guardian/attached_review.rs)
- [config/lib.rs](file://codex-rs/config/src/lib.rs)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与容量特性](#性能与容量特性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：配置参考](#附录配置参考)

## 引言
本文围绕 Codex Core 中的 Agent 生命周期管理进行系统性说明。重点覆盖以下方面：
- Agent 的创建、恢复、启动、运行和销毁流程；
- 子代理回合追踪，包括首次/后续/恢复回合及结束状态的遥测标记；
- 实时会话委托能力：从转录封送、传递到确认落盘的完整链路；
- AgentConfig 的关键配置维度，包括模型选择、权限、网络策略、沙箱等；
- Agent 状态转换机制，从初始化到活跃再到终止；
- Agent 与宿主环境的交互模式，包括消息传递、事件订阅、资源管理与驻留淘汰；
- 多 Agent 架构下的父子关系、资源共享和通信协议；
- Guardian 附属审查在请求审批时的上下文准备与调用；
- 生命周期钩子与扩展点，以及最佳实践建议。

本说明以 `codex-rs/core/src/agent` 为核心，结合实时会话委托与附属审查的数据结构，同时保留对现有状态机、线程调度、驻留机制和配置系统的说明。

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

除 Agent 本身外，本次新增文档能力涉及：
- `context/realtime_delegation.rs`：封装实时委托的结构化用户片段、转义、截断与来源标注；
- `realtime_history/handoff.rs`：维护实时历史状态、话术封送、保留帧、预留/确认与回退；
- `guardian/attached_review.rs`：保存附属审查器准备结果、授权修订、预评估和最终裁决调用。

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

    subgraph "实时会话委托"
        RTDEL["context/realtime_delegation.rs"]
        RTHANDOFF["realtime_history/handoff.rs"]
    end

    subgraph "审查与审批"
        ATTACHED["guardian/attached_review.rs"]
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
    ATTACHED --> AC
    CSPAWN --> CFG
    CRUNTIME --> CFG
```

**图表来源**  
- [agent/mod.rs:1-16](file://codex-rs/core/src/agent/mod.rs#L1-L16)
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)
- [context/realtime_delegation.rs:1-191](file://codex-rs/core/src/context/realtime_delegation.rs#L1-L191)
- [realtime_history/handoff.rs:1-543](file://codex-rs/core/src/realtime_history/handoff.rs#L1-L543)
- [guardian/attached_review.rs:1-238](file://codex-rs/core/src/guardian/attached_review.rs#L1-L238)
- [agent/control.rs:1-200](file://codex-rs/core/src/agent/control.rs#L1-L200)

**章节来源**  
- [agent/mod.rs:1-16](file://codex-rs/core/src/agent/mod.rs#L1-L16)

## 核心组件
本节聚焦 Agent 生命周期相关的最关键抽象，并补充本次新增的追踪、委托与附属审查组件。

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
| `RealtimeDelegation` | 封装实时会话委托的用户片段 | 固定字节上限、转录转义、区间来源过滤、XML 序列化字段 |
| `RealtimeHistoryState` / `PreparedRealtimeInput` | 维护实时历史状态与已准备的委托输入 | 恢复会话、封送话术、分配源事件、预留与确认 handoff |
| `AttachedApproval` | 保存附属审查的准备结果与第一次授权 | 延迟预评估、重新保留、构建审阅轮次并最终执行裁决 |
| `AgentStatus` 映射 | 根据事件推导 Agent 状态 | 从 TurnStarted/TurnComplete/TurnAborted/Error/ShutdownComplete 推导 |

**章节来源**  
- [agent/types.rs:1-91](file://codex-rs/core/src/agent/types.rs#L1-L91)
- [agent/api.rs:1-200](file://codex-rs/core/src/agent/api.rs#L1-L200)
- [agent/control.rs:1-200](file://codex-rs/core/src/agent/control.rs#L1-L200)
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)
- [context/realtime_delegation.rs:1-191](file://codex-rs/core/src/context/realtime_delegation.rs#L1-L191)
- [realtime_history/handoff.rs:1-543](file://codex-rs/core/src/realtime_history/handoff.rs#L1-L543)
- [guardian/attached_review.rs:1-238](file://codex-rs/core/src/guardian/attached_review.rs#L1-L238)

## 架构总览
Agent 的生命周期由三层协作驱动，本轮更新进一步引入子代理回合遥测、实时会话委托与附属审查三类增强：
1. 调用方通过 `AgentControl` 发起派生、恢复或消息；
2. `LocalAgentControl` 与 `LocalAgentRuntime` 准备父子关系、历史、工具、权限、执行策略、实时历史与附属审查；
3. 子 Agent 创建过程中，`turn_metrics` 记录 native spawn 线程的回合开始与结束；
4. 实时输入经 `RealtimeHistoryState` 封送为委托文本，再通过 `FinishedRealtimeInput` 或手递过程写入历史；
5. 需要批准的操作由 `AttachedApproval` 准备 reviewer、授权修订与评审轮次。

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
    participant History as "RealtimeHistoryState"
    participant Review as "AttachedApproval"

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
    History->>Control: "prepare_handoff()/prepare_carryover()"
    Control-->>Caller: "返回 LiveAgent / PreparedRealtimeInput / DeliveryReceipt"
    Review->>Control: "attempt(prepare_verdict_turn)"
    Control-->>Caller: "GuardianReviewOutcome"
    Note over Control,Residency: "可选地记录遥测与通知"
```

**图表来源**  
- [agent/control.rs:1-200](file://codex-rs/core/src/agent/control.rs#L1-L200)
- [agent/control/spawn.rs:600-972](file://codex-rs/core/src/agent/control/spawn.rs#L600-L972)
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)
- [realtime_history/handoff.rs:100-543](file://codex-rs/core/src/realtime_history/handoff.rs#L100-L543)
- [guardian/attached_review.rs:1-238](file://codex-rs/core/src/guardian/attached_review.rs#L1-L238)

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
新增 `agent/turn_metrics.rs` 用于记录原生 spawn 子线程的回合生命周期。该模块不替代主循环状态机，而是在扩展数据中对已识别的子线程 turn 附加结构化遥测标记。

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

## 依赖关系分析
Agent 生命周期涉及的核心依赖包括：
- `config::Config`：决定模型、权限、网络、沙箱、功能开关等；
- `thread_manager`：线程创建、状态同步、通知；
- `session`：会话上下文、历史、动态工具、Rollout 追踪；
- `registry`：Agent 注册、配额、路径解析；
- `residency`：V2 驻留与淘汰；
- `communication`：跨 Agent 消息与生命周期观测；
- 新增依赖：
  - `SubagentTurnStatus`：编码子代理首次/后续/恢复与结束状态；
  - `RealtimeDelegation`：将实时转录与输入格式化为稳定、可审计的用户片段；
  - `RealtimeHistoryState`：维护语音帧、utterance、handoff 预留与历史确认；
  - `AttachedApproval`：连接权限准备、审查器准备与审核轮次执行。

```mermaid
graph TB
    Config["config::Config"] --> Control["LocalAgentControl"]
    ThreadMgr["ThreadManagerState"] --> Control
    Session["Session"] --> ThreadMgr
    Registry["AgentRegistry"] --> Control
    Residency["V2Residency"] --> Control
    Comm["agent_communication"] --> Control
    Telemetry["SubagentTurnStatus"] --> Control
    RTDel["RealtimeDelegation"] --> Hist["RealtimeHistoryState"]
    Hist --> Control
    Review["AttachedApproval"] --> Control
```

**图表来源**  
- [agent/control.rs:1-200](file://codex-rs/core/src/agent/control.rs#L1-L200)
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)
- [context/realtime_delegation.rs:1-191](file://codex-rs/core/src/context/realtime_delegation.rs#L1-L191)
- [realtime_history/handoff.rs:1-543](file://codex-rs/core/src/realtime_history/handoff.rs#L1-L543)
- [guardian/attached_review.rs:1-238](file://codex-rs/core/src/guardian/attached_review.rs#L1-L238)
- [agent_communication.rs:1-189](file://codex-rs/core/src/agent_communication.rs#L1-L189)

**章节来源**  
- [agent/control.rs:1-200](file://codex-rs/core/src/agent/control.rs#L1-L200)
- [agent/control/runtime.rs:1-200](file://codex-rs/core/src/agent/control/runtime.rs#L1-L200)

## 性能与容量特性
- 执行限制器：`AgentExecutionLimiter` 用于限制并发 turn 数量，防止过度负载；
- 驻留容量：V2 驻留槽位受 `effective_agent_max_threads` 限制，超出时会尝试淘汰最久未使用的空闲线程；
- 邮箱容量：邮箱支持 watch 与 take，避免丢失未读消息；
- 资源隔离：权限与环境绑定在恢复与 fork 过程中严格校验，避免越权；
- 遥测：派生成功时记录多种耗时指标；子代理回合遥测区分 initial/follow_up/resumed_thread 并限制每尝试一次最多一个结束事件；
- 实时转录：待 transcript 保留大小受 64 KiB 限制，委派输入字段上限为 4 KiB，避免长时间会话无限增长；
- 附属审查：首次预评估可复用，第二次 sample 可回收暂定拒绝，减少不必要重试成本。

**章节来源**  
- [agent/control/runtime.rs:200-385](file://codex-rs/core/src/agent/control/runtime.rs#L200-L385)
- [agent/control/residency.rs:200-350](file://codex-rs/core/src/agent/control/residency.rs#L200-L350)
- [agent/control/spawn.rs:600-972](file://codex-rs/core/src/agent/control/spawn.rs#L600-L972)
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)
- [context/realtime_delegation.rs:40-191](file://codex-rs/core/src/context/realtime_delegation.rs#L40-L191)
- [realtime_history/handoff.rs:300-543](file://codex-rs/core/src/realtime_history/handoff.rs#L300-L543)

## 故障排查指南
常见问题与定位建议：
- 子线程 ID 冲突：创建前会检查是否已存在对应 ID；
- 无法恢复子 Agent：检查父线程所有权、历史记录版本、环境绑定是否一致；
- 消息投递失败：确认接收方是否已加载、是否为 root、投递模式是否合法；
- 驻留淘汰失败：查看线程是否处于 Busy 状态、是否有未完成的 durable sleep 或待处理 trigger mail；
- 关闭未完成：检查 teardown guard 是否记录失败，关注 phase 与 error_kind；
- 子代理回合遥测缺失：确认 source 是 `SubAgent(ThreadSpawn{..})`，且 `InitialHistory` 不是纯恢复分支之外的无效组合；
- 实时转录重复或缺失：检查是否先 `consume_recorded_chunk()` 消费了已封缄帧；注意 V3 utterance 按位置而非文本匹配；
- handoff 反复出现或丢失：检查是否先 `reserve_handoff()`，再 `bind_handoff_to_turn()`，最后在 `finish_handoff()` 确认；
- 附属审查超时或被撤销：关注 `ReviewDeadline`、`CancellationToken`、`authorization.invalidation` 与最终裁决结果。

**章节来源**  
- [agent/control/spawn.rs:600-972](file://codex-rs/core/src/agent/control/spawn.rs#L600-L972)
- [agent/control/residency.rs:200-350](file://codex-rs/core/src/agent/control/residency.rs#L200-L350)
- [agent/control/runtime.rs:200-385](file://codex-rs/core/src/agent/control/runtime.rs#L200-L385)
- [agent/turn_metrics.rs:1-95](file://codex-rs/core/src/agent/turn_metrics.rs#L1-L95)
- [realtime_history/handoff.rs:300-543](file://codex-rs/core/src/realtime_history/handoff.rs#L300-L543)
- [guardian/attached_review.rs:1-238](file://codex-rs/core/src/guardian/attached_review.rs#L1-L238)

## 结论
Agent 生命周期管理在 Codex Core 中通过清晰的接口契约、严格的父子关系与权限继承、以及 V2 驻留机制实现高内聚、可扩展的设计。本轮更新进一步增强了三处关键能力：
- `agent/turn_metrics.rs` 让原生 spawn 子线程的回合生命周期具备更细粒度的遥测语义；
- `context/realtime_delegation.rs` 与 `realtime_history/handoff.rs` 将实时转录转化为可追溯、可截断、可确认的委托输入；
- `guardian/attached_review.rs` 将附属审查器的准备、授权失效检测与最终裁决整合进 Agent 的执行路径。

这些能力共同完善了从 Agent 创建、执行、可观测性到会话与审查闭环的全生命周期说明。

## 附录：配置参考
Agent 的配置来源于 `config` 层，关键维度包括：
- 模型选择：模型名称、模型提供者、推理强度；
- 权限配置：权限配置文件、审批策略、审批审查者、工作区根；
- 网络策略：域名许可、Unix Socket 许可、MCP 服务器策略、网络头注入；
- 沙箱模式：沙箱实现、远程沙箱配置、Windows 沙箱实现；
- 功能开关：多 Agent V2、动态工具、Web Search 模式、浏览器使用要求等；
- 其他：Hook 配置、Skills 配置、OTel 配置、TUI 渲染设置等。

这些配置在 Agent 派生、恢复、fork、权限交叉、附属审查和实时会话场景中均被严格应用，以确保子 Agent 的行为符合安全策略与业务需求。

**章节来源**  
- [config/lib.rs:1-252](file://codex-rs/config/src/lib.rs#L1-L252)