# 输入来源归因与 MTP 握手

<cite>
**本文档引用的文件**
- [input_origin.rs](file://codex-rs/core/src/session/input_origin.rs)
- [turn_context.rs](file://codex-rs/core/src/session/turn_context.rs)
- [turn.rs](file://codex-rs/core/src/session/turn.rs)
- [realtime_handoff.rs](file://codex-rs/core/src/session/realtime_handoff.rs)
- [transcript_tail.rs](file://codex-rs/core/src/realtime_conversation/transcript_tail.rs)
- [mcp_tool_call.rs](file://codex-rs/core/src/mcp_tool_call.rs)
- [lifecycle.rs](file://codex-rs/core/src/tools/lifecycle.rs)
- [tool_lifecycle.rs](file://codex-rs/ext/extension-api/src/contributors/tool_lifecycle.rs)
- [step_context.rs](file://codex-rs/core/src/session/step_context.rs)
- [mod.rs](file://codex-rs/core/src/session/mod.rs)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [关键组件分析](#关键组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言

本文档围绕 `codex-rs/core` 中「输入来源归因」这一新增特性展开，说明从实时对话（Realtime Conversation）侧收到的转录文本如何被安全地标记为语音或打字输入来源，并在后续工具调用（MCP / MTP）生命周期钩子中将该归属信息暴露给扩展插件。主题对应 W067“Agent 生命周期管理”下的一个独立小节，同时可嵌入到 W034 Hook 开发指南中供插件开发者参考。

在技术层面，本主题涉及的代码由三个层次组成：

- **声明层**：`InputOrigin` 枚举（`Accepted` / `Transcript`）与 `NativeRealtimeOrigin`（`Typed` / `Voice { media_call_id }` / `Ambiguous`）。
- **归因写入层**：`voice_origin()`、`record()`，在 turn 历史的互斥锁下完成归属决策。
- **消费层**：`for_tools()` 产出 `NativeRealtimeOrigin`，经 `StepContext`、`SamplingInput`、`McpToolContext::with_native_realtime_origin` 一路透传到 MCP 工具的 `on_tool_start` 等生命周期回调。

## 项目结构定位

本节关注本次文档涉及的源文件及其所属的子系统边界。

```mermaid
graph TB
    subgraph "会话层 session"
        IO["input_origin.rs<br/>InputOrigin 声明与 record/for_tools"]
        MOD["session/mod.rs<br/>公开 InputOrigin 并构造 Accepted"]
        HANDOFF["realtime_handoff.rs<br/>handoff 接受时写入 transcript 归属"]
        TURN["session/turn.rs<br/>SamplingInput 用 for_tools 产出 origin"]
        STEPCTX["step_context.rs<br/>native_realtime_origin 字段"]
        TINPUT["session/turn_input.rs<br/>user_authorization 计算 voice_origin"]
    end

    subgraph "实时对话 realtime_conversation"
        TT["transcript_tail.rs<br/>transcript 记录点"]
    end

    subgraph "工具与扩展 tools & extension-api"
        MAPI["mcp_tool_call.rs<br/>with_native_realtime_origin 注入"]
        LIFECYCLE["tools/lifecycle.rs<br/>on_tool_start 转发 McpToolContext"]
        EXTAPI["extension-api/tool_lifecycle.rs<br/>McpToolContext 与 NativeRealtimeOrigin 定义"]
    end

    IO --> MOD
    MOD --> TURN
    HANDOFF --> IO
    TT --> IO
    TINPUT --> MOD
    TURN --> STEPCTX
    STEPCTX --> MAPI
    MAPI --> LIFECYCLE
    LIFECYCLE --> EXTAPI
    EXTAPI -.->|定义| IO
```

**图表来源**
- [input_origin.rs:1-59](file://codex-rs/core/src/session/input_origin.rs#L1-L59)
- [mod.rs:315-330](file://codex-rs/core/src/session/mod.rs#L315-L330)
- [realtime_handoff.rs:510-530](file://codex-rs/core/src/session/realtime_handoff.rs#L510-L530)
- [transcript_tail.rs:1-70](file://codex-rs/core/src/realtime_conversation/transcript_tail.rs#L1-L70)
- [turn.rs:2120-2135](file://codex-rs/core/src/session/turn.rs#L2120-L2135)
- [step_context.rs:40-45](file://codex-rs/core/src/session/step_context.rs#L40-L45)
- [mcp_tool_call.rs:520-560](file://codex-rs/core/src/mcp_tool_call.rs#L520-L560)
- [lifecycle.rs:1-120](file://codex-rs/core/src/tools/lifecycle.rs#L1-L120)
- [tool_lifecycle.rs:60-160](file://codex-rs/ext/extension-api/src/contributors/tool_lifecycle.rs#L60-L160)

**本节来源**
- [input_origin.rs:1-59](file://codex-rs/core/src/session/input_origin.rs#L1-L59)
- [turn_context.rs:1-200](file://codex-rs/core/src/session/turn_context.rs#L1-L200)
- [mod.rs:315-330](file://codex-rs/core/src/session/mod.rs#L315-L330)

## 核心组件

### InputOrigin 枚举

`InputOrigin` 是本轮（turn）历史中的“已确认输入来源”，只有两个有效状态：

| 变体 | 语义 | 对工具调用的影响 |
| --- | --- | --- |
| `Accepted(NativeRealtimeOrigin)` | 已通过 handoff 接受（accept），可以授权工具 | 直接返回底层 `source()` |
| `Transcript(NativeRealtimeOrigin)` | 仅转录内容，不能单独授权工具 | 降级为 `Ambiguous` |

此外提供常量 `UNKNOWN`，其内部值为 `Accepted(NativeRealtimeOrigin::Ambiguous)`，用于没有可识别来源的场景（例如钩子中以未知来源写入历史记录）。

`transcript(media_call_id)` 是一个便捷的工厂方法，它把传入的媒体调用标识再次封装进 `voice_origin()`，从而得到受检后的 `NativeRealtimeOrigin`。

**本节来源**
- [input_origin.rs:1-59](file://codex-rs/core/src/session/input_origin.rs#L1-L59)

### voice_origin() 校验规则

`voice_origin()` 将可选的 `media_call_id` 映射为 `NativeRealtimeOrigin`，判定规则如下：

- 必须是 `Some`；
- 非空字符串；
- 长度不超过 256；
- 所有字节均为 ASCII 字母数字、连字符 `-` 或下划线 `_`。

任一条件不满足即回退为 `Ambiguous`。这种“白名单式字节校验 + 上限截断”的方式防止攻击者通过异常字符串污染扩展上下文。

**本节来源**
- [input_origin.rs:6-24](file://codex-rs/core/src/session/input_origin.rs#L6-L24)
- [tool_lifecycle.rs:60-85](file://codex-rs/ext/extension-api/src/contributors/tool_lifecycle.rs#L60-L85)

### record() 的“提升”语义

`record(self, turn: &TurnContext)` 是归因写入的核心，它需要在其调用方持有 history 锁的前提下执行。其逻辑要点：

1. 读取 turn 上已有的 `InputOrigin`（可能来自更早的一次写入）。
2. 若已存在且新来源的 `source()` 与已有来源**不同** → 统一置为 `UNKNOWN`（冲突即放弃信任）。
3. 若已有值就是 `Accepted` → 直接 `return`，不再覆盖（接受态优先）。
4. 其他情况（已有 `Transcript` 或不存在）→ 插入当前值。

因此，“转录输入能否提升为 Accepted”的关键在于：**只要已经有一次手控接受的来源，无论 Transcript 后到达与否，都不会被覆盖；而一旦两者来源冲突，则整体降为 UNKNOWN**。

**本节来源**
- [input_origin.rs:38-51](file://codex-rs/core/src/session/input_origin.rs#L38-L51)

### for_tools() 的工具可见面

`for_tools(turn)` 只读地取出最终归属：

- 若为 `Accepted(_)` → 克隆底层的 `NativeRealtimeOrigin`（可能是 `Typed`、`Voice{...}` 或 `Ambiguous`）；
- 若为 `Transcript(_)` 或不存在 → 返回 `Ambiguous`。

也就是说，**纯转录内容不会让工具拿到 `Voice` 身份**，必须由手控 accept 或明确的用户消息路径将其提升至 `Accepted`。

**本节来源**
- [input_origin.rs:53-59](file://codex-rs/core/src/session/input_origin.rs#L53-L59)

## 架构总览

下图展示了从一条语音转录进入轮次、再到 MCP 工具调用时暴露来源的完整链路。

```mermaid
sequenceDiagram
    participant RTC as "实时对话<br/>transcript_tail.rs"
    participant TURN as "会话会话/turn.rs"
    participant IO as "InputOrigin<br/>input_origin.rs"
    participant STEPC as "StepContext"
    participant MCP as "mcp_tool_call.rs"
    participant LIFE as "tools/lifecycle.rs"
    participant EXT as "extension-api<br/>McpToolContext"

    RTC->>IO: InputOrigin::transcript(media_call_id)
    IO->>IO: voice_origin() 校验 media_call_id
    IO-->>RTC: transcript(checked origin)
    RTC->>TURN: record_input_item(...)
    TURN->>IO: Accepted(origin).record(turn)
    Note over TURN,IO: 在 history 锁下判定是否提升为 Accepted
    TURN->>STEPC: native_realtime_origin = for_tools(turn)
    STEPC->>MCP: with_native_realtime_origin(call_id, origin)
    MCP->>EXT: McpToolContext 携带 (call_id, origin)
    EXT->>LIFE: on_tool_start 回调 McpToolContext
    LIFE-->>EXT: 插件可读取 native_realtime_origin()
```

**图表来源**
- [transcript_tail.rs:60-70](file://codex-rs/core/src/realtime_conversation/transcript_tail.rs#L60-L70)
- [input_origin.rs:30-59](file://codex-rs/core/src/session/input_origin.rs#L30-L59)
- [turn.rs:2120-2135](file://codex-rs/core/src/session/turn.rs#L2120-L2135)
- [mcp_tool_call.rs:520-560](file://codex-rs/core/src/mcp_tool_call.rs#L520-L560)
- [lifecycle.rs:20-110](file://codex-rs/core/src/tools/lifecycle.rs#L20-L110)
- [tool_lifecycle.rs:80-160](file://codex-rs/ext/extension-api/src/contributors/tool_lifecycle.rs#L80-L160)

## 关键组件分析

### 输入写入侧：accepted 与 transcript 的两条通路

`InputOrigin` 的实际写入发生在两条路径上：

1. **显式用户消息路径**：`session/mod.rs` 中向 `record_prepared_items(...)` 传入 `InputOrigin::Accepted(metadata.native_realtime_origin)`，把模型侧的 `native_realtime_origin` 作为已确认来源。这适用于通过普通接口提交的用户消息，其来源由上层构造。
2. **handoff 接受路径**：`realtime_handoff.rs` 在将转录记录持久化并结束 handoff 前，对活跃任务转发的 `turn_context` 调用 `InputOrigin::transcript(media_call_id).record(&task.turn_context)`。注意这里写入的是 `Transcript` 而非 `Accepted`——转录本身不被视为已授权来源。

与此同时，`transcript_tail.rs` 也通过 `InputOrigin::transcript(media_call_id)` 记录一段实时转录块。这些记录发生在“推断之外”的路径上，因此它们必须遵守“转录不授权”的规则。

`turn_input.rs` 中还有一条基于 `realtime_admission` 的计算路径：当收到 host 的 `admission.media_call_id` 时，通过 `super::input_origin::voice_origin(admission.media_call_id)` 得到 `NativeRealtimeOrigin`，并与 `UserInputOrigin::from_turn_trigger(request.start.turn_trigger.as_deref())` 一起写入 `metadata`。这是“特定 host attest 媒体调用”的来源解析入口。

```mermaid
flowchart TD
    Start(["写入 InputOrigin"]) --> Where{"写入位置"}

    Where -->|"用户消息"| UserMsg["session/mod.rs<br/>Accepted(native_realtime_origin)"]
    Where -->|"handoff 持久化前"| Handoff["realtime_handoff.rs<br/>InputOrigin::transcript(media_call_id).record(...)"]
    Where -->|"转录块记录"| Tail["transcript_tail.rs<br/>InputOrigin::transcript(media_call_id)"]

    UserMsg --> Record["IO.record()"]
    Handoff --> Record
    Tail --> Record

    Record --> HasExisting{"turn 上已有 InputOrigin?"}
    HasExisting -->|"否"| InsertNew["insert(next)"]
    HasExisting -->|"是"| SameSource{"source() 相同?"}
    SameSource -->|"否"| Unknown["置为 UNKNOWN"]
    SameSource -->|"是"| AlreadyAccepted{"已经是 Accepted?"}
    AlreadyAccepted -->|"是"| Skip["直接 return"]
    AlreadyAccepted -->|"否"| InsertNew

    InsertNew --> Final["等待 for_tools 消费"]
    Unknown --> Final
    Skip --> Final
```

**图表来源**
- [mod.rs:6486-6500](file://codex-rs/core/src/session/mod.rs#L6486-L6500)
- [realtime_handoff.rs:518-530](file://codex-rs/core/src/session/realtime_handoff.rs#L518-L530)
- [transcript_tail.rs:60-70](file://codex-rs/core/src/realtime_conversation/transcript_tail.rs#L60-L70)
- [input_origin.rs:38-51](file://codex-rs/core/src/session/input_origin.rs#L38-L51)

**本节来源**
- [mod.rs:6480-6500](file://codex-rs/core/src/session/mod.rs#L6480-L6500)
- [realtime_handoff.rs:518-530](file://codex-rs/core/src/session/realtime_handoff.rs#L518-L530)
- [transcript_tail.rs:60-70](file://codex-rs/core/src/realtime_conversation/transcript_tail.rs#L60-L70)
- [input_origin.rs:38-59](file://codex-rs/core/src/session/input_origin.rs#L38-L59)

### 消费侧：from TurnContext 到 McpToolContext

消费路径分三步：

1. **`SamplingInput::capture`**：`session/turn.rs` 在发起采样请求时读取 `InputOrigin::for_tools(turn)`，保存到 `SamplingInput.native_realtime_origin`，从而使每一次尝试都绑定到同一份历史归属。
2. **`StepContext` 传递**：`step_context.rs` 中有一个 `native_realtime_origin: codex_extension_api::NativeRealtimeOrigin` 字段，采样阶段把它向下传递。
3. **`McpToolContext::with_native_realtime_origin`**：`mcp_tool_call.rs` 在构造 MCP 工具上下文时，以 `(call_id, step_context.native_realtime_origin)` 调用 `with_native_realtime_origin`，将调用 ID 与来源一并快照到 `McpToolContext`。随后 `tools/lifecycle.rs` 的 `notify_tool_start` 将 `McpToolContext` 传给扩展插件的 `on_tool_start`。

至此，插件可在 `McpToolContext.native_realtime_origin()` 中获取到 `(call_id, origin)` 二元组，并通过 `origin` 区分三种来源：

| `NativeRealtimeOrigin` | 含义 | 插件典型判断 |
| --- | --- | --- |
| `Typed` | 明确的类型化输入（例如键入的消息、函数调用输出） | 允许常规工具调用 |
| `Voice { media_call_id }` | 经过 host attest 的媒体调用语音输入 | 限制工具使用范围或要求额外确认 |
| `Ambiguous` | 无法确定来源（纯转录、冲突、未知来源钩子写入） | 拒绝或走审查流程 |

**本节来源**
- [turn.rs:2120-2135](file://codex-rs/core/src/session/turn.rs#L2120-L2135)
- [step_context.rs:40-45](file://codex-rs/core/src/session/step_context.rs#L40-L45)
- [mcp_tool_call.rs:520-560](file://codex-rs/core/src/mcp_tool_call.rs#L520-L560)
- [lifecycle.rs:20-110](file://codex-rs/core/src/tools/lifecycle.rs#L20-L110)
- [tool_lifecycle.rs:80-160](file://codex-rs/ext/extension-api/src/contributors/tool_lifecycle.rs#L80-L160)

### 类关系图

```mermaid
classDiagram
    class InputOrigin {
        <<enum>>
        Accepted
        Transcript
        +const UNKNOWN : Self
        +transcript(media_call_id) Self
        -source() &NativeRealtimeOrigin
        +record(turn) void
        +for_tools(turn) NativeRealtimeOrigin
    }

    class NativeRealtimeOrigin {
        <<enum>>
        Typed
        Voice
        Ambiguous
    }

    class McpToolContext {
        -tool
        -source
        -native_realtime_origin : Option~(String, NativeRealtimeOrigin)~
        -plugin_id : Option~String~
        +with_native_realtime_origin(call_id, origin) Self
        +native_realtime_origin() Option~(&str, &NativeRealtimeOrigin)~
        +tool_info() McpToolInfo
        +source() McpToolSource
    }

    class SamplingInput {
        -history
        -native_realtime_origin : NativeRealtimeOrigin
        +capture(session, turn) Self
    }

    class StepContext {
        +native_realtime_origin : NativeRealtimeOrigin
    }

    InputOrigin --> NativeRealtimeOrigin : "包含"
    McpToolContext --> NativeRealtimeOrigin : "携带于 tuple"
    SamplingInput --> StepContext : "读取 native_realtime_origin"
```

**图表来源**
- [input_origin.rs:20-59](file://codex-rs/core/src/session/input_origin.rs#L20-L59)
- [tool_lifecycle.rs:60-160](file://codex-rs/ext/extension-api/src/contributors/tool_lifecycle.rs#L60-L160)
- [turn.rs:2120-2135](file://codex-rs/core/src/session/turn.rs#L2120-L2135)
- [step_context.rs:40-45](file://codex-rs/core/src/session/step_context.rs#L40-L45)

## 依赖关系分析

- `input_origin.rs` 直接依赖 `TurnContext`（用于 `record`/`for_tools` 的存取）和 `codex_extension_api::NativeRealtimeOrigin`。
- `session/mod.rs` 重新导出 `InputOrigin`，并把 `UserInputMetadata.native_realtime_origin` 转为 `Accepted`。
- `realtime_handoff.rs` 与 `transcript_tail.rs` 消费 `InputOrigin::transcript` 作为“只读来源”的锚点。
- `session/turn_input.rs` 在 user authorization 阶段通过 `voice_origin(admission.media_call_id)` 得到 `NativeRealtimeOrigin`。
- `session/turn.rs` 的 `SamplingInput` 用 `for_tools` 产出最终来源，供 `run_sampling_request` 下发给模型。
- `mcp_tool_call.rs` 把来源包装进 `McpToolContext`，再由 `tools/lifecycle.rs` 分发给扩展回调。

```mermaid
graph LR
    IO["input_origin.rs"] --> TC["turn_context.rs"]
    IO --> EXTAPI["extension-api/tool_lifecycle.rs"]
    MOD["session/mod.rs"] --> IO
    HANDOFF["realtime_handoff.rs"] --> IO
    TT["transcript_tail.rs"] --> IO
    TINPUT["session/turn_input.rs"] --> IO
    TURN["session/turn.rs"] --> IO
    TURN --> STEPCTX["step_context.rs"]
    STEPCTX --> MCP["mcp_tool_call.rs"]
    MCP --> LIFE["tools/lifecycle.rs"]
    LIFE --> EXTAPI
```

**图表来源**
- [input_origin.rs:1-5](file://codex-rs/core/src/session/input_origin.rs#L1-L5)
- [mod.rs:315-330](file://codex-rs/core/src/session/mod.rs#L315-L330)
- [realtime_handoff.rs:518-530](file://codex-rs/core/src/session/realtime_handoff.rs#L518-L530)
- [transcript_tail.rs:1-10](file://codex-rs/core/src/realtime_conversation/transcript_tail.rs#L1-L10)
- [turn.rs:2120-2135](file://codex-rs/core/src/session/turn.rs#L2120-L2135)
- [mcp_tool_call.rs:520-560](file://codex-rs/core/src/mcp_tool_call.rs#L520-L560)
- [lifecycle.rs:1-30](file://codex-rs/core/src/tools/lifecycle.rs#L1-L30)

**本节来源**
- [input_origin.rs:1-59](file://codex-rs/core/src/session/input_origin.rs#L1-L59)
- [turn.rs:2120-2135](file://codex-rs/core/src/session/turn.rs#L2120-L2135)
- [mcp_tool_call.rs:520-560](file://codex-rs/core/src/mcp_tool_call.rs#L520-L560)

## 性能考量

- `voice_origin()` 只做一次线性扫描（`bytes().all(...)`），开销与 `media_call_id` 长度线性相关，上限被硬编码为 256，因此在极端情况下也是常数额外开销。
- `record()` 对 `turn.extension_data` 做一次查找与可能的插入。由于 `extension_data` 是 `ArcSwap` 风格的共享数据结构，且只在 `history` 锁范围内调用，避免了对热路径的锁竞争。
- `for_tools()` 只在模型采样前被读取一次（见 `SamplingInput::capture`），`clone()` 的代价仅为拷贝一个小枚举（含最多 256 字节的 `media_call_id`），非常廉价。
- 真正的风险点是“误判为 `Ambiguous`”。任何非预期来源都会直接降级为不可信，属于防御性失效，而不是崩溃或泄漏——这一点在“失败安全”设计上值得肯定。

[本节为通用性能指导，不涉及具体文件分析]

## 故障排查指南

常见问题及定位方式：

| 现象 | 可能原因 | 定位位置 |
| --- | --- | --- |
| 语音输入的 `Voice { media_call_id }` 变成 `Ambiguous` | `media_call_id` 为空、超长、含非法字符（如 `/`、`@`、中文） | `input_origin.rs` 的 `voice_origin()` |
| 已记录的 `Accepted` 被意外清掉 | 同一 turn 内先后出现不同来源的 `Transcript`，触发冲突逻辑 | `input_origin.rs` 的 `record()` |
| 工具侧始终看到 `Ambiguous` | 只写入了 `Transcript`，未被提升到 `Accepted` | `for_tools()`；检查是否有 `Accepted` 写入路径 |
| 钩子中的 `native_realtime_origin` 为 `None` | 钩子以 `InputOrigin::UNKNOWN` 写入，未经历正常 turn 采样链路 | `hook_runtime.rs` 中的 `InputOrigin::UNKNOWN` 使用处 |
| 恢复（resume/recover）的轮次来源不正确 | 应在发布恢复轮次前完成写入，文档注释明确要求“在 history 锁下或发布恢复轮次前” | `record()` 方法注释 |

建议的检查顺序：先确认 `media_call_id` 的合法性（`voice_origin` 校验），再检查是否存在来源冲突导致回退为 `UNKNOWN`，最后确认消费端是否正确读取 `McpToolContext.native_realtime_origin()`。

**本节来源**
- [input_origin.rs:6-24](file://codex-rs/core/src/session/input_origin.rs#L6-L24)
- [input_origin.rs:38-51](file://codex-rs/core/src/session/input_origin.rs#L38-L51)
- [hook_runtime.rs:856-860](file://codex-rs/core/src/hook_runtime.rs#L856-L860)

## 结论

`InputOrigin` 以最小成本实现了“转录不授权、手控才可信”的来源治理模型：`Transcript` 负责“记录是谁说的”，`Accepted` 负责“确认可以信任这次输入”，二者在 history 锁下做冲突仲裁，最终以 `for_tools()` 收敛为一个安全的 `NativeRealtimeOrigin`。这条链路与 `StepContext`、`McpToolContext` 无缝对接，使 MCP/MTP 生命周期钩子能够准确区分打字输入、宿主 attest 语音输入与含糊输入，进而支持细粒度的权限与审计策略。对 W067“Agent 生命周期管理”而言，这是“输入 → 归属 → 工具调用”全链路中最关键的跨阶段数据桥；对 W034 Hook 开发指南而言，它是插件编写来源感知行为的基础数据类型。

[本节为总结性内容，不涉及具体文件分析]