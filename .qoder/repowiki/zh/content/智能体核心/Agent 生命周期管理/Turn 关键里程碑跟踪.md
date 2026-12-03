# Turn 关键里程碑跟踪

<cite>
**本文引用的文件**
- [milestones.rs](file://codex-rs/core/src/turn_timing/milestones.rs)
- [milestones_tests.rs](file://codex-rs/core/src/turn_timing/milestones_tests.rs)
- [report.rs](file://codex-rs/core/src/turn_timing/report.rs)
- [turn_timing.rs](file://codex-rs/core/src/turn_timing.rs)
- [stream_events_utils.rs](file://codex-rs/core/src/stream_events_utils.rs)
</cite>

## 目录

1. [简介](#简介)
2. [功能定位与触发位置](#功能定位与触发位置)
3. [核心数据结构](#核心数据结构)
4. [匹配算法与数据流](#匹配算法与数据流)
5. [时序与互斥保证](#时序与互斥保证)
6. [观测结果构造与上报](#观测结果构造与上报)
7. [测试行为验证](#测试行为验证)
8. [故障排查](#故障排查)
9. [关联说明](#关联说明)

## 简介

`codex-rs/core` 在 turn 处理链路中，为 Host 暴露了一组“轮次内关键里程碑”观测点。本轮变更聚焦 `AssistantText` 里程碑：只有在 publication 阶段拥有标准 `item_id` 的 assistant text，才被视为可报告的有效样本；首个成功匹配的文本会冻结并上报本次轮次的关键路径，随后释放缓冲区，避免同一 response 被重复采样或误报。

该机制位于 `turn_timing` 模块的 `milestones` 子模块，通过 `BoundMilestoneWatches` 持有生命周期内的观察集合与抽样缓冲；通过 `SampledTextScope` 绑定单次 response 的 `response_id` 和已见 item 集合；再通过 `Track_sampled_text`、`Remember_sampled_assistant_item`、`Match_published_assistant_text` 三个方法把“先缓存、后匹配”的约束编码进 turn 流。

本节为 W067“Turn 关键里程碑跟踪”新增小节，可在下游文档页（例如 W107“对话转录视图”）以本小节作为数据入口。

## 功能定位与触发位置

`TurnTimingState::bind_milestone_watches` 只在注册阶段创建一次 `BoundMilestoneWatches`。它把外部注册的 `TurnMilestoneWatches<TurnCriticalPath>` 与 `sampled_text: Mutex<Option<SampledTextResponse>>` 一起放入 `OnceLock`，避免跨 response 复用错误状态。

实际使用点有两处：

| 调用点 | 职责 | 关键实现位置 |
|---|---|---|
| `TurnContext` / turn 流开始处调用 `track_sampled_text` | 若 Host 订阅了 `assistant_text`，则初始化当前 response 的观察上下文和可见 item 集合 | `milestones.rs` 中的 `Track_sampled_text` |
| 确定 final turn item 时调用 `remember_sampled_assistant_item` | 记录带 canonical `item_id` 的消息 ID，供后续 stream 匹配 | `turn_timing.rs` 中 final turn item 的更新分支 |
| stream 发布 `ItemStarted`、`ItemCompleted`、`AgentMessageContentDelta` 时调用 `match_published_assistant_text` | 依据 item id、空文本、cancellation 和候选规则判断是否命中 | `match_published_assistant_text` |
| 命中的 `MatchedAssistantText::capture` | 写入 `last_milestone_at` 并生成观测值 | `milestones.rs` 中的 `MilestoneCapture::capture` |
| `MatchedAssistantText::deliver` | 清空 sampled_text 并通过 `ActiveMilestoneWatches::deliver` 投递给 hosts | `milestones.rs` |

```mermaid
flowchart TD
    Start["进入 turn 或新 response"] --> Bind["Bind milestone watches<br/>创建 BoundMilestoneWatches"]
    Bind --> Track["track_sampled_text<br/>分配 SampledTextResponse 与 items"]
    Track --> Final["确认 final turn item<br/>记住 canonical item_id"]
    Final --> Publish["发布 ItemStarted / ItemCompleted / Delta"]
    Publish --> Match{"item_id 已缓存且文本非空"}
    Match -->|否| Continue["继续聚合消息内容"]
    Match -->|是| Candidate["构造 AssistantTextCandidate<br/>携带 response_id 与 item_id"]
    Candidate --> Watch{"Watch 谓词匹配"}
    Watch -->|否| Continue
    Watch -->|是| Capture["MilestoneCapture.capture<br/>冻结 last_milestone_at"]
    Capture --> Report["report::critical_path<br/>转换为 TurnCriticalPath"]
    Report --> Deliver["deliver 清空 sampled_text<br/>上报 MilestoneObservation"]
    Continue --> End["turn 结束或下一 response"]
    Deliver --> End
```

**图表来源**
- [milestones.rs:37-43](file://codex-rs/core/src/turn_timing/milestones.rs#L37-L43)
- [milestones.rs:154-190](file://codex-rs/core/src/turn_timing/milestones.rs#L154-L190)
- [milestones.rs:202-272](file://codex-rs/core/src/turn_timing/milestones.rs#L202-L272)
- [turn_timing.rs:118-121](file://codex-rs/core/src/turn_timing.rs#L118-L121)
- [turn_timing.rs:440-447](file://codex-rs/core/src/turn_timing.rs#L440-L447)

**本节来源**
- [milestones.rs:37-43](file://codex-rs/core/src/turn_timing/milestones.rs#L37-L43)
- [turn_timing.rs:118-121](file://codex-rs/core/src/turn_timing.rs#L118-L121)

## 核心数据结构

### BoundMilestoneWatches

该结构由 `OnceLock` 持久持有一个 turn 周期内的观察集与一个 `Mutex<Option<SampledTextResponse>>`。`sampled_text` 的生命周期严格对应单个 response：`SampledTextScope` 在 drop 时主动取走缓冲，确保下一个 response 不会看到旧响应中的 item_id。

| 字段 | 含义 |
|---|---|
| `watches` | 已注册的 AssistantText、DirectAppsToolStart 等观察器 |
| `sampled_text` | 当前 response 的 response_id 与已见 agent message item_id 集合 |

`sampled_text()` 获取 `MutexGuard` 时会接管 `PoisonError`，因此内部锁损坏仍会尝试恢复而不是直接 panic。

### ResponseOrigin 与 SampledTextResponse

`ResponseOrigin` 保存可选的 `response_id` 与 cancellation token；`SampledTextResponse` 用 `HashSet<String>` 记录已见过的 agent message item ID。这样设计让流式 delta 可以多次尝试匹配，但只有首次对标准 item_id 的成功匹配才能消费该 origin。

### SampledTextScope

作用域对象负责：

- `set_response_id`：已有 response 时覆盖 `response_id`。
- `fill_response_id`：在未设置时填充 `response_id`。
- `reset_for_retry`：重试场景下清空 `response_id` 和 items。
- `Drop`：自动清除缓冲，避免泄漏。

其 `debug_assert!` 确保同一个 response 只按顺序发布，防止两个 response 同时持有 `sampled_text`。

### MatchedAssistantText

它是“已成功通过谓词”的结果句柄，保留 `bound`、`origin` 以及真正用于记录的 canonical `item_id`。只有它才能最终写出 `last_milestone_at`。

```mermaid
classDiagram
    class TurnTimingState {
        +bind_milestone_watches(registration)
        +track_sampled_text(cancellation)
        +remember_sampled_assistant_item(item)
        +match_published_assistant_text(turn_id, msg)
    }

    class BoundMilestoneWatches {
        -watches ActiveMilestoneWatches
        -sampled_text Mutex~Option~
        +sampled_text()
    }

    class SampledTextScope {
        +set_response_id(id)
        +fill_response_id(id)
        +reset_for_retry()
    }

    class SampledTextResponse {
        +origin ResponseOrigin
        +items HashSet~String~
    }

    class ResponseOrigin {
        +response_id Option~Arc~str~~
        +cancellation CancellationToken
    }

    class MatchedAssistantText {
        +capture(timing, thread_id, turn_id)
        +deliver(observation)
    }

    TurnTimingState --> BoundMilestoneWatches : "OnceLock 持有"
    BoundMilestoneWatches --> SampledTextResponse : "Mutex 保护"
    SampledTextResponse --> ResponseOrigin : "包含"
    SampledTextScope --> BoundMilestoneWatches : "借引用"
    TurnTimingState --> MatchedAssistantText : "返回成功匹配"
```

**图表来源**
- [milestones.rs:47-116](file://codex-rs/core/src/turn_timing/milestones.rs#L47-L116)
- [milestones.rs:127-190](file://codex-rs/core/src/turn_timing/milestones.rs#L127-L190)
- [milestones.rs:248-272](file://codex-rs/core/src/turn_timing/milestones.rs#L248-L272)

**本节来源**
- [milestones.rs:106-190](file://codex-rs/core/src/turn_timing/milestones.rs#L106-L190)
- [milestones.rs:248-272](file://codex-rs/core/src/turn_timing/milestones.rs#L248-L272)

## 匹配算法与数据流

### remember_sampled_assistant_item

当 turn 的 final item 确定后，`turn_timing` 调用该方法记录 canonical item ID。条件包括：

1. item 类型必须是 `AgentMessage`。
2. 必须存在 `BoundMilestoneWatches`。
3. Host 必须声明过 `assistant_text` 观察器。
4. 当前 response 的 `sampled_text` 尚未见过该 message ID。

满足条件后，message ID 加入 `SampledTextResponse.items`，使后续 delta 能够关联到该 item。

### match_published_assistant_text

该方法遍历事件：

| 事件 | 行为 |
|---|---|
| `AgentMessageContentDelta` | 对增量文本执行匹配，不等待完整文本 |
| `ItemStarted` | 提取 `event.item`，进入“先加载 item”分支 |
| `ItemCompleted` | 提取 `event.item`，进入“先加载 item”分支 |
| 其他事件 | 直接返回 `None` |

针对 `AgentMessage`，它会遍历 `content` 中的 `Text` 条目进行匹配。

`matches` 闭包的拒绝条件如下：

- 文本为空。
- `sampled_text` 不存在。
- `items` 中未记录该 item ID。
- `origin.cancellation` 已取消。

如果以上检查通过，则构造 `AssistantTextCandidate`，并把 response_id 与 item_id 传入 Host 提供的匹配闭包。仅在匹配成功后构造 `MatchedAssistantText`。

```mermaid
sequenceDiagram
    participant Stream as "事件流"
    participant Timing as "TurnTimingState"
    participant Watches as "BoundMilestoneWatches"
    participant Capture as "MilestoneCapture"
    participant Report as "report::critical_path"
    participant Host as "Host 观察者"

    Stream->>Timing: match_published_assistant_text
    Timing->>Watches: 取得 assistant_text watch 与 sampled_text
    Timing->>Timing: 检查 item_id 是否在 samples 中
    Timing->>Timing: 检查响应是否已取消
    Timing->>Host: AssistantTextCandidate{text, response_id, item_id}
    Host-->>Timing: 匹配成功
    Timing->>Capture: 构造 MatchedAssistantText
    Capture->>Timing: capture(watch, now, path_at, source)
    Timing->>Timing: 设置 last_milestone_at 并校验抢占条件
    Timing->>Report: 计算 TurnCriticalPath
    Report-->>Timing: TurnCriticalPath
    Capture-->>Timing: MilestoneObservation
    Timing->>Watches: deliver 上报并取走 sampled_text
    Watches-->>Host: MilestoneObservation
```

**图表来源**
- [milestones.rs:202-247](file://codex-rs/core/src/turn_timing/milestones.rs#L202-L247)
- [milestones.rs:248-272](file://codex-rs/core/src/turn_timing/milestones.rs#L248-L272)

**本节来源**
- [milestones.rs:154-190](file://codex-rs/core/src/turn_timing/milestones.rs#L154-L190)
- [milestones.rs:202-247](file://codex-rs/core/src/turn_timing/milestones.rs#L202-L247)

## 时序与互斥保证

`MilestoneCapture::capture` 是第一个唯一拥有者。它在 `TurnProfileState` 的临界区完成以下判断：

| 条件 | 后果 |
|---|---|
| profile 已完成 | 丢弃观测 |
| `last_transition_at` 晚于 cutoff | 本次时间区间属于最近一次 phase 切换，跳过 |
| `last_milestone_at` 晚于 cutoff | 本次 cutoff 已被更早的里程碑占用，丢弃 |
| 取消令牌已取消 | 丢弃观测 |
| `watch.try_claim()` 失败 | 其他观察已抢占 |

只有全部通过后，才会把 `state.last_milestone_at` 写为 `cutoff`。这个写是“首观察者锁定”的关键点，保证同一时刻不会有两个 `AssistantText` 里程碑产出有效的 critical path。

由于 `BoundMilestoneWatches::deliver` 在投递前取出 `sampled_text`，即使 Host 端后续还收到相同 response 的内容，也不会再次消费该 origin。这一释放动作发生在汇报之后，避免过早清空导致同 response 内的多行输出丢失首个匹配窗口。

```mermaid
flowchart TD
    Enter["进入 capture"] --> Lock["读取 profile_state"]
    Lock --> CheckDone{"profile 已完成?"}
    CheckDone -->|是| Reject["返回 None"]
    CheckDone -->|否| CheckTransition{"transition 后仍未到 cutoff?"}
    CheckTransition -->|是| Reject
    CheckTransition -->|否| CheckMilestone{"已存在更近的 milestone?"}
    CheckMilestone -->|是| Reject
    CheckMilestone -->|否| CheckCancel{"cancellation 已取消?"}
    CheckCancel -->|是| Reject
    CheckCancel -->|否| TryClaim{"watch.try_claim?"}
    TryClaim -->|否| Reject
    TryClaim -->|是| Write["写入 last_milestone_at"]
    Write --> Path["path_at 并转换为 critical_path"]
    Path --> Emit["构造 MilestoneObservation"]
    Emit --> Return["返回观测值"]
    Reject --> ReturnFalse(["返回 None"])
```

**图表来源**
- [milestones.rs:67-103](file://codex-rs/core/src/turn_timing/milestones.rs#L67-L103)

**本节来源**
- [milestones.rs:67-103](file://codex-rs/core/src/turn_timing/milestones.rs#L67-L103)

## 观测结果构造与上报

`capture` 产生的 `MilestoneObservation` 包含：

- `thread_id`：来源会话线程。
- `turn_id`：轮次标识。
- `source`：`MilestoneSourceId::AssistantText`，携带 `response_id` 与 `item_id`。
- `cutoff`：捕获瞬间的 `Instant`。
- `elapsed`：从 turn 起点到 `cutoff` 的耗时。
- `critical_path`：经 `report::critical_path` 转换出的 `TurnCriticalPath`。

`report::critical_path` 的行为取决于 `capture_enabled` 与 profile 完整性：

| 条件 | 返回值 |
|---|---|
| 关闭 critical path 采集 | `Disabled` |
| `started_at` 缺失或路径缺失 | `Incomplete` 列表，可能包含 `MissingTurnStart` 或缺失原因 |
| 路径完整 | `Complete(TurnCriticalPathDurations)` |

`record_turn_profile_metrics` 会把 duration 和各组件耗时记录为 OTEL 指标，标签包含 `product_sku`、`reasoning_effort` 以及组件名，如 inference、auto_review、tools、user_wait、overhead、unknown。

测试 `round_b_cutoff_includes_round_a_and_joined_tool_work` 表明，第 90ms 的 assistant text 里程碑会得到截止时刻前的 sampling 累计和工具阻塞累计，而工具工作来自更早的 round A 及 join 阶段。

**本节来源**
- [milestones.rs:67-103](file://codex-rs/core/src/turn_timing/milestones.rs#L67-L103)
- [milestones.rs:254-272](file://codex-rs/core/src/turn_timing/milestones.rs#L254-L272)
- [report.rs:13-90](file://codex-rs/core/src/turn_timing/report.rs#L13-L90)

## 测试行为验证

`milestones_tests.rs` 覆盖了三条主要语义。

| 用例 | 验证重点 |
|---|---|
| `round_b_cutoff_includes_round_a_and_joined_tool_work` | 在 round B 切出 sampling 时捕获 milestone，elapsed 含 A 段与工具工作；完成后整体 critical path 合并正确 |
| `stale_and_cancelled_candidates_leave_the_second_source_available` | 被抢占、已取消、时间回退或 profile 失效的场景应返回 `None`；`UnsupportedOperation` 等未完成原因应透传到新的候选观测 |
| `capture_disabled_still_records_elapsed_time` | 禁用采集时仍应返回 `Disabled` 且保持 elapsed |

`bind_watches` 帮助函数创建包含 `assistant_text` 与 `direct_apps_tool_start` 的注册表，并在测试内通过 `MilestoneCapture::new` 建立带 `ThreadId` 与 turn_id 的捕获器。`breakdown` 辅助函数构造期望的 `TurnCriticalPath::Complete`，便于断言 elapsed 与 components。

需要注意的是，示例测试只显式设置了 profiling start、begin_sampling、end_phase 等方法；它没有调用 `track_sampled_text`。因此这些用例验证的是 `MilestoneCapture::capture` 与 `report::critical_path` 的组合行为，而非完整的 `SampledTextScope` 流程。

**本节来源**
- [milestones_tests.rs:1-174](file://codex-rs/core/src/turn_timing/milestones_tests.rs#L1-L174)

## 故障排查

| 现象 | 可能原因 | 检查要点 |
|---|---|---|
| AssistantText 从未上报 | Host 未注册 `assistant_text` 观察器 | 查看 `bind_milestone_watches` 注册内容与 `track_sampled_text` 返回值 |
| 有 sample 但没有观测 | `item_id` 未在 canonical item 中注册 | 确认 `remember_sampled_assistant_item` 调用了对应 final turn item |
| 相同 response 多次上报 | 观测已被抢占，但 `source` 不同 | 检查 `MilestoneCapture` 是否在同一 cutoff 命中多个 watch |
| cutoff 早于上次 phase 切换 | `last_transition_at` 阻断 | 确认 milestone 时间与 `end_phase` 边界顺序 |
| cutoff 早于上次 milestone | `last_milestone_at` 抢占 | 确认这是同一 cutoff 的第二次请求 |
| 所有观测为 `Disabled` | critical path 采集被关闭 | 检查 `capture_enabled` 与 `enable_critical_path` 调用时机 |
| 观测为 `Incomplete` | 缺少 turn start 或未分类原因 | 查看 `incomplete_reasons` 与 `missing_turn_start` 逻辑 |

建议在出现持续无观测时打印：`assistant_text` 是否可用、`sampled_text` 是否初始化、item_id 是否落入 `SampledTextResponse.items`、cancellation 是否提前被置位。

**本节来源**
- [milestones.rs:67-190](file://codex-rs/core/src/turn_timing/milestones.rs#L67-L190)
- [report.rs:13-62](file://codex-rs/core/src/turn_timing/report.rs#L13-L62)

## 关联说明

- **W107 对话转录视图**：本小节的 `MilestoneObservation` 提供 transcript 所需的第一条 assistant text 里程碑时间戳。视图可从 `cutoff` 推导首次文本出现位置，从 `source.response_id` 关联 response，从 `source.item_id` 关联具体转录条目。
- **tool milestone 与 assistant text 互斥**：`try_claim` 与 `last_milestone_at` 保证了同一 cutoff 只能产生一条有效里程碑。因此助手文本 milestone 不会影响其他 watch 在更晚 cutoff 上的生效。
- **性能特征**：item 去重使用 `HashSet<String>`；每次候选匹配最多遍历消息内容的 `Text` 片段。文本为空或不属于已知 item 会在早期排除，避免昂贵谓词计算。
- **扩展建议**：如需支持更多里程碑类型，应在 `TurnMilestoneWatches` 上增加新的 watch，并在 `bind_milestone_watches` 的通用注册路径中保持一致生命周期。

**本节来源**
- [milestones.rs:1-279](file://codex-rs/core/src/turn_timing/milestones.rs#L1-L279)
- [report.rs:1-90](file://codex-rs/core/src/turn_timing/report.rs#L1-L90)