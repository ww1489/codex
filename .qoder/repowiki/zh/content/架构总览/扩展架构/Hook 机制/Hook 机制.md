# Hook 机制

<cite>
**本文引用的文件**   
- [hooks/lib.rs](file://codex-rs/hooks/src/lib.rs)
- [hooks/events/model_request.rs](file://codex-rs/hooks/src/events/model_request.rs)
- [hooks/events/pre_tool_use.rs](file://codex-rs/hooks/src/events/pre_tool_use.rs)
- [hooks/events/permission_request.rs](file://codex-rs/hooks/src/events/permission_request.rs)
- [hooks/events/session_start.rs](file://codex-rs/hooks/src/events/session_start.rs)
- [hooks/events/session_end.rs](file://codex-rs/hooks/src/events/session_end.rs)
- [hooks/engine/mod.rs](file://codex-rs/hooks/src/engine/mod.rs)
- [hooks/engine/dispatcher.rs](file://codex-rs/hooks/src/engine/dispatcher.rs)
- [hooks/engine/matcher.rs](file://codex-rs/hooks/src/engine/matcher.rs)
- [hooks/environment.rs](file://codex-rs/hooks/src/environment.rs)
- [hooks/context.rs](file://codex-rs/hooks/src/context.rs)
- [hooks/output_spill.rs](file://codex-rs/hooks/src/output_spill.rs)
- [mcp_runtime_refresh.rs](file://codex-rs/analytics/src/mcp_runtime_refresh.rs)
- [analytics/lib.rs](file://codex-rs/analytics/src/lib.rs)
- [session/mcp_refresh.rs](file://codex-rs/core/src/session/mcp_refresh.rs)
- [guardian_context/subagent_reply.rs](file://codex-rs/guardian-context/src/subagent_reply.rs)
- [guardian_context/audio_transcripts.rs](file://codex-rs/guardian-context/src/audio_transcripts.rs)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与资源特性](#性能与资源特性)
8. [Hook 配置、匹配与执行顺序](#hook-配置匹配与执行顺序)
9. [环境变量注入与输出处理](#环境变量注入与输出处理)
10. [宿主协作与转录证据](#宿主协作与转录证据)
11. [MCP Runtime 刷新遥测事件](#mcp-runtime-刷新遥测事件)
12. [Hook 开发指南](#hook-开发指南)
13. [调试技巧](#调试技巧)
14. [错误处理、状态持久化与回滚](#错误处理状态持久化与回滚)
15. [故障排查](#故障排查)
16. [结论](#结论)

## 引言
Codex CLI 的 Hook 机制为 Codex 的执行生命周期提供可插拔扩展点。它允许在模型请求前后、工具调用前后、权限审批、会话启动和结束、子代理生命周期以及中断等关键位置插入自定义逻辑。Hook 既可以是外部命令，也可以是 MCP 工具；既可同步执行以改变控制流，也可异步执行用于观测或清理。

该文档聚焦于 Hook 系统的设计原理、事件类型、匹配规则、执行模型、上下文传递、配置语法、环境变量、输出处理、宿主侧额外证据注入、MCP runtime 刷新遥测、开发指南、调试方法、性能优化、状态持久化和错误恢复策略。

## 项目结构
Hook 能力主要由 `codex-rs/hooks` 模块实现，并与其他子系统协作：
- `events`：定义各 Hook 事件的输入、输出和领域语义。
- `engine`：负责发现、调度、匹配、运行和汇总 Hook。
- `schema`：生成每个 Hook 命令的 JSON Schema 与 fixture。
- `environment`：描述环境绑定的 Hook 来源和执行接口。
- `output_spill`：对超出预算的 Hook 输出进行落盘与截断。
- `context`：暴露给模型的 Hook 附加上下文。
- `registry`、`declarations`、`config_rules`、`mcp`、`types`：注册表、声明、配置规则、MCP 封装和通用类型。

同时，Hook 机制产出 HookRunFact（经 `facts::HookRunFact`），并在托管环境中把 Hook 结果上传到应用服务器；Guardian 上下文层向被审查 Agent 追加两条独立证据流：加密子代理回复包装和音频转写；Analytics 层则记录 MCP runtime 刷新遥测。

```mermaid
graph TB
    Core["Codex 核心流程"] --> Engine["Hooks 引擎<br/>ClaudeHooksEngine"]
    Engine --> Dispatcher["调度器<br/>select_handlers / execute_handlers"]
    Engine --> Events["事件处理器<br/>pre/post tool use、session start/end 等"]
    Events --> Common["公共逻辑<br/>matcher、序列化失败、追加上下文"]
    Dispatcher --> Matcher["匹配器<br/>All/Exact/Regex"]
    Dispatcher --> CommandRunner["命令执行器"]
    Dispatcher --> McpRunner["MCP 工具执行器"]
    Events --> OutputSpill["输出溢出处理"]
    Events --> Context["HookContext"]
    Engine --> Environment["EnvironmentHookSource/Executor"]
    Guardian["Guardian 上下文"] --> SubAgentReply["subagent_reply<br/>FunctionCallOutput(guardian)"]
    Guardian --> AudioTranscript["audio_transcripts<br/>ConversationTranscriptEntry"]
    Analytics["Analytics 层"] --> RefreshEvent["McpRuntimeRefreshEvent"]
    Hooks --> Facts["HookRunFact / HookCompletedEvent"]
```

**图示来源**
- [hooks/engine/mod.rs:201-571](file://codex-rs/hooks/src/engine/mod.rs#L201-L571)
- [hooks/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)
- [hooks/engine/matcher.rs:1-49](file://codex-rs/hooks/src/engine/matcher.rs#L1-L49)
- [hooks/output_spill.rs:1-135](file://codex-rs/hooks/src/output_spill.rs#L1-L135)
- [hooks/environment.rs:1-35](file://codex-rs/hooks/src/environment.rs#L1-L35)
- [hooks/context.rs:1-18](file://codex-rs/hooks/src/context.rs#L1-L18)
- [analytics/lib.rs:89-89](file://codex-rs/analytics/src/lib.rs#L89-L89)
- [guardian_context/subagent_reply.rs:1-77](file://codex-rs/guardian-context/src/subagent_reply.rs#L1-L77)
- [guardian_context/audio_transcripts.rs:1-48](file://codex-rs/guardian-context/src/audio_transcripts.rs#L1-L48)

## 核心组件
- **Hook 事件集合**：包括 `PreModelRequest`、`PostModelRequest`、`PreToolUse`、`PermissionRequest`、`PostToolUse`、`PreCompact`、`PostCompact`、`SessionStart`、`SessionEnd`、`UserPromptSubmit`、`SubagentStart`、`SubagentStop`、`Stop`、`Interrupt`。其中部分事件支持 matcher 字段参与匹配。
- **引擎层**：`ClaudeHooksEngine` 持有已发现的 handler 列表、hook 条目清单、警告、命令运行时和 MCP 执行器。它对外暴露 preview 和 run 方法，将具体事件委托给 `events/*`。
- **调度层**：`dispatcher::select_handlers` 按事件名和 matcher 选择 handler；`execute_handlers` 统一串行或异步执行，并汇总完成结果。
- **匹配器**：支持三种模式：全匹配、精确多值匹配和正则表达式匹配。
- **事件处理器**：每个事件定义自己的请求结构体、输出结构和解析函数，统一通过 `dispatcher` 执行。
- **环境与输出**：环境绑定来源和 CWD；输出溢出处理将大文本写入临时目录并提供预览。
- **HookRunFact**：每次 Hook 运行会生成结构化事实，供上层记录与上报。
- **Guardian 上下文新增证据**：加密子代理回复和音频转录作为独立证据注入被审查 Agent。
- **MCP runtime 刷新遥测**：由 `McpRuntimeRefreshEvent` 描述成功刷新后的原因标签与时间戳。

**章节来源**
- [hooks/lib.rs:1-143](file://codex-rs/hooks/src/lib.rs#L1-L143)
- [hooks/engine/mod.rs:201-571](file://codex-rs/hooks/src/engine/mod.rs#L201-L571)

## 架构总览
Hook 系统采用“事件驱动 + 处理器链”架构。核心流程如下：
1. 上游触发某个 Hook 事件。
2. 引擎根据事件名筛选 handler。
3. 如果事件需要 matcher，则使用当前上下文构造匹配输入（如工具名、会话来源、子代理类型）。
4. 调度器并行或串行执行匹配到的 handler。
5. 每个 handler 的输出被解析为结构化结果和转录日志。
6. 控制型事件聚合多个 handler 的结果，决定继续、阻止、停止或决策。
7. 非控制型事件仅记录运行摘要和诊断信息。
8. HookRunFact 被构造并上报，HookCompletedEvent 用于状态持久化。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Engine as "Hooks 引擎"
    participant Select as "选择处理器"
    participant Exec as "执行处理器"
    participant Handler as "用户或 MCP 处理器"
    participant Spill as "输出溢出处理"
    participant Facts as "HookRunFact"

    Caller->>Engine: 触发 Hook 事件
    Engine->>Select: select_handlers(事件名, 匹配输入)
    Select-->>Engine: 匹配的处理器列表
    Engine->>Exec: execute_handlers(输入, cwd, turn_id)
    loop 逐个处理器
        Exec->>Handler: 执行命令或 MCP 工具
        Handler-->>Exec: 退出码、stdout、stderr、错误
        Exec->>Exec: 解析完成结果
    end
    Exec-->>Engine: 汇总运行摘要和控制结果
    Engine->>Spill: 必要时溢出大输出
    Engine->>Facts: 构造并上报 HookRunFact
    Spill-->>Engine: 截断预览或完整路径
    Engine-->>Caller: 返回 Hook 结果
```

**图示来源**
- [hooks/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)
- [hooks/events/pre_tool_use.rs:1-200](file://codex-rs/hooks/src/events/pre_tool_use.rs#L1-L200)
- [hooks/output_spill.rs:1-135](file://codex-rs/hooks/src/output_spill.rs#L1-L135)
- [hooks/lib.rs:1-143](file://codex-rs/hooks/src/lib.rs#L1-L143)

## 详细组件分析

### Hook 事件类型与职责
Hook 事件分为控制型与非控制型两类：
- **模型请求观察型**：`PreModelRequest`、`PostModelRequest`。它们主要用于观测模型请求的生命周期，输出不会作为控制指令解释。
- **工具调用型**：`PreToolUse`、`PermissionRequest`、`PostToolUse`。`PreToolUse` 可重写工具输入、阻止执行并追加模型上下文；`PermissionRequest` 可在审批前给出 allow/deny 决策；`PostToolUse` 收集工具执行结果反馈。
- **会话生命周期型**：`SessionStart`、`SessionEnd`。`SessionStart` 可用于初始化、拦截启动来源或子代理启动；`SessionEnd` 用于清理。
- **压缩相关**：`PreCompact`、`PostCompact`。
- **交互与中断**：`UserPromptSubmit`、`Stop`、`Interrupt`、`SubagentStart`、`SubagentStop`。

```mermaid
classDiagram
    class ModelRequest {
        +PreModelRequest
        +PostModelRequest
        +status
        +error
        +token_usage
    }
    class ToolUse {
        +PreToolUse
        +PermissionRequest
        +PostToolUse
        +tool_name
        +tool_input
        +tool_use_id
    }
    class SessionLifecycle {
        +SessionStart
        +SessionEnd
        +source
        +reason
    }
    class SubagentLifecycle {
        +SubagentStart
        +SubagentStop
        +agent_id
        +agent_type
    }
    class ControlFlow {
        +Stop
        +Interrupt
        +UserPromptSubmit
    }
    class Compact {
        +PreCompact
        +PostCompact
    }
```

**图示来源**
- [hooks/events/model_request.rs:1-168](file://codex-rs/hooks/src/events/model_request.rs#L1-L168)
- [hooks/events/pre_tool_use.rs:1-200](file://codex-rs/hooks/src/events/pre_tool_use.rs#L1-L200)
- [hooks/events/permission_request.rs:1-200](file://codex-rs/hooks/src/events/permission_request.rs#L1-L200)
- [hooks/events/session_start.rs:1-200](file://codex-rs/hooks/src/events/session_start.rs#L1-L200)
- [hooks/events/session_end.rs:1-139](file://codex-rs/hooks/src/events/session_end.rs#L1-L139)
- [hooks/lib.rs:1-143](file://codex-rs/hooks/src/lib.rs#L1-L143)

#### PreModelRequest 与 PostModelRequest
这两个事件是只读观察者：
- 输入包含会话、轮次、工作目录、转写路径、模型名称、可选子代理信息和事件本身。
- 执行结果不改变控制流；stderr 和 error 会作为诊断条目记录。
- 成功条件通常由退出码和是否出现 error 字段判断。

**章节来源**
- [hooks/events/model_request.rs:1-168](file://codex-rs/hooks/src/events/model_request.rs#L1-L168)

#### PreToolUse
`PreToolUse` 是最强大的控制型 Hook：
- 可阻止工具调用。
- 可重写 `tool_input`。
- 可向模型追加额外上下文，这些上下文经过 token 预算限制后可能溢出到磁盘。
- 匹配输入包含工具名称及其别名，确保同一工具调用只执行一次。
- 当多个处理器都重写输入时，最终取“最后完成”的那个重写结果。

```mermaid
flowchart TD
    Start["收到 PreToolUse 请求"] --> BuildInput["构建命令输入<br/>tool_name、tool_input、cwd 等"]
    BuildInput --> Serialize{"序列化成功？"}
    Serialize -->|否| FailEvent["生成序列化失败事件"]
    Serialize -->|是| Match["选择匹配的处理器"]
    Match --> Execute["执行处理器"]
    Execute --> Aggregate["聚合结果<br/>should_block、updated_input、additional_contexts"]
    Aggregate --> Spill["溢出大上下文"]
    Spill --> Return["返回 PreToolUseOutcome"]
```

**图示来源**
- [hooks/events/pre_tool_use.rs:1-200](file://codex-rs/hooks/src/events/pre_tool_use.rs#L1-L200)
- [hooks/output_spill.rs:1-135](file://codex-rs/hooks/src/output_spill.rs#L1-L135)

**章节来源**
- [hooks/events/pre_tool_use.rs:1-200](file://codex-rs/hooks/src/events/pre_tool_use.rs#L1-L200)

#### PermissionRequest
`PermissionRequest` 在审批流程之前运行：
- 不直接重写工具输入。
- 可返回明确允许或拒绝；拒绝优先，允许保留最高优先级匹配者的决策。
- 如果没有处理器返回决策，则走正常审批流程。

**章节来源**
- [hooks/events/permission_request.rs:1-200](file://codex-rs/hooks/src/events/permission_request.rs#L1-L200)

#### SessionStart 与 SessionEnd
`SessionStart`：
- 支持普通会话启动和子代理启动两种目标。
- 可阻止会话启动并返回原因。
- 可追加模型可见的额外上下文。
`SessionEnd`：
- 在会话关闭阶段运行。
- 超时较短，避免阻塞应用服务器关闭。
- 主要关注进程退出码和 stderr。

**章节来源**
- [hooks/events/session_start.rs:1-200](file://codex-rs/hooks/src/events/session_start.rs#L1-L200)
- [hooks/events/session_end.rs:1-139](file://codex-rs/hooks/src/events/session_end.rs#L1-L139)

### 引擎与调度器
`ClaudeHooksEngine` 是 Hook 系统的中心：
- 构造时加载 schema、发现 handler、组装 handler 列表。
- 禁用状态下保留内置 handler，并清除警告。
- 提供 preview 方法供 UI 展示即将运行的 Hook。
- 提供 run 方法执行真实 Hook。
- 可注入 executor-scoped Hook，这类 Hook 总是异步执行且不向用户公开。

调度器 `dispatcher`：
- `select_handlers` 先按事件名过滤，再按 matcher 过滤。
- `execute_handlers` 维护有序 pending 任务，按配置顺序排序完成后结果。
- 支持同步和异步执行模式；异步处理器不影响主流程阻塞。
- 遇到 stopped 或 blocked 状态时，决定是否继续执行 executor-scoped 处理器。

**章节来源**
- [hooks/engine/mod.rs:201-571](file://codex-rs/hooks/src/engine/mod.rs#L201-L571)
- [hooks/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)

### 匹配器
匹配器有三种形态：
- `All`：空字符串或 `*`，匹配所有输入。
- `Exact`：字母数字、下划线和竖线组成的字符串，竖线分隔多个候选名称。
- `Regex`：其他情况编译为正则表达式。

对于工具类事件，匹配输入是“工具名 + 别名”的序列；只要任意一个匹配即选中该处理器，但同一工具调用不会重复执行同名处理器。

**章节来源**
- [hooks/engine/matcher.rs:1-49](file://codex-rs/hooks/src/engine/matcher.rs#L1-L49)

### 上下文与附加上下文
- `HookContext` 是模型可见的 Hook 上下文，包含文本和元数据。
- `append_additional_context` 将 Hook 输出的额外上下文加入转录和模型上下文队列。
- `flatten_additional_contexts` 合并多个处理器产生的上下文。
- 附加上下文受 token 预算限制，超限时落入临时目录并通过预览提示恢复路径。

**章节来源**
- [hooks/context.rs:1-18](file://codex-rs/hooks/src/context.rs#L1-L18)
- [hooks/output_spill.rs:1-135](file://codex-rs/hooks/src/output_spill.rs#L1-L135)

## 依赖关系分析
Hook 系统内部依赖清晰：
- `events/*` 依赖 `engine` 中的处理器配置、运行结果和调度器。
- `engine/dispatcher` 依赖 `matcher`、命令执行器和 MCP 执行器。
- `engine/mod` 聚合 discovery、schema_loader、plugin_trust、command_runner、mcp_runner 等。
- `environment` 提供环境绑定和执行接口，解耦核心与传输层。
- `output_spill` 依赖临时目录、UUID 和 token 计数工具。
- `lib.rs` 暴露公共 API，包括事件名常量、Hook 类型、上下文、MCP 封装和注册表导出。

```mermaid
graph LR
    Lib["hooks/lib.rs"] --> EventsModel["events/model_request.rs"]
    Lib --> EventsPreTool["events/pre_tool_use.rs"]
    Lib --> EventsPerm["events/permission_request.rs"]
    Lib --> EventsStart["events/session_start.rs"]
    Lib --> EventsEnd["events/session_end.rs"]
    Lib --> EngineMod["engine/mod.rs"]
    EngineMod --> Dispatcher["engine/dispatcher.rs"]
    EngineMod --> Matcher["engine/matcher.rs"]
    EngineMod --> Env["environment.rs"]
    EngineMod --> Spill["output_spill.rs"]
    EngineMod --> Context["context.rs"]
```

**图示来源**
- [hooks/lib.rs:1-143](file://codex-rs/hooks/src/lib.rs#L1-L143)
- [hooks/engine/mod.rs:201-571](file://codex-rs/hooks/src/engine/mod.rs#L201-L571)

## 性能与资源特性
- **并发执行**：调度器使用并发任务池执行处理器，但最终结果按配置顺序排序，保证报告稳定性。
- **异步处理器**：标记为 async 的处理器不阻塞主流程；executor-scoped 处理器总是异步执行。
- **超时控制**：每个处理器有超时秒数；`SessionEnd` 默认超时很短，避免阻塞关闭。
- **输出预算**：Hook 输出可通过 token 预算截断，超大内容写入临时目录，避免污染模型上下文。
- **匹配缓存**：matcher 编译发生在发现阶段，调度阶段只做匹配判断。

建议：
- 将耗时操作放在异步处理器中。
- 合理设置超时，尤其是 `SessionEnd` 场景。
- 避免在 Hook 中输出过大文本，或使用附加上下文预算控制大小。
- 使用精确 matcher 减少无关处理器被匹配。

## Hook 配置、匹配与执行顺序

### 事件分类与匹配规则
- 支持 matcher 的事件：`PreToolUse`、`PermissionRequest`、`PostToolUse`、`PreCompact`、`PostCompact`、`SessionStart`、`SessionEnd`、`SubagentStart`、`SubagentStop`。
- 不支持 matcher 的事件：`PreModelRequest`、`PostModelRequest`、`UserPromptSubmit`、`Stop`、`Interrupt`。

匹配输入来源：
- 工具类事件：工具名 + 别名。
- 会话启动：会话来源或子代理类型。
- 会话结束：固定原因。
- 其他事件：不提供匹配输入。

**章节来源**
- [hooks/lib.rs:1-143](file://codex-rs/hooks/src/lib.rs#L1-L143)
- [hooks/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)

### 执行顺序
- 处理器按 `display_order` 和配置顺序排列。
- 同步处理器按顺序等待完成。
- 异步处理器放入并发池，但最终结果仍按配置顺序排序。
- 遇到 `Stopped` 或 `Blocked` 状态时，引擎决定是否继续执行 executor-scoped 处理器。

```mermaid
flowchart TD
    A["收集匹配处理器"] --> B{"是否异步处理器？"}
    B -->|是| C["调度到异步钩子队列"]
    B -->|否| D["加入待完成任务"]
    D --> E["并发执行并等待完成"]
    C --> F["稍后异步执行"]
    E --> G["按配置顺序排序"]
    F --> G
    G --> H{"是否停止或阻止？"}
    H -->|是| I["跳过后续 executor-scoped 处理器"]
    H -->|否| J["继续执行 executor-scoped 处理器"]
```

**图示来源**
- [hooks/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)
- [hooks/engine/mod.rs:201-571](file://codex-rs/hooks/src/engine/mod.rs#L201-L571)

## 环境变量注入与输出处理

### 环境变量与 CWD
- 环境绑定的 Hook 使用环境的 CWD，并隐藏控制器拥有的转写路径。
- 本地命令可使用工具的 CWD；远程命令保留主机 CWD。
- 环境执行器接口要求实现者尊重超时、终止超时进程并限制捕获输出。

**章节来源**
- [hooks/engine/mod.rs:201-571](file://codex-rs/hooks/src/engine/mod.rs#L201-L571)
- [hooks/environment.rs:1-35](file://codex-rs/hooks/src/environment.rs#L1-L35)

### 输出处理
- 标准输出主要用于诊断，不一定解释为控制指令。
- 标准错误和错误消息会被记录为错误条目。
- 附加上下文通过 `HookOutputSpiller` 进行 token 预算截断，并在失败时降级为截断预览。
- `SessionEnd` 的完成状态根据 error、exit_code 和是否缺少 exit_code 决定。

**章节来源**
- [hooks/events/model_request.rs:1-168](file://codex-rs/hooks/src/events/model_request.rs#L1-L168)
- [hooks/events/session_end.rs:1-139](file://codex-rs/hooks/src/events/session_end.rs#L1-L139)
- [hooks/output_spill.rs:1-135](file://codex-rs/hooks/src/output_spill.rs#L1-L135)

## 宿主协作与转录证据

Guardian 上下文层向被审查 Agent 的历史追加两类新的注入证据。这两类证据均不属于 Hook 输出，而是在托管会话上下文的 ConversationTranscript 组装阶段被注入。

### 加密子代理回复包装
`subagent_reply.rs` 负责把服务端 delivered 的加密子 Agent 回复包装为 `FunctionCallOutput`，使其出现在 guardian namespace 下、名为 `subagent_reply` 的工具输出项中：
- `is_encrypted_subagent_reply` 判定条件为：作者以接收者为前缀并以 `/` 开始、首个内容为 InputText、消息中至少存在一处 EncryptedContent，且两者均可解析为 `AgentPath`。
- `subagent_reply_output` 接受一条 `ResponseItem::AgentMessage`，逐项转换：第一项 InputText 会被改写为 `[assistant:{author} → {recipient}]` 前缀拼接形式，EncryptedContent 保持原样透传。
- 输出的 `ResponseItem::FunctionCallOutput` 具有 `namespace = Some("guardian")`、`name = Some("subagent_reply")`、`call_id = None`，ID 会从 `amsg_` 前缀剥离并改写为 `fco` 后缀。
- 该转换不会修改被审查 Agent 的原始历史，只是提供一份可供审核者查看的证据副本。

### 音频转录证据
`audio_transcripts.rs` 暴露 `AudioTranscript` 枚举并转换为普通的对话证据项：
- `AudioTranscript::UserInput { turn_id, text }` 对应用户在某回合提交的录音；
- `AudioTranscript::ToolOutput { call_id, text }` 对应工具调用的语音输出，仅在 `options.include_tool_outputs` 为真时被采集。
- `collect_audio_transcript` 会把文本映射为 `ConversationTranscriptEntry`，kind 为 `UserAudioTranscript` 或 `ToolAudioTranscript`，`original_bytes` 记录原文长度，`retained_source` 留空以保证其区别于原始用户消息。
- 若转录文本空白则返回 `None`，空转录不会进入对话列表。
- 注释指出，转录内容与消息共用增量选择和预算，因此属于同等证据权重的上下文片段。

```mermaid
flowchart TD
    A["Delivered 子代理回复"] --> B{"is_encrypted_subagent_reply? "}
    B -->|是| C["subagent_reply_output"]
    B -->|否| E["不作任何转换"]
    C --> F["FunctionCallOutput<br/>namespace=guardian<br/>name=subagent_reply<br/>call_id=None"]
    F --> G["被审查 Agent 历史记录不变"]
    H["AudioTranscript"] --> I["collect_audio_transcript"]
    I --> J{"文本空白?"}
    J -->|是| K["丢弃"]
    J -->|否| L["ConversationTranscriptEntry<br/>Kind=UserAudioTranscript | ToolAudioTranscript"]
    L --> M["与消息共用预算和增量选择"]
```

**图示来源**
- [guardian_context/subagent_reply.rs:1-77](file://codex-rs/guardian-context/src/subagent_reply.rs#L1-L77)
- [guardian_context/audio_transcripts.rs:1-48](file://codex-rs/guardian-context/src/audio_transcripts.rs#L1-L48)

**章节来源**
- [guardian_context/subagent_reply.rs:1-77](file://codex-rs/guardian-context/src/subagent_reply.rs#L1-L77)
- [guardian_context/audio_transcripts.rs:1-48](file://codex-rs/guardian-context/src/audio_transcripts.rs#L1-L48)

## MCP Runtime 刷新遥测事件

当 MCP runtime 成功刷新并被发布时，Hook 系统所在的托管会话可以通过 `McpRuntimeRefreshEvent` 产出遥测事件。

### 数据结构
`McpRuntimeRefreshEvent` 是客户端可见的核心结构，包含：
- `thread_id`：产生刷新的线程 ID；
- `reasons`：刷新原因的标签列表，来源于多个安装插件元数据变更所折叠出的原因；
- `occurred_at_ms`：发生时间的 Unix 毫秒时间戳。

内部的 `McpRuntimeRefreshEventRequest` 和 `McpRuntimeRefreshEventParams` 是 JSON-RPC 序列化视图，额外携带 `event_type` 以及以下参数：
- `thread_id`、`session_id`、`app_server_client`、`runtime`；
- `reasons`：按 `McpRefreshReason::telemetry_label` 去重折叠后的原因标签集合；
- `occurred_at_ms`；
- `thread_source`、`subagent_source`、`parent_thread_id`：来源上下文，均为可空字段。

关键点：**不附带配置内容和插件缓存指纹**。

### 触发条件与折叠语义
事件在 mcp_refresh_reason_telemetry 开关开启后、刷新成功并发布时才产出。多个安装插件元数据变更可能映射到同一个导出原因，因此 `reasons` 是通过 `IndexSet` 聚合的去重结果，而不是原始变更列表。

刷新过程由 `McpRefreshInvalidationGuard` 管理：
- `mark_published()` 标记本次刷新已被发布；
- `analytics_event(thread_id)` 从 `reasons` 提取 telemetry 标签，生成 `McpRuntimeRefreshEvent`；
- 如果 Guard 未被显式标记发布而提前 drop，会将收集的 reasons 追加到 pending 队列并插入 `PreviousRefreshUnpublished` 原因标签。

```mermaid
stateDiagram-v2
    [*] --> Gathering
    Gathering --> Published : mark_published()
    Gathering --> Unpublished : drop()
    Published --> Emitted : analytics_event()
    Unpublished --> Pending : append(pending.reasons)\n+ PreviousRefreshUnpublished
```

**图示来源**
- [session/mcp_refresh.rs:130-170](file://codex-rs/core/src/session/mcp_refresh.rs#L130-L170)

### 事件链路
- `core/session/mcp_refresh.rs` 构造 `McpRuntimeRefreshEvent`；
- `analytics/facts.rs` 提供 `McpRuntimeRefresh(Box<McpRuntimeRefreshEvent>)` 事实分支；
- `analytics/reducer.rs` 负责将其归并为 `McpRuntimeRefreshEventRequest`；
- `analytics/events.rs` 定义 `McpRuntimeRefresh(Box<McpRuntimeRefreshEventRequest>)` 传输事件；
- `analytics/lib.rs` 从 `mcp_runtime_refresh` 模块重新导出 `McpRuntimeRefreshEvent`。

**章节来源**
- [mcp_runtime_refresh.rs:1-32](file://codex-rs/analytics/src/mcp_runtime_refresh.rs#L1-L32)
- [analytics/lib.rs:89-89](file://codex-rs/analytics/src/lib.rs#L89-L89)
- [session/mcp_refresh.rs:130-170](file://codex-rs/core/src/session/mcp_refresh.rs#L130-L170)

## Hook 开发指南

### 设计原则
- 明确事件用途：观测型事件不要试图控制流程；控制型事件应保守处理多处理器冲突。
- 保持幂等：Hook 可能被多次预览或重放，应避免副作用破坏状态。
- 控制输出体积：避免直接输出超大文本，使用附加上下文并按预算截断。
- 使用 matcher 精确匹配：避免不必要处理器被触发。
- 合理设置超时：特别是审批和会话结束场景。

### 典型实现示例

#### 拦截工具调用并重写输入
适用场景：在 `PreToolUse` 中校验工具参数、补充缺失字段、替换敏感值或注入默认行为。
步骤：
1. 订阅 `PreToolUse`。
2. 解析 `tool_input`。
3. 如果需要阻止，返回阻止标志和原因。
4. 如果需要改写，返回新的输入对象。
5. 如需让模型看到更多上下文，追加 `HookContext`。

关键点：
- 最终改写由最后完成的处理器决定。
- 阻止时不再合并改写输入。
- 附加上下文会被溢出处理。

参考实现路径：
- [hooks/events/pre_tool_use.rs:1-200](file://codex-rs/hooks/src/events/pre_tool_use.rs#L1-L200)
- [hooks/output_spill.rs:1-135](file://codex-rs/hooks/src/output_spill.rs#L1-L135)

#### 在权限审批前给出决策
适用场景：基于工具名、输入或上下文快速允许或拒绝。
步骤：
1. 订阅 `PermissionRequest`。
2. 解析工具名和输入。
3. 返回 Allow 或 Deny。
4. 多个处理器时，Deny 优先，Allow 取最高优先级匹配者。

参考实现路径：
- [hooks/events/permission_request.rs:1-200](file://codex-rs/hooks/src/events/permission_request.rs#L1-L200)

#### 会话启动时初始化资源
适用场景：在 `SessionStart` 中检查环境、准备密钥、建立连接或记录审计日志。
步骤：
1. 订阅 `SessionStart`。
2. 根据 source 区分普通会话或子代理。
3. 如需阻止启动，返回 should_stop 和 reason。
4. 可追加模型上下文用于后续推理。

参考实现路径：
- [hooks/events/session_start.rs:1-200](file://codex-rs/hooks/src/events/session_start.rs#L1-L200)

#### 会话结束时清理
适用场景：关闭网络连接、释放临时文件、发送遥测数据。
注意：
- 超时短，避免阻塞关闭。
- 即使失败也应尽量完成清理逻辑。

参考实现路径：
- [hooks/events/session_end.rs:1-139](file://codex-rs/hooks/src/events/session_end.rs#L1-L139)

#### 观测模型请求
适用场景：统计模型调用次数、记录成本、采样诊断。
注意：
- 输出不会被解释为控制指令。
- 主要关注 stderr 和 error。

参考实现路径：
- [hooks/events/model_request.rs:1-168](file://codex-rs/hooks/src/events/model_request.rs#L1-L168)

## 调试技巧
- 使用 preview 接口查看即将运行的 Hook 和预期匹配结果。
- 检查 stdout 和 stderr：stdout 多为诊断，stderr 更容易被识别为错误。
- 检查 HookRunSummary 中的 status、duration_ms、entries。
- 使用 matcher 预览功能验证工具名和别名匹配是否正确。
- 对于大输出，查看临时目录中的 hook_outputs 文件，确认是否被溢出。
- 对 `SessionEnd` 增加日志，确认是否在关闭阶段被触发且未阻塞。
- 对 Guardian 上下文，确认加密子代理回复是否被正确包装为 `guardian` namespace 下的 `subagent_reply` 输出。
- 对音频转录，确认 `include_tool_outputs` 配置是否影响 `ToolOutput` 类别的采集。
- 对 MCP runtime 刷新，确认 `mcp_refresh_reason_telemetry` 开关、刷新发布标记和 `reasons` 是否为去重结果。

**章节来源**
- [hooks/engine/mod.rs:201-571](file://codex-rs/hooks/src/engine/mod.rs#L201-L571)
- [hooks/output_spill.rs:1-135](file://codex-rs/hooks/src/output_spill.rs#L1-L135)
- [guardian_context/subagent_reply.rs:1-77](file://codex-rs/guardian-context/src/subagent_reply.rs#L1-L77)
- [guardian_context/audio_transcripts.rs:1-48](file://codex-rs/guardian-context/src/audio_transcripts.rs#L1-L48)
- [session/mcp_refresh.rs:130-170](file://codex-rs/core/src/session/mcp_refresh.rs#L130-L170)

## 错误处理、状态持久化与回滚

### 错误处理
- 序列化失败：当 Hook 输入无法序列化时，生成统一的失败事件，并记录错误消息。
- 进程失败：error 存在或非零退出码时标记为 Failed。
- 缺少退出码：进程异常终止时会记录错误。
- 异步 Hook 失败：executor-scoped 处理器失败会记录警告，但不影响主流程。
- 加密子代理回复非目标形态时，`subagent_reply_output` 返回 `None`，不做任何副作用。
- 音频转录为空文本时，`collect_audio_transcript` 返回 `None`，不会创建空证据项。
- 未发布的刷新 Guard 被提前 drop 时，会以 `PreviousRefreshUnpublished` 原因补入 pending 队列。

**章节来源**
- [hooks/events/model_request.rs:1-168](file://codex-rs/hooks/src/events/model_request.rs#L1-L168)
- [hooks/events/session_end.rs:1-139](file://codex-rs/hooks/src/events/session_end.rs#L1-L139)
- [hooks/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)
- [guardian_context/subagent_reply.rs:1-77](file://codex-rs/guardian-context/src/subagent_reply.rs#L1-L77)
- [guardian_context/audio_transcripts.rs:1-48](file://codex-rs/guardian-context/src/audio_transcripts.rs#L1-L48)
- [session/mcp_refresh.rs:130-170](file://codex-rs/core/src/session/mcp_refresh.rs#L130-L170)

### 状态持久化
- 每个 Hook 运行生成 `HookCompletedEvent`，包含 run summary 和输出条目。
- Hook 键通过事件标签、组索引和处理器索引组合，便于状态持久化和 UI 显示。
- `hook_event_key_label` 将事件名映射为稳定键标签。
- `hook_key` 生成持久化配置状态键。

```mermaid
flowchart TD
    A["Hook 运行完成"] --> B["生成 HookCompletedEvent"]
    B --> C["构建 HookRunSummary"]
    C --> D["计算持久化键<br/>hook_event_key_label + hook_key"]
    D --> E["保存运行摘要和输出条目"]
```

**图示来源**
- [hooks/lib.rs:1-143](file://codex-rs/hooks/src/lib.rs#L1-L143)
- [hooks/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)

**章节来源**
- [hooks/lib.rs:1-143](file://codex-rs/hooks/src/lib.rs#L1-L143)

### 回滚机制
Hook 系统没有全局事务式回滚：
- `PreToolUse` 支持阻止执行和改写输入；一旦阻止，后续工具调用不会发生。
- `PermissionRequest` 支持 deny 决策，deny 具有最高优先级。
- 多个处理器冲突时，控制型事件通过聚合逻辑决定最终效果，例如 `PreToolUse` 取最后完成的改写，`PermissionRequest` 取 deny 或最高优先级 allow。
- 失败事件会被记录，但不会自动撤销已经发生的副作用。

最佳实践：
- 在 `PreToolUse` 中尽早校验和阻止危险操作。
- 在 `PermissionRequest` 中显式 deny 高风险操作。
- 在 `SessionEnd` 中做幂等清理，避免重复清理导致错误。
- 在被审查 Agent 的 Guardian 上下文中，加密子代理回复包装和音频转录均为只读副作用，不会影响原有消息历史。

**章节来源**
- [hooks/events/pre_tool_use.rs:1-200](file://codex-rs/hooks/src/events/pre_tool_use.rs#L1-L200)
- [hooks/events/permission_request.rs:1-200](file://codex-rs/hooks/src/events/permission_request.rs#L1-L200)
- [hooks/events/session_end.rs:1-139](file://codex-rs/hooks/src/events/session_end.rs#L1-L139)

## 故障排查

### 常见症状与定位
- Hook 未被触发：检查事件名、matcher 是否为空或 `*`，工具名是否与别名一致。
- Hook 被重复触发：确认工具别名是否导致多个匹配，但同一工具调用不应重复执行同名处理器。
- Hook 输出未进入模型上下文：检查附加上下文是否超过 token 预算，或被溢出处理。
- 会话关闭卡住：检查 `SessionEnd` 是否耗时过长或阻塞。
- 权限审批未按预期 allow/deny：检查是否有多个处理器返回决策，deny 会覆盖 allow。
- 加密子代理回复未出现在审核上下文：确认 author/recipient 前缀、EncryptedContent 及 AgentPath 有效性。
- 音频转录未生效：检查 `include_tool_outputs` 配置、转写字段是否为空。
- MCP runtime 刷新遥测缺失：检查 mcp_refresh_reason_telemetry 开关、刷新是否成功发布，以及 Go/Reasons 去重是否符合预期。

### 排查步骤
1. 使用 preview 查看匹配处理器。
2. 检查处理器配置中的 timeout_sec、async、matcher。
3. 查看 HookRunSummary 的 status、duration_ms、entries。
4. 检查临时目录中的 hook_outputs。
5. 对 `SessionEnd` 和 `PermissionRequest` 增加日志。
6. 对 `PreToolUse` 打印 tool_name、tool_input、tool_use_id。
7. 检查 Guardian 上下文拼装过程中 `subagent_reply_output` 与 `collect_audio_transcript` 是否返回了预期结果。
8. 检查 `McpRefreshInvalidationGuard` 是否被标记发布，从而决定 `reasons` 是否被发送。

**章节来源**
- [hooks/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)
- [hooks/output_spill.rs:1-135](file://codex-rs/hooks/src/output_spill.rs#L1-L135)
- [hooks/events/permission_request.rs:1-200](file://codex-rs/hooks/src/events/permission_request.rs#L1-L200)
- [hooks/events/session_end.rs:1-139](file://codex-rs/hooks/src/events/session_end.rs#L1-L139)
- [guardian_context/subagent_reply.rs:1-77](file://codex-rs/guardian-context/src/subagent_reply.rs#L1-L77)
- [guardian_context/audio_transcripts.rs:1-48](file://codex-rs/guardian-context/src/audio_transcripts.rs#L1-L48)
- [session/mcp_refresh.rs:130-170](file://codex-rs/core/src/session/mcp_refresh.rs#L130-L170)

## 结论
Codex CLI 的 Hook 机制通过清晰的事件分层、灵活的匹配规则和可控的执行模型，提供了强大的扩展能力。开发者可以借助 `PreToolUse`、`PermissionRequest`、`SessionStart`、`SessionEnd` 等事件实现拦截、决策、初始化和清理。理解调度顺序、匹配规则、上下文传递、输出溢出和错误处理，是编写健壮 Hook 的关键。

在实际项目中，还应关注三类新增强制力之外的上下文证据流：Guardian 层的加密子代理回复包装与音频转录证据，以及 MCP runtime 刷新时的去因遥测事件。这些内容不改变被审查 Agent 的历史，也不会泄漏配置或缓存指纹，而是作为审计与可观测性维度嵌入 Hook 体系。建议优先使用精确 matcher、合理设置超时、控制输出体积，并将副作用最小化，以保证 Hook 的稳定性和可观测性。