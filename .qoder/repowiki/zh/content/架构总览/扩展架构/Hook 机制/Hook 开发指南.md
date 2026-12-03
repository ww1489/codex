# Hook 开发指南

<cite>
**本文引用的文件**   
- [codex-rs/hooks/src/lib.rs](file://codex-rs/hooks/src/lib.rs)
- [codex-rs/hooks/src/engine/mod.rs](file://codex-rs/hooks/src/engine/mod.rs)
- [codex-rs/hooks/src/engine/dispatcher.rs](file://codex-rs/hooks/src/engine/dispatcher.rs)
- [codex-rs/hooks/src/engine/command_runner.rs](file://codex-rs/hooks/src/engine/command_runner.rs)
- [codex-rs/hooks/src/engine/mcp_runner.rs](file://codex-rs/hooks/src/engine/mcp_runner.rs)
- [codex-rs/hooks/src/engine/discovery.rs](file://codex-rs/hooks/src/engine/discovery.rs)
- [codex-rs/hooks/src/registry.rs](file://codex-rs/hooks/src/registry.rs)
- [codex-rs/hooks/src/types.rs](file://codex-rs/hooks/src/types.rs)
- [codex-rs/hooks/src/environment.rs](file://codex-rs/hooks/src/environment.rs)
- [codex-rs/hooks/src/mcp.rs](file://codex-rs/hooks/src/mcp.rs)
- [codex-rs/hooks/src/context.rs](file://codex-rs/hooks/src/context.rs)
- [codex-rs/hooks/src/schema.rs](file://codex-rs/hooks/src/schema.rs)
- [codex-rs/hooks/src/events/common.rs](file://codex-rs/hooks/src/events/common.rs)
- [codex-rs/hooks/src/events/pre_tool_use.rs](file://codex-rs/hooks/src/events/pre_tool_use.rs)
- [codex-rs/hooks/src/events/session_start.rs](file://codex-rs/hooks/src/events/session_start.rs)
- [codex-rs/hooks/src/events/permission_request.rs](file://codex-rs/hooks/src/events/permission_request.rs)
- [codex-rs/ext/guardian-v3/src/retrieval_tools.rs](file://codex-rs/ext/guardian-v3/src/retrieval_tools.rs)
- [codex-rs/message-board/src/tools/selection.rs](file://codex-rs/message-board/src/tools/selection.rs)
- [codex-rs/message-board/src/tools.rs](file://codex-rs/message-board/src/tools.rs)
- [codex-rs/message-board/src/local/queries.rs](file://codex-rs/message-board/src/local/queries.rs)
- [codex-rs/ext/guardian-v3/tests/retrieval/guidance.rs](file://codex-rs/ext/guardian-v3/tests/retrieval/guidance.rs)
- [codex-rs/ext/guardian-v3/tests/retrieval/subscriptions.rs](file://codex-rs/ext/guardian-v3/tests/retrieval/subscriptions.rs)
- [codex-rs/ext/guardian-v2/src/async_scorer/conversation_admission_tests.rs](file://codex-rs/ext/guardian-v2/src/async_scorer/conversation_admission_tests.rs)
- [codex-rs/ext/guardian-v2/src/async_scorer/classification.rs](file://codex-rs/ext/guardian-v2/src/async_scorer/classification.rs)
- [codex-rs/ext/guardian-v2/src/async_scorer/wrapper_lag.rs](file://codex-rs/ext/guardian-v2/src/async_scorer/wrapper_lag.rs)
- [codex-rs/ext/history-notes/src/requests.rs](file://codex-rs/ext/history-notes/src/requests.rs)
- [codex-rs/ext/history-notes/src/tools.rs](file://codex-rs/ext/history-notes/src/tools.rs)
- [codex-rs/ext/history-notes/src/backend.rs](file://codex-rs/ext/history-notes/src/backend.rs)
- [codex-rs/ext/history-notes/src/extension.rs](file://codex-rs/ext/history-notes/src/extension.rs)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与并发特性](#性能与并发特性)
8. [调试与测试方法](#调试与测试方法)
9. [错误处理、日志与监控](#错误处理日志与监控)
10. [环境变量、工作目录与资源访问](#环境变量工作目录与资源访问)
11. [Hook 开发模板与最佳实践](#hook-开发模板与最佳实践)
12. [常见 Hook 扩展模式](#常见-hook-扩展模式)
13. [常见问题与排障](#常见问题与排障)
14. [打包、发布与分发](#打包发布与分发)
15. [结论](#结论)

## 引言
本指南面向 Codex CLI Hook 开发者，说明如何在当前代码库中理解、实现、调试和测试 Hook。Hook 是 Codex 在执行模型请求、工具调用、权限审批、会话生命周期等关键路径时触发的扩展点。Codex 的 Hook 系统支持：
- 同步命令式 Hook
- 异步命令式 Hook
- MCP（Model Context Protocol）工具 Hook
- 环境绑定 Hook
- 执行器作用域 Hook
- 基于扩展注册表的内置与远程工具 Hook

本文从仓库源码出发，给出体系化说明，包括 Hook 发现、匹配、调度、执行、输出解析、MCP 集成、状态持久键、事件负载结构，以及 Guardian v3、Guardian v2、history-notes 等实际 Hook 扩展的行为差异。

## 项目结构
Hook 相关代码主要集中在 `codex-rs/hooks` 包中，同时多个扩展 crate 通过扩展注册表或消息板协议提供工具能力：
- `codex-rs/hooks`：通用的 Hook 引擎、事件驱动、命令式执行和 MCP 工具桥接。
- `codex-rs/ext/guardian-v3`：评审对话中的证据检索工具、订阅管理与引导语。
- `codex-rs/message-board`：通用消息板工具、查询和订阅契约，供上层 Hook 使用。
- `codex-rs/ext/guardian-v2`：异步评分策略、对话准入复用、分类指标和 wrapper 延迟折扣。
- `codex-rs/ext/history-notes`：历史恢复与私有笔记工具，包含请求类型、工具注册、HTTP 后端和扩展安装逻辑。

```mermaid
graph TB
    A["hooks/lib.rs<br/>对外导出与常量"] --> B["hooks/engine/mod.rs<br/>引擎与处理器描述"]
    B --> C["hooks/engine/dispatcher.rs<br/>选择与调度"]
    B --> D["hooks/engine/command_runner.rs<br/>命令执行与异步任务"]
    B --> E["hooks/engine/mcp_runner.rs<br/>MCP 工具调用"]
    A --> G["hooks/registry.rs<br/>Hooks 装配"]
    A --> H["hooks/types.rs<br/>HookFn/HookPayload"]
    A --> I["hooks/environment.rs<br/>环境 Hook 执行契约"]
    A --> J["hooks/mcp.rs<br/>HookMcpCall/Executor"]
    X["ext/guardian-v3/retrieval_tools.rs<br/>评审检索工具绑定"] --> Y["message-board/*<br/>消息板工具契约"]
    Z["ext/history-notes/*<br/>历史与笔记扩展"] --> W["后端 HTTP 代理与工具注册"]
```

图表来源
- [codex-rs/hooks/src/lib.rs:1-139](file://codex-rs/hooks/src/lib.rs#L1-L139)
- [codex-rs/hooks/src/engine/mod.rs:1-200](file://codex-rs/hooks/src/engine/mod.rs#L1-L200)
- [codex-rs/hooks/src/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)
- [codex-rs/hooks/src/engine/command_runner.rs:1-200](file://codex-rs/hooks/src/engine/command_runner.rs#L1-L200)
- [codex-rs/hooks/src/engine/mcp_runner.rs:1-183](file://codex-rs/hooks/src/engine/mcp_runner.rs#L1-L183)
- [codex-rs/hooks/src/registry.rs:1-200](file://codex-rs/hooks/src/registry.rs#L1-L200)
- [codex-rs/ext/guardian-v3/src/retrieval_tools.rs:1-101](file://codex-rs/ext/guardian-v3/src/retrieval_tools.rs#L1-L101)
- [codex-rs/message-board/src/tools/selection.rs:1-23](file://codex-rs/message-board/src/tools/selection.rs#L1-L23)
- [codex-rs/message-board/src/tools.rs:107-134](file://codex-rs/message-board/src/tools.rs#L107-L134)
- [codex-rs/message-board/src/local/queries.rs:132-154](file://codex-rs/message-board/src/local/queries.rs#L132-L154)
- [codex-rs/ext/history-notes/src/tools.rs:1-130](file://codex-rs/ext/history-notes/src/tools.rs#L1-L130)
- [codex-rs/ext/history-notes/src/backend.rs:1-167](file://codex-rs/ext/history-notes/src/backend.rs#L1-L167)

章节来源
- [codex-rs/hooks/src/lib.rs:1-139](file://codex-rs/hooks/src/lib.rs#L1-L139)

## 核心组件
- Hook 引擎：负责发现用户/插件/托管 Hook，构建处理器，根据事件名与匹配器选择处理器，并串行或异步执行。
- 命令运行时：封装外部进程启动、并发限制、超时、输出溢出控制、异步任务回收。
- MCP 执行器：将 Hook 配置中的 MCP 工具调用委托给上层 MCP 层执行，负责信任校验、参数展开、超时与元数据传递。
- 事件模块：为每个 Hook 事件定义输入结构、输出语义、预览摘要、运行流程与结果合并策略。
- 注册表：聚合配置、创建引擎、提供列出 Hook、追加环境 Hook、切换执行器 Hook 的能力。
- 类型与上下文：统一 Hook 函数签名、负载序列化、Hook 完成事件、Hook 上下文包装。

章节来源
- [codex-rs/hooks/src/engine/mod.rs:1-200](file://codex-rs/hooks/src/engine/mod.rs#L1-L200)
- [codex-rs/hooks/src/engine/command_runner.rs:1-200](file://codex-rs/hooks/src/engine/command_runner.rs#L1-L200)
- [codex-rs/hooks/src/engine/mcp_runner.rs:1-183](file://codex-rs/hooks/src/engine/mcp_runner.rs#L1-L183)
- [codex-rs/hooks/src/events/common.rs:1-200](file://codex-rs/hooks/src/events/common.rs#L1-L200)
- [codex-rs/hooks/src/registry.rs:1-200](file://codex-rs/hooks/src/registry.rs#L1-L200)
- [codex-rs/hooks/src/types.rs:1-152](file://codex-rs/hooks/src/types.rs#L1-L152)
- [codex-rs/hooks/src/context.rs:1-18](file://codex-rs/hooks/src/context.rs#L1-L18)

## 架构总览
Hook 的执行流程由“事件驱动 + 处理器选择 + 调度执行”构成；扩展型 Hook 还可能通过 `ToolContributor` 或 `ExtensionRegistryBuilder` 把工具注册到工具层，再被上层调用。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Registry as "Hooks 注册表"
    participant Engine as "Hook 引擎"
    participant Dispatcher as "调度器"
    participant Runner as "命令运行时/MCP 执行器"
    participant Extension as "扩展工具贡献者"
    participant External as "外部进程或 MCP 服务器"

    Caller->>Registry: 构造 Hooks(配置, ThreadId, MCP 执行器)
    Registry->>Engine: 初始化引擎并发现处理器
    Caller->>Engine: 触发某 Hook 事件(如 PreToolUse)
    Engine->>Dispatcher: select_handlers(事件名, 匹配器输入)
    Dispatcher-->>Engine: 返回匹配的处理器集合
    Engine->>Runner: execute_handlers(同步或异步执行)
    alt 命令式 Hook
        Runner->>External: 启动子进程并传入 JSON 输入
        External-->>Runner: 标准输出/标准错误/退出码
    else MCP 工具 Hook
        Runner->>External: 调用 MCP 工具并传参
        External-->>Runner: 返回文本结果
    end
    note over Extension: ToolContributor/ExtensionRegistryBuilder 注册工具
    Extension-->>Caller: 暴露 structured tools 契约
    Runner-->>Engine: HandlerRunResult
    Engine-->>Caller: HookCompletedEvent / 业务结果
```

图表来源
- [codex-rs/hooks/src/registry.rs:1-200](file://codex-rs/hooks/src/registry.rs#L1-L200)
- [codex-rs/hooks/src/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)
- [codex-rs/hooks/src/engine/command_runner.rs:1-200](file://codex-rs/hooks/src/engine/command_runner.rs#L1-L200)
- [codex-rs/hooks/src/engine/mcp_runner.rs:1-183](file://codex-rs/hooks/src/engine/mcp_runner.rs#L1-L183)
- [codex-rs/ext/history-notes/src/extension.rs:136-182](file://codex-rs/ext/history-notes/src/extension.rs#L136-L182)

## 详细组件分析

### Hook 处理器与执行模式
Hook 处理器通过 `ConfiguredHandler` 表示，包含事件名、匹配器、超时、状态消息、上下文限制、来源路径、来源、显示顺序和执行类别。执行类别分为：
- 命令式：`Command { command, env, async }`
- MCP 工具：`McpTool { server, tool, input }`

来源路径分为：
- 本地路径
- 环境路径：携带环境 ID、工作目录、源路径；在构造事件输入时会注入 `cwd` 并隐藏控制器拥有的转录路径。
- 执行器作用域：用于内部策略和清理钩子，总是异步执行，不进入用户可见的 Hook 汇总。

执行模式由来源路径和处理器的 `async` 标志决定：
- 执行器作用域处理器始终为异步。
- 命令式处理器若标记 `async=true`，则为异步。
- 其余为同步。

章节来源
- [codex-rs/hooks/src/engine/mod.rs:1-200](file://codex-rs/hooks/src/engine/mod.rs#L1-L200)

### 处理器选择与调度
调度器根据事件名和匹配器输入筛选处理器：
- 对部分事件使用匹配器过滤，例如工具前/后、权限请求、会话开始/结束、子代理开始/停止、压缩前后。
- 对其他事件直接全部匹配，例如模型请求前/后、用户提示提交、停止、中断。
- 同一处理器在一次工具调用中只执行一次，即使多个别名匹配。

调度器会区分两类处理器：
- 普通处理器：参与阻塞/阻止判断，并进入正常完成排序。
- 执行器作用域处理器：不参与主流程阻断，而是在主流程结束后作为后台任务执行，失败时记录警告。

章节来源
- [codex-rs/hooks/src/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)

### 命令式 Hook 执行
命令式 Hook 通过 `CommandHookRuntime` 管理：
- 并发限制：最多同时运行 8 个异步 Hook。
- 异步任务池：使用 JoinSet 管理，并在关闭时中止所有任务。
- 输出溢出：超出上下文限制的 Hook 上下文会被溢出到文件，避免内存膨胀。
- 结果通道：通过异步通道向调用方发送 `HookCompletedEvent`。

命令执行细节包括：
- Unix 上使用 PTY 能力，Windows 上结合 JobObject 和平台特定选项。
- 可配置 shell 程序与参数。
- 非继承环境变量过滤。
- 标准输出/标准错误收集。
- 退出码与错误字符串记录。

章节来源
- [codex-rs/hooks/src/engine/command_runner.rs:1-200](file://codex-rs/hooks/src/engine/command_runner.rs#L1-L200)

### MCP 工具 Hook 执行
MCP 工具 Hook 通过 `run_mcp_tool` 执行：
- 如果处理器带有插件信任信息，先进行信任验证，并扣除已消耗时间以保留整体超时预算。
- 从 Hook 事件值展开参数模板，支持对象、数组、字符串嵌套替换。
- 根据来源路径决定 environment_id 和 metadata：
  - 本地来源：无 environment_id，无额外 metadata。
  - 环境来源：使用环境 ID。
  - 执行器作用域来源：优先使用 MCP 环境 ID，否则回退到环境 ID；可附加 MCP metadata。
- 调用上层 `HookMcpExecutor.execute`，将文本结果转换为命令式 Hook 的输出语义。

参数模板展开规则：
- `${field.nested}` 占位符从 Hook 事件 JSON 中取值。
- 完整占位符保持原始 JSON 类型。
- 混合文本中的占位符最终转为字符串。
- 缺失字段会报错，不会把未解析的值传给远端。

章节来源
- [codex-rs/hooks/src/engine/mcp_runner.rs:1-183](file://codex-rs/hooks/src/engine/mcp_runner.rs#L1-L183)

### 事件系统与典型事件

#### 工具使用前 Hook
- 输入包含会话 ID、轮次 ID、工具名、工具输入、模型、权限模式、转录路径、工作目录等。
- 输出可以决定是否阻止工具调用、设置阻止原因、提供模型附加上下文、改写工具输入。
- 若有多个处理器改写输入，最终采用最后完成的改写结果。

章节来源
- [codex-rs/hooks/src/events/pre_tool_use.rs:1-200](file://codex-rs/hooks/src/events/pre_tool_use.rs#L1-L200)

#### 权限请求 Hook
- 在监护人或用户审批 UI 之前执行。
- 处理器可返回允许、拒绝或不决策。
- 合并策略保守：任意拒绝即拒绝；否则取最高优先级的允许。

章节来源
- [codex-rs/hooks/src/events/permission_request.rs:1-200](file://codex-rs/hooks/src/events/permission_request.rs#L1-L200)

#### 会话开始 Hook
- 支持会话启动、恢复、清空、压缩、分支等多种来源。
- 也支持子代理启动场景。
- 输出可决定是否停止会话并提供停止原因，也可提供模型附加上下文。

章节来源
- [codex-rs/hooks/src/events/session_start.rs:1-200](file://codex-rs/hooks/src/events/session_start.rs#L1-L200)

#### 公共事件辅助
- 提供匹配器模式提取、匹配器输入构造、Hook 完成事件序列化和工具调用关联等公共能力。

章节来源
- [codex-rs/hooks/src/events/common.rs:1-200](file://codex-rs/hooks/src/events/common.rs#L1-L200)

## 依赖关系分析

```mermaid
classDiagram
    class Hooks {
        +new(config, thread_id, mcp_executor)
        +reconfigured(config)
        +with_environment_hooks(sources, executor)
        +list_with_environment_hooks(sources)
        +with_executor_hooks(executor_hooks)
        +for_memory_consolidation(executor_hooks)
    }

    class ClaudeHooksEngine {
        +handlers
        +warnings
        +enabled
        +command_runtime
        +mcp_executor
    }

    class ConfiguredHandler {
        +event_name
        +matcher
        +timeout_sec
        +source_path
        +kind
        +execution_mode()
    }

    class CommandHookRuntime {
        +schedule_async_hook(...)
        +schedule_async_task(future)
        +shutdown()
        +output_spiller()
    }

    class HookMcpExecutor {
        <<trait>>
        +execute(call)
    }

    class LiveRetrievalBinding {
        +tool_names()
        +tools()
    }

    class HistoryNotesExtension {
        +on_thread_start()
        +on_config_changed()
        +contribute_thread_context()
        +tools()
    }

    Hooks --> ClaudeHooksEngine : "组合"
    ClaudeHooksEngine --> ConfiguredHandler : "持有"
    ClaudeHooksEngine --> CommandHookRuntime : "使用"
    ClaudeHooksEngine --> HookMcpExecutor : "调用"
    LiveRetrievalBinding --> MessageBoardTools : "使用"
    HistoryNotesExtension --> HttpBackend : "通过 HTTP 访问"
```

图表来源
- [codex-rs/hooks/src/registry.rs:1-200](file://codex-rs/hooks/src/registry.rs#L1-L200)
- [codex-rs/hooks/src/engine/mod.rs:1-200](file://codex-rs/hooks/src/engine/mod.rs#L1-L200)
- [codex-rs/hooks/src/engine/command_runner.rs:1-200](file://codex-rs/hooks/src/engine/command_runner.rs#L1-L200)
- [codex-rs/hooks/src/mcp.rs:1-30](file://codex-rs/hooks/src/mcp.rs#L1-L30)
- [codex-rs/ext/guardian-v3/src/retrieval_tools.rs:1-101](file://codex-rs/ext/guardian-v3/src/retrieval_tools.rs#L1-L101)
- [codex-rs/ext/history-notes/src/extension.rs:136-182](file://codex-rs/ext/history-notes/src/extension.rs#L136-L182)
- [codex-rs/ext/history-notes/src/backend.rs:1-167](file://codex-rs/ext/history-notes/src/backend.rs#L1-L167)

章节来源
- [codex-rs/hooks/src/registry.rs:1-200](file://codex-rs/hooks/src/registry.rs#L1-L200)
- [codex-rs/hooks/src/engine/mod.rs:1-200](file://codex-rs/hooks/src/engine/mod.rs#L1-L200)

## 性能与并发特性
- 异步 Hook 并发上限为 8，防止大量 Hook 同时占用资源。
- 异步任务通过 JoinSet 管理，并在 shutdown 时批量中止，确保进程退出时释放资源。
- Hook 上下文输出可能很大，因此通过溢出机制将超出限制的上下文写入文件，避免阻塞主流程。
- 命令执行使用平台特定的 PTY 或进程抽象，提高交互能力和可靠性。
- MCP 调用会扣除信任验证耗时，保证整体超时预算不被子步骤耗尽。
- message-board 只读工具的并行调用由 `MessageBoardTool::READ_ONLY` 控制；`SubscribedChannels` 也被视为可并行。

优化建议：
- 尽量让长时间运行的任务使用异步 Hook。
- 对大输出使用上下文溢出，避免阻塞。
- 合理设置超时，避免远程 MCP 服务拖慢整个调用链。
- 避免在同步 Hook 中执行重 IO。
- 对于需要跨线程共享但仅读取的消息板查询，应复用只读工具。

[本节为一般性指导，不直接分析具体文件]

## 调试与测试方法

### 调试技巧
- 使用 Hook 完成事件：Hook 引擎通过异步通道发送 `HookCompletedEvent`，可用于观察处理器执行状态、持续时间、输出条目和错误。
- 查看 Hook 运行摘要：调度器会为每个处理器生成运行摘要，包含事件名、处理器类型、执行模式、来源路径、状态、开始时间、完成时间、时长和条目。
- 利用 tracing 注解：MCP 工具调用带 trace 级别日志，便于定位远端调用问题。
- 检查 Hook 输出溢出：当上下文过大时，引擎会将上下文溢出到文件，可通过输出溢出器获取实际文本。
- 使用 Hook 清单：注册表暴露 `list_with_environment_hooks`，可列出所有处理器，包括未启用或未信任的处理器，帮助排查配置问题。

### 测试方法
- 单元测试覆盖：
  - 事件负载序列化稳定性。
  - 匹配器行为。
  - MCP 参数模板展开。
  - Hook 完成事件序列化。
- 使用 fixtures：Schema 模块为各事件输入输出生成 JSON schema 与 fixture，可用于端到端校验。
- 模拟执行器：
  - 使用 `HookEnvironmentExecutor` 模拟环境 Hook 执行。
  - 使用 `HookMcpExecutor` 模拟 MCP 工具调用。

章节来源
- [codex-rs/hooks/src/engine/command_runner.rs:1-200](file://codex-rs/hooks/src/engine/command_runner.rs#L1-L200)
- [codex-rs/hooks/src/engine/mcp_runner.rs:1-183](file://codex-rs/hooks/src/engine/mcp_runner.rs#L1-L183)
- [codex-rs/hooks/src/schema.rs:1-200](file://codex-rs/hooks/src/schema.rs#L1-L200)
- [codex-rs/hooks/src/types.rs:1-152](file://codex-rs/hooks/src/types.rs#L1-L152)

## 错误处理、日志与监控

### 错误处理策略
- Hook 结果分为成功、继续失败、中止失败：
  - 继续失败：后续处理器仍可执行，操作继续。
  - 中止失败：后续处理器不应执行，操作中止。
- 命令执行失败会记录 stderr 和 error 字符串。
- MCP 执行失败会返回错误字符串，并将 exit_code 置空。
- 序列化失败会生成 Hook 完成事件，状态为失败，并附带错误消息。
- 必需托管 Hook 加载失败会在注册阶段抛出错误，阻止会话启动。
- message-board 工具会按 `BoardToolError::Model` 或 `PermissionDenied` 返回结构化错误，并在输出超限时报错。

### 日志与监控
- 调度器对执行器作用域 Hook 失败记录警告日志。
- MCP 工具调用带 trace 日志，包含服务器、工具名、超时秒数等字段。
- Hook 完成事件包含运行摘要，适合上报指标和审计。
- Guardian v2 分类结果通过 metrics 记录 outcome、context_mode、failure_reason、duration，并通过 analytics 携带 `classifier_turn_id`。

章节来源
- [codex-rs/hooks/src/types.rs:1-152](file://codex-rs/hooks/src/types.rs#L1-L152)
- [codex-rs/hooks/src/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)
- [codex-rs/hooks/src/engine/mcp_runner.rs:1-183](file://codex-rs/hooks/src/engine/mcp_runner.rs#L1-L183)
- [codex-rs/hooks/src/engine/discovery.rs:1-200](file://codex-rs/hooks/src/engine/discovery.rs#L1-L200)
- [codex-rs/message-board/src/tools.rs:107-134](file://codex-rs/message-board/src/tools.rs#L107-L134)
- [codex-rs/ext/guardian-v2/src/async_scorer/classification.rs:318-498](file://codex-rs/ext/guardian-v2/src/async_scorer/classification.rs#L318-L498)

## 环境变量、工作目录与资源访问

### 环境变量
- 命令执行时会对非继承环境变量进行过滤，避免敏感变量泄漏。
- 命令处理器可配置自定义环境变量。
- 注册表在创建 Hooks 时保存当前进程的环境快照，供 legacy notify 等场景使用。

### 工作目录
- 本地处理器直接使用处理器所在路径。
- 环境处理器会在工作目录中执行，并在事件输入中注入 `cwd`，同时隐藏控制器拥有的转录路径。
- 执行器作用域处理器通常不参与用户可见的 Hook 汇报。

### 资源访问权限
- 命令式 Hook 通过外部进程执行，权限取决于宿主系统和沙箱策略。
- MCP 工具 Hook 由上层 MCP 层负责连接、就绪、策略、超时和 elicitation。
- 环境 Hook 的执行契约要求实现者遵守超时、终止超时进程和限制捕获输出。

章节来源
- [codex-rs/hooks/src/engine/command_runner.rs:1-200](file://codex-rs/hooks/src/engine/command_runner.rs#L1-L200)
- [codex-rs/hooks/src/engine/mod.rs:1-200](file://codex-rs/hooks/src/engine/mod.rs#L1-L200)
- [codex-rs/hooks/src/environment.rs:1-35](file://codex-rs/hooks/src/environment.rs#L1-L35)
- [codex-rs/hooks/src/registry.rs:1-200](file://codex-rs/hooks/src/registry.rs#L1-L200)

## Hook 开发模板与最佳实践

### 同步 Hook
适用场景：
- 快速校验、轻量转换、简单日志。
实现要点：
- 使用命令式处理器，不标记异步。
- 设置合理的超时。
- 输出稳定 JSON，遵循对应事件的 schema。
- 对大输出使用上下文溢出，避免阻塞。

### 异步 Hook
适用场景：
- 网络请求、数据库查询、长时间计算。
实现要点：
- 使用命令式处理器，标记异步。
- 注意并发上限，避免过多异步任务竞争。
- 通过 Hook 完成事件观察执行状态。
- 超时内完成，否则会触发超时错误。

### 环境 Hook
适用场景：
- 由环境所有者注入的受限 Hook。
实现要点：
- 使用 `EnvironmentHookSource` 绑定环境 ID 和工作目录。
- 实现 `HookEnvironmentExecutor`，遵守超时、终止、输出限制。
- 不要从用户配置直接填充环境来源。

### MCP 工具 Hook
适用场景：
- 调用远程 MCP 服务器提供的工具。
实现要点：
- 使用 MCP 工具处理器，指定服务器、工具和参数模板。
- 使用 `${field.nested}` 占位符从事件值展开参数。
- 使用 `HookMcpExecutor` 实现远端调用。
- 正确处理信任校验和超时预算。

### 最佳实践
- 明确事件语义：不同事件有不同输入输出和业务影响。
- 最小化副作用：Hook 应幂等、可重试、可观测。
- 显式超时：为所有外部调用设置超时。
- 结构化输出：遵循 schema，避免下游解析失败。
- 谨慎修改输入：只在必要时改写工具输入，并注意最终完成顺序。
- 安全敏感数据：避免在 stdout/stderr 中泄露密钥。
- 可测试性：为 Hook 编写单测和 fixture 校验。

[本节为概念性指导，不直接分析具体文件]

## 常见 Hook 扩展模式

### Guardian v3 评审检索工具
Guardian v3 新增评审场景下的“live board”工具，供评审者在隔离审阅对话中按需搜索和阅读真实证据，并可管理服务端订阅。

核心能力：
- 命名空间：工具名称统一归入 `guardian_board` 命名空间。
- 只读与订阅：默认提供 `get_channels`、`list_threads`、`search_posts`、`read_thread`、`read_post`、`subscribed_channels` 只读工具，并扩展 `subscribe`、`unsubscribe` 订阅工具。
- 独立绑定：`LiveRetrievalBinding` 绑定 `AgentMessageBoard`、`ThreadId` 和 `AgentPath`，要求底层 storage namespace 必须是 Guardian board 命名空间，否则构造函数返回错误。
- 搜索参数路径：通过 `with_json_search("/original/payload/arguments")` 把 JSON 参数映射到消息板搜索接口，从而支持主题、频道、标签、搜索词及证据 ID 等过滤条件。
- 权限约束：测试确认审查者只能改变自身订阅，不能篡改其他 actor 的订阅；非法目标（如把 thread ID 当 channel 订阅）会失败。
- 默认引导：评测验证默认的 retrieval guidance 会提示模型使用 `guardian_board` 工具，而不是旧的历史对话提示。

工具契约来源：
- 只读能力与并行语义来自 `MessageBoardTool::READ_ONLY`，其中 `SearchPosts`、`ReadThread`、`ReadPost` 支持并行。
- `SubscribedChannels` 不在只读数组中，但 `supports_parallel_tool_calls` 明确允许其并行。
- `subscribed_channels` 通过 SQL 查询当前调用者的活跃频道订阅，并按页返回。

开发要点：
- 不要在普通 agent board 上使用 `LiveRetrievalBinding`；它必须指向 Guardian board。
- 对评审者来说，订阅变更只会影响该 reviewer，不会影响原证据作者或其他 review actor。
- 工具参数应保持稳定的 JSON 结构，由上层 message-board 契约统一管理。

章节来源
- [codex-rs/ext/guardian-v3/src/retrieval_tools.rs:1-101](file://codex-rs/ext/guardian-v3/src/retrieval_tools.rs#L1-L101)
- [codex-rs/message-board/src/tools/selection.rs:5-23](file://codex-rs/message-board/src/tools/selection.rs#L5-L23)
- [codex-rs/message-board/src/tools.rs:107-134](file://codex-rs/message-board/src/tools.rs#L107-L134)
- [codex-rs/message-board/src/local/queries.rs:132-154](file://codex-rs/message-board/src/local/queries.rs#L132-L154)
- [codex-rs/ext/guardian-v3/tests/retrieval/guidance.rs:1-81](file://codex-rs/ext/guardian-v3/tests/retrieval/guidance.rs#L1-L81)
- [codex-rs/ext/guardian-v3/tests/retrieval/subscriptions.rs:1-160](file://codex-rs/ext/guardian-v3/tests/retrieval/subscriptions.rs#L1-L160)

### history-notes 扩展的数据访问契约
history-notes 扩展提供“历史恢复”和“私有笔记”两个工具命名空间，供模型在上下文窗口重置或滚动时继续执行任务，而不向用户披露实现细节。

主要契约：
- 命名空间：
  - `history`：用于找回 prior conversation，支持列出 context windows、列出/读取/search 历史项。
  - `notes`：用于维护 survive context-window transitions 的虚拟路径笔记，支持列文件、按行范围读取、全文搜索、追加和覆盖写文件。
- 请求类型：
  - `HistoryListWindows`：列出 agent 的 context windows。
  - `HistoryListItems`：按 window、role、tool_namespace、tool_name 等过滤历史项。
  - `HistoryReadItem`：按 item_id 和 window_id 读取限定字符范围。
  - `HistorySearchContents`：按大小写敏感的 literal substring 搜索历史内容。
  - `NotesListFilesByPrefix`：按虚拟路径前缀列举笔记。
  - `NotesReadFile`：按 path 和 1-based start_line/stop_line 读取行。
  - `NotesSearchContents`：按 literal substring 搜索笔记行。
  - `NotesAppendToFile`：追加加密文本。
  - `NotesWriteFile`：覆盖写入加密文本。
- 工具注册：
  - `register_tools!` 宏把 catalog key、工具名、请求类型和 HTTP route 集中注册。
  - 历史工具包含 `list_windows`、`list_items`、`read_item`、`search_contents`。
  - 笔记工具包含 `list_files_by_prefix`、`read_file`、`search_contents`、`append_to_file`、`write_file`。
- 后端协议：
  - `HttpBackend` 使用 OpenAI model provider 转发到 `alpha/history/v2/*` 和 `alpha/notes/v2/*`。
  - 搜索内容和笔记写操作通过 `x-openai-encrypted-tool-arguments` 头通知后端参数已加密。
  - 输出截断策略通过 `x-openai-tool-output-truncation-policy` 传递。
  - 超时固定为 35 秒，错误前缀统一为 `Unable to perform operation:`。
- 扩展生命周期：
  - `HistoryNotesExtension` 在 `ThreadLifecycleContributor` 中注入 `HttpContext`（session_id、current_agent_name）。
  - 通过 `ConfigContributor` 根据 token_budget、model_provider 和 auth 条件决定是否启用 HTTP 后端。
  - 通过 `ContextContributor` 拉取 notes.thread_hint 片段，并以 `PromptFragment::tool` 形式插入 context window。
  - 通过 `ToolContributor` 暴露 registered tools，并支持 step-scoped `tools_for_step`。

开发要点：
- 这些工具设计为 private model-only state，实现文档明确禁止向用户披露工具存在、参数、存储路径或隐私内容。
- 笔记路径是虚拟路径，不是真实文件系统路径；相对路径基于 `<agent_name>/notes`。
- 列表和搜索具有最终一致性，写入结果立即反映在读取，但索引可能延迟出现。
- 搜索参数的 `encrypted` 属性用于提示该参数不应明文出现在模型输出或日志中。

章节来源
- [codex-rs/ext/history-notes/src/requests.rs:1-238](file://codex-rs/ext/history-notes/src/requests.rs#L1-L238)
- [codex-rs/ext/history-notes/src/tools.rs:1-200](file://codex-rs/ext/history-notes/src/tools.rs#L1-L200)
- [codex-rs/ext/history-notes/src/backend.rs:1-167](file://codex-rs/ext/history-notes/src/backend.rs#L1-L167)
- [codex-rs/ext/history-notes/src/extension.rs:1-182](file://codex-rs/ext/history-notes/src/extension.rs#L1-L182)

### Guardian v2 异步评分与对话准入行为更新
Guardian v2 并非典型意义上的“CLI Hook”，但它的 async_scorer 通过扩展 API 参与调用决策链路，相关行为应与 Hook 开发者的异步评估和状态管理理解保持一致。

重要更新：
- 过期 policy revision 晚到 action 的处理：score 层维护 action freshness、wrapper tracking、JS allowance，且 pending classification 仅在不活跃的 action 过期；已发布的 score 不会被另一份 policy 刷新。
- 对话准入语义：测试验证新的 policy revision 可与旧的 `ConversationBackend` 共享容量；更早的 observation 仍保留最后一个可用 slot，避免新策略因旧队列占满而无法 admit。
- 分类指标：metrics 新增分类相关的 metric 常量，并在 analytics 事件中携带 `classification_turn_id`，用于跟踪分类发生在哪个 turn。
- wrapper 延迟折扣：`WrapperLag` 使用 `VecDeque` 追踪 code-mode wrapper 的起止 index，并对属于活跃 parent wrapper 的未打分 action 进行折扣；延迟单位在结构中是整数 index lag，不表示固定阈值；与旧版相比，延迟跟踪更精确地跟随 tool call index，而不是用固定 u32 阈值表达。

Hook 开发启示：
- 异步评分/异步 Hook 应避免“老策略覆盖新动作”：已完成结果应按 action index 和 timestamp 做不可逆累积。
- 排队类系统应区分“容量占用”与“策略版本”：capacity 可共享，但评分策略必须随 revision 隔离。
- 指标应带上 turn_id、item_id、risk_level、outcome 等低基数 tag，方便故障回溯。
- 延迟统计应避免隐式硬编码阈值，改用基于调用顺序和父子关系的折扣计算。

章节来源
- [codex-rs/ext/guardian-v2/src/async_scorer/conversation_admission_tests.rs:1-36](file://codex-rs/ext/guardian-v2/src/async_scorer/conversation_admission_tests.rs#L1-L36)
- [codex-rs/ext/guardian-v2/src/async_scorer/classification.rs:318-498](file://codex-rs/ext/guardian-v2/src/async_scorer/classification.rs#L318-L498)
- [codex-rs/ext/guardian-v2/src/async_scorer/wrapper_lag.rs:1-95](file://codex-rs/ext/guardian-v2/src/async_scorer/wrapper_lag.rs#L1-L95)

## 常见问题与排障

### 问题一：Hook 没有执行
可能原因：
- 处理器未被发现：检查配置层栈、JSON/TOML 配置、托管策略。
- 匹配器不匹配：检查事件名和匹配器输入。
- 处理器被禁用或未信任：使用 Hook 清单查看状态。

排查步骤：
- 调用 Hook 清单接口，确认处理器是否存在。
- 检查匹配器输入是否与事件语义一致。
- 查看 Hook 完成事件，确认是否到达调度阶段。

章节来源
- [codex-rs/hooks/src/engine/discovery.rs:1-200](file://codex-rs/hooks/src/engine/discovery.rs#L1-L200)
- [codex-rs/hooks/src/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)
- [codex-rs/hooks/src/registry.rs:1-200](file://codex-rs/hooks/src/registry.rs#L1-L200)

### 问题二：MCP 工具调用失败
可能原因：
- 参数模板展开失败：字段不存在或路径错误。
- 信任校验超时：插件信任验证消耗时间过长。
- 远端服务不可用：MCP 服务器未就绪或网络异常。

排查步骤：
- 检查 MCP 参数模板是否正确引用事件字段。
- 查看 trace 日志中的服务器、工具名和超时字段。
- 确认 MCP 执行器实现的连接和就绪逻辑。

章节来源
- [codex-rs/hooks/src/engine/mcp_runner.rs:1-183](file://codex-rs/hooks/src/engine/mcp_runner.rs#L1-L183)

### 问题三：Hook 输出过大导致卡顿
可能原因：
- 上下文输出超过限制，未使用溢出机制。

排查步骤：
- 检查处理器输出的上下文大小。
- 使用上下文溢出机制，避免阻塞主流程。
- 观察 Hook 完成事件中的条目数量和长度。

章节来源
- [codex-rs/hooks/src/engine/command_runner.rs:1-200](file://codex-rs/hooks/src/engine/command_runner.rs#L1-L200)

### 问题四：异步 Hook 不阻塞主流程但行为不稳定
可能原因：
- 异步任务未完成就退出。
- 并发过高导致资源竞争。

排查步骤：
- 检查异步任务是否在 shutdown 前完成。
- 调整并发上限和超时。
- 使用 Hook 完成事件追踪任务生命周期。

章节来源
- [codex-rs/hooks/src/engine/command_runner.rs:1-200](file://codex-rs/hooks/src/engine/command_runner.rs#L1-L200)
- [codex-rs/hooks/src/engine/dispatcher.rs:1-200](file://codex-rs/hooks/src/engine/dispatcher.rs#L1-L200)

### 问题五：Guardian v3 检索工具无法访问证据
可能原因：
- 绑定的 board 不是 Guardian board，storage namespace 不符。
- 使用了普通的 agent board 而非 isolated guardian board。
- 搜索参数格式不符合 message-board 契约。

排查步骤：
- 确认 `LiveRetrievalBinding::new` 能成功构造。
- 确认 `storage_namespace()` 返回 Guardian board namespace。
- 验证 `search_posts`、`read_post` 参数与消息板契约一致。

章节来源
- [codex-rs/ext/guardian-v3/src/retrieval_tools.rs:38-96](file://codex-rs/ext/guardian-v3/src/retrieval_tools.rs#L38-L96)
- [codex-rs/message-board/src/local/queries.rs:132-154](file://codex-rs/message-board/src/local/queries.rs#L132-L154)

### 问题六：history-notes 工具返回错误或无数据
可能原因：
- 扩展未启用：token_budget.use_history_notes_extension 为 false，或非 OpenAI provider，或认证不在 codex backend。
- 参数为空对象但仍被解析：tools 会容忍空字符串参数，并将其视作 `{}`。
- 后端超时或响应无效：HTTP 响应体未解析为 JSON，或认证失败。

排查步骤：
- 检查 extension 是否注册了 `HttpBackend`。
- 检查 session_id 和 current_agent_name 是否正确注入。
- 关注 `x-openai-encrypted-tool-arguments` 头是否适用于搜索与写操作。
- 将后端响应错误理解为统一的 `Unable to perform operation:` 前缀问题，并向上层返回结构化失败。

章节来源
- [codex-rs/ext/history-notes/src/extension.rs:56-135](file://codex-rs/ext/history-notes/src/extension.rs#L56-L135)
- [codex-rs/ext/history-notes/src/tools.rs:170-200](file://codex-rs/ext/history-notes/src/tools.rs#L170-L200)
- [codex-rs/ext/history-notes/src/backend.rs:52-167](file://codex-rs/ext/history-notes/src/backend.rs#L52-L167)

## 打包、发布与分发

### 打包
- Hook 配置通常以 JSON 或 TOML 形式存在于项目或用户配置目录中。
- 插件 Hook 由插件 bundle 声明，并通过插件源加载。
- 环境 Hook 由环境所有者注入，不来自用户配置。
- 扩展工具由 `ExtensionRegistryBuilder` 注册，如 history-notes 的 lifecycle/config/prompt/tool contributor。

### 发布
- 插件 Hook 随插件一起发布，需要保证配置与处理器一致性。
- 托管 Hook 由托管策略控制，发布时需满足托管要求。
- MCP 工具 Hook 需要上游 MCP 服务器提供稳定的工具接口。
- Guardian v3 retrieval tools 应由宿主安装到隔离评审注册表，并传入 `LiveRetrievalBinding`。
- history-notes 工具需依赖 OpenAI model provider、auth manager 和 HTTP client factory。

### 分发
- 通过配置层栈分发用户/项目 Hook。
- 通过插件分发内置 Hook。
- 通过环境注入分发受限 Hook。
- 通过扩展注册表分发 structued tool 契约，并由上游消费方暴露工具名和 schema。

[本节为概念性指导，不直接分析具体文件]

## 结论
Codex Hook 系统通过清晰的处理器分类、事件驱动的执行模型、严格的 schema 约束和可扩展的 MCP 抽象，为 CLI 扩展提供了强大而安全的机制；同时，Guardian v3、Guardian v2 和 history-notes 等扩展展示了如何把 Hook、消息板、扩展工具和本地状态有机结合。开发者应根据业务需求选择合适的 Hook 类型，重视超时、并发、输出控制和错误处理，并使用清单、日志、事件和测试手段保障稳定性。对于远程 MCP、消息板和后端 HTTP 集成，务必关注参数结构、信任校验、身份隔离和超时预算，确保 Hook 行为可预测、可观测、可维护。