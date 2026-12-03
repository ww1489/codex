# 执行命令 (exec)

<cite>
**本文引用的文件**   
- [docs/exec.md](file://docs/exec.md)
- [codex-rs/cli/src/main.rs](file://codex-rs/cli/src/main.rs)
- [codex-rs/utils/cli/src/shared_options.rs](file://codex-rs/utils/cli/src/shared_options.rs)
- [codex-rs/exec/Cargo.toml](file://codex-rs/exec/Cargo.toml)
- [codex-rs/exec/src/cli.rs](file://codex-rs/exec/src/cli.rs)
- [codex-rs/exec/src/lib.rs](file://codex-rs/exec/src/lib.rs)
- [codex-rs/exec/src/event_processor.rs](file://codex-rs/exec/src/event_processor.rs)
- [codex-rs/exec/src/event_processor_with_human_output.rs](file://codex-rs/exec/src/event_processor_with_human_output.rs)
- [codex-rs/exec/src/event_processor_with_jsonl_output.rs](file://codex-rs/exec/src/event_processor_with_jsonl_output.rs)
- [codex-rs/exec/src/exec_events.rs](file://codex-rs/exec/src/exec_events.rs)
- [codex-rs/exec/src/remote.rs](file://codex-rs/exec/src/remote.rs)
- [codex-rs/environment-id/src/lib.rs](file://codex-rs/environment-id/src/lib.rs)
- [codex-rs/core/src/environment_selection.rs](file://codex-rs/core/src/environment_selection.rs)
- [codex-rs/apply-patch/src/lib.rs](file://codex-rs/apply-patch/src/lib.rs)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [多环境 turn 目标约束](#多环境-turn-目标约束)
7. [依赖关系分析](#依赖关系分析)
8. [性能考虑](#性能考虑)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 简介

`codex exec` 是 Codex 的非交互执行入口。它用于在自动化、批处理和持续集成环境中启动一个“一次性”会话：把提示词发送给模型代理，让代理在工作区中生成代码、运行命令或修改文件，并把结果输出给调用方。

官方文档对外部说明的指向如下：

- 非交互模式概述位于仓库中的 `docs/exec.md`，并指向 OpenAI 开发者站点的非交互模式文档。

当前仓库中的公开文档没有直接列出完整参数表；完整的选项语义需要结合 CLI 定义和实现逻辑一起理解。

**章节来源**
- [docs/exec.md:1-3](file://docs/exec.md#L1-L3)

## 项目结构

`codex exec` 不是单一脚本，而是由多个 Rust crate 协作实现的：

| 路径 | 职责 |
|---|---|
| `codex-rs/exec` | 非交互执行的二进制入口、CLI 定义、事件处理器、工作区与线程管理逻辑，以及远端应用服务器连接能力。 |
| `codex-rs/cli` | 顶层多命令入口，将 `codex exec` 接入整体命令行界面，并提供交互式远程端点解析等共享能力。 |
| `codex-rs/utils/cli` | 共享 CLI 选项，包括模型、沙箱、工作目录、工作树等跨命令复用参数。 |
| `codex-rs/app-server-client` | 本地进程内应用服务器客户端与远端 WebSocket 客户端的统一抽象。 |
| `codex-rs/app-server-protocol` | 线程、轮次、工具调用、沙箱、使用量等协议类型。 |
| `codex-rs/core` | 配置加载、会话状态、Git 仓库、权限策略等核心能力，也包含 turn 执行环境的选择与校验。 |
| `codex-rs/environment-id` | 新 crate，用于表达已注册执行器 ID 与其在 session 中的模型侧别名这一成对类型。 |
| `codex-rs/protocol` | 协议数据结构、线程、轮次、使用量等公共类型。 |

```mermaid
graph TB
    ExecMain["codex-exec 主入口<br/>codex-rs/exec/src/main.rs"] --> ExecCli["exec CLI 定义<br/>codex-rs/exec/src/cli.rs"]
    CliMain["顶层 CLI<br/>codex-rs/cli/src/main.rs"] --> ExecCli
    ExecCli --> ExecLib["exec 执行逻辑<br/>codex-rs/exec/src/lib.rs"]
    ExecLib --> RemoteExec["远端执行分支<br/>remote.rs"]
    ExecLib --> SharedOptions["共享 CLI 选项<br/>shared_options.rs"]
    ExecLib --> HumanOutput["人类可读事件处理器"]
    ExecLib --> JsonOutput["JSONL 事件处理器"]
    ExecLib --> ProtocolEvents["协议事件模型<br/>exec_events.rs"]
    ExecLib --> AppServerClient["应用服务器客户端"]
    ExecLib --> EnvSelection["执行环境选择<br/>core/src/environment_selection.rs"]
    EnvSelection --> EnvIdPair["环境 ID 配对类型<br/>environment-id/src/lib.rs"]
    EnvSelection --> ApplyPatch["补丁工具签名<br/>apply-patch/src/lib.rs"]
    AppServerClient --> AppServerProtocol["应用服务器协议"]
    RemoteExec --> AppServerClient
```

**图表来源**
- [codex-rs/exec/src/cli.rs:1-80](file://codex-rs/exec/src/cli.rs#L1-L80)
- [codex-rs/exec/src/lib.rs:1-90](file://codex-rs/exec/src/lib.rs#L1-L90)
- [codex-rs/exec/src/remote.rs:1-148](file://codex-rs/exec/src/remote.rs#L1-L148)
- [codex-rs/cli/src/main.rs:72-120](file://codex-rs/cli/src/main.rs#L72-L120)
- [codex-rs/core/src/environment_selection.rs:1-60](file://codex-rs/core/src/environment_selection.rs#L1-L60)
- [codex-rs/environment-id/src/lib.rs:1-37](file://codex-rs/environment-id/src/lib.rs#L1-L37)

**章节来源**
- [codex-rs/exec/Cargo.toml:1-86](file://codex-rs/exec/Cargo.toml#L1-L86)
- [codex-rs/exec/src/cli.rs:1-80](file://codex-rs/exec/src/cli.rs#L1-L80)
- [codex-rs/exec/src/lib.rs:1-90](file://codex-rs/exec/src/lib.rs#L1-L90)
- [codex-rs/cli/src/main.rs:72-120](file://codex-rs/cli/src/main.rs#L72-L120)

## 核心组件

### 非交互执行入口

`codex exec` 的实际二进制由 `codex-rs/exec/src/main.rs` 提供。它做两件事：

1. 解析顶层配置覆盖和内部 `Cli`。
2. 根据程序名分发到普通 exec 流程或 Linux 沙箱专用流程。

当程序名为 `codex-linux-sandbox` 时，同一二进制会切换到独立分支；否则走正常的非交互执行流程。

**章节来源**
- [codex-rs/exec/src/main.rs:1-48](file://codex-rs/exec/src/main.rs#L1-L48)

### CLI 语法与子命令

`codex exec` 的命令语法定义为：

```
codex exec [OPTIONS] [PROMPT]
codex exec [OPTIONS] <COMMAND> [ARGS]
```

可用子命令包括：

| 子命令 | 用途 | 关键行为 |
|---|---|---|
| 无子命令 | 创建新会话并提交提示词 | 默认非交互执行模式。 |
| `resume` | 恢复历史会话 | 支持按 ID 或最近一次会话恢复，并可附加图片与提示词。 |
| `fork` | 复制历史会话 | 支持按会话 ID 或线程名称复制，并可附加图片与提示词。 |
| `review` | 代码审查 | 支持未提交变更、指定基分支或指定提交。 |

对于 `resume`，存在一个特殊语义：如果使用了 `--last` 且没有显式提示词，则位置参数会被重新解释为提示词，而不是会话 ID。

**章节来源**
- [codex-rs/exec/src/cli.rs:1-200](file://codex-rs/exec/src/cli.rs#L1-L200)
- [codex-rs/exec/src/cli.rs:201-347](file://codex-rs/exec/src/cli.rs#L201-L347)

### 共享 CLI 选项

许多选项来自共享 CLI 定义，供交互式与非交互模式共用：

| 选项 | 简写 | 含义 |
|---|---:|---|
| `--image` | `-i` | 附加到初始提示词的图片文件，可重复。 |
| `--model` | `-m` | 指定使用的模型。 |
| `--oss` | — | 使用开源提供方。 |
| `--local-provider` | — | 指定本地提供方，如 LM Studio 或 Ollama。 |
| `--profile` | `-p` | 叠加用户配置 profile。 |
| `--sandbox` | `-s` | 选择沙箱策略。 |
| `--approve-for-me` | — | 自动审批并通过工作区写入沙箱处理审批请求。 |
| `--dangerously-bypass-approvals-and-sandbox` | — | 跳过确认和沙箱，仅适用于外部已隔离环境。 |
| `--dangerously-bypass-hook-trust` | — | 绕过钩子信任检查，仅适用于自动化场景。 |
| `--cd` | `-C` | 指定工作目录。 |
| `--worktree` | — | 在新托管 Git worktree 中运行。 |
| `--add-dir` | — | 增加可写目录。 |

这些选项通过 `SharedCliOptions` 暴露，并在 exec 中进一步组合、验证和转换。

**章节来源**
- [codex-rs/utils/cli/src/shared_options.rs:1-200](file://codex-rs/utils/cli/src/shared_options.rs#L1-L200)

### exec 专属选项

exec 模块扩展了以下选项：

| 选项 | 简写 | 含义 |
|---|---:|---|
| `--strict-config` | — | 配置中出现未知字段时报错。 |
| `--thread-source` | — | 新建或分叉线程的来源分类。 |
| `--cyber-access-program` | — | 针对 OpenAI provider 的实验性访问程序控制。 |
| `--skip-git-repo-check` | — | 允许在非 Git 仓库中运行。 |
| `--trust` | — | 保存项目信任决策。 |
| `--ephemeral` | — | 不持久化会话文件。 |
| `--ignore-user-config` | — | 不加载用户配置，但认证仍使用 `$CODEX_HOME`。 |
| `--ignore-rules` | — | 不加载用户或项目的 execpolicy `.rules` 文件。 |
| `--output-schema` | — | 指定模型最终响应格式的 JSON Schema 文件。 |
| `--color` | — | 控制颜色输出：`auto`、`always`、`never`。 |
| `--json` | — | 以 JSONL 形式打印事件。 |
| `--output-last-message` | `-o` | 将代理最后一条消息写入文件。 |
| `PROMPT` | — | 位置参数形式的提示词。 |

注意：`--json` 还有别名 `--experimental-json`，表明其历史演进可能包含稳定性调整，但当前实现仍以 JSONL 事件流为主。

**章节来源**
- [codex-rs/exec/src/cli.rs:1-200](file://codex-rs/exec/src/cli.rs#L1-L200)

### 远端执行模式 (`--remote`)

exec 支持两种执行路径：

| 路径 | 行为 |
|---|---|
| 本地嵌入式执行（默认） | 解析配置、初始化本地 app-server、创建工作区和线程、处理事件循环。 |
| 远端执行 | 检测到远端端点后，直接通过 `RemoteAppServerClient::connect` 连接已有应用服务器，跳过本地 embedded app-server 启动。 |

`--remote ADDR` 指定远端端点地址；`--remote-auth-token-env ENV_VAR` 从环境变量读取远端 WebSocket bearer token。两者共同构成远端连接的凭据和通道配置。

```mermaid
flowchart TD
    Start["解析 codex exec 参数"] --> CheckRemote{"是否提供 --remote"}
    CheckRemote -->|否| LocalPath["本地嵌入执行流程<br/>启动本地 app-server 与工作区"]
    CheckRemote -->|是| ValidateRemote["校验可选参数"]
    ValidateRemote --> Allowed{"是否只包含 prompt、resume by UUID、输出相关选项"}
    Allowed -->|是| Connect["RemoteAppServerClient::connect 建立连接"]
    Allowed -->|否| Error["立即报错：远程端应由服务端完成全部配置"]
    Connect --> ResumeCheck{"是否通过 resume 提供线程 UUID"}
    ResumeCheck -->|是| Resume["ThreadResume(thread_id, exclude_turns=true)"]
    ResumeCheck -->|否| NewThread["ThreadStart(approval_policy=Never)"]
    ResumeCheck --> ValidateStatus["校验 thread.status 不包含 active turn"]
    NewThread --> EmitStarted["EventProcessor.print_thread_started(thread.id)"]
    EmitStarted --> TurnStart["TurnStart(input=prompt, trigger=\"exec\")"]
    Resume --> TurnStart
    TurnStart --> EventLoop["finish_turn 进入事件循环"]
    EventLoop --> End(["结束"])
```

**图表来源**
- [codex-rs/exec/src/remote.rs:1-148](file://codex-rs/exec/src/remote.rs#L1-L148)

#### 受支持的用法

`--remote` 明确支持三类输入：

1. **提示词**：`codex exec --remote 地址 "提示词"`。
2. **按 UUID 恢复线程并继续**：`codex exec --remote 地址 -- exec resume SESSION_ID "额外提示词"`。
3. **输出相关选项**：如 `--json`、`--color`、`--output-last-message`、以及标准错误诊断输出控制。

其中，`resume` 在远端模式下必须满足以下条件：

- 使用明确的 `SESSION_ID`，且该 ID 能够被解析为 `Uuid`。
- 不能同时使用 `--last`。
- 不能同时使用 `--all`。
- 不能附带 `--image`。

这表示远端 resume 只能基于线程 UUID 精确恢复一个已知会话；它不支持“最近一个会话”“所有会话”或附加图片这类需要在本地解析工作区历史的语义。

#### 禁止的选项

`--remote` 要求远端执行只携带提示词、resume by UUID 和输出选项；其他所有代理与环境配置必须在服务端完成。具体禁止项包括：

| 类别 | 禁止选项 | 原因说明 |
|---|---|---|
| 信任与配置 | `--trust`、`--ignore-user-config`、`--ignore-rules`、`--strict-config` | 这些选项属于本地项目信任与配置加载逻辑。 |
| 会话生命周期 | `--ephemeral`、`--thread-source` | 会话持久化与来源分类应作用于服务端线程。 |
| 实验访问 | `--cyber-access-program` | 访问程序控制属于服务端或模型侧能力。 |
| 输出格式约束 | `--output-schema` | 远端模式下不应由 exec 客户端再次强加 output schema。 |
| 配置覆盖 | config_overrides.raw_overrides.is_empty() | 避免本地 CLI 注入与应用服务器实际配置冲突。 |
| 图片和模型 | `--image*`、`--model`、`--oss`、`--oss_provider`、`--profile` | 媒体输入和模型选择应在服务端上下文决定。 |
| 沙箱与工作区 | `--sandbox`、`--cd`、`--worktree`、`--add-dir`、自动审核标志 | 沙箱、目录和工作区边界属于服务端的执行环境。 |

任何上述被禁止选项一旦出现，`run` 会使用断言检查并立即返回错误，不会尝试连接远端，也不会执行本地流程。

#### 连接与会话处理

远端执行直接使用统一的 `AppServerClient` 抽象：

```rust
let client = AppServerClient::Remote(
    RemoteAppServerClient::connect(RemoteAppServerConnectArgs {
        required_human_approval: false,
        endpoint,
        client_name: "codex_exec",
        client_version: env!("CARGO_PKG_VERSION"),
        experimental_api: true,
        mcp_server_openai_form_elicitation: false,
        opt_out_notification_methods: Vec::new(),
        channel_capacity: DEFAULT_IN_PROCESS_CHANNEL_CAPACITY,
    })
    .await?,
);
```

关键行为：

- 远端线程始终启用 `approval_policy = Never`，即自动批准；这符合非交互执行语义，因为 exec 不再具备交互式审批能力。
- 新线程创建后，先通过 `ThreadResume` 或 `ThreadStart` 取得线程对象，再打印 `thread.started` 事件。
- 在发起 `TurnStart` 前，检查线程状态；如果目标线程已存在活跃轮次，会抛出错误：“remote thread already has an active turn”。
- Ctrl+C 通过 Tokio signal channel 转为中断通知，交由已有的 finish 流程处理。

#### 事件处理复用

远端模式并不另实现一套事件处理器，而是复用本地路径的处理器选择逻辑：

- `--json` 走 `EventProcessorWithJsonOutput`。
- 否则走 `EventProcessorWithHumanOutput`。
- `--output-last-message` 对应的 bound output 也由相同路径打开。
- `--color` 的 `always` / `never` / `auto` 在人类可读模式下直接映射到 ANSI 开关。
- `RequestIdSequencer` 用于组织客户端请求序列，保证 turn 生命周期与事件对应。

因此，从调用方视角看，远端执行的输出格式和本地执行保持一致；差异主要在配置传播范围、线程创建语义和可接受参数集合上。

#### 错误行为

远端模式的错误可分为四类：

1. **参数校验失败**  
   如果启用了任何远端禁止的选项，或 `resume` 缺少有效的 UUID，或在本地模式以外使用了 `review`、`fork` 等不被支持的子命令，会在连接之前直接报错。

2. **连接失败**  
   远端 WebSocket 连接建立失败，错误来自 `RemoteAppServerClient::connect` 返回值。

3. **线程不可用**  
   恢复或新建线程后，若线程已是活跃状态，会拒绝执行并报错。

4. **轮次执行失败**  
   与普通 exec 一样，最终状态取决于事件循环；JSONL 模式中可通过 `turn.failed`、`error` 判断。

```mermaid
flowchart TD
    Params["传入 --remote 参数"] --> Forbidden{"是否含有禁止选项"}
    Forbidden -->|是| ParamError["返回参数错误"]
    Forbidden -->|否| ParseCommand["解析子命令"]
    ParseCommand --> IsResume{"是否为 resume"}
    IsResume -->|是| ValidateUuid{"是否有有效 UUID<br/>且未使用 --last / --all --images"}
    ValidateUuid -->|否| ResumeError["返回 resume 参数错误"]
    ValidateUuid -->|是| Connect["建立远程连接"]
    IsResume -->|否| ValidateSupported{"是否支持 subcommand"}
    ValidateSupported -->|否| CmdError["返回命令不支持错误"]
    ValidateSupported -->|是| Connect
    Connect --> ThreadOp["获取或恢复线程"]
    ThreadOp --> Active{"是否已有 active turn"}
    Active -->|是| BusyError["拒绝执行：线程已有活动轮次"]
    Active -->|否| TurnStart["提交 TurnStart"]
    TurnStart --> Done["事件循环完成"]
```

**图表来源**
- [codex-rs/exec/src/remote.rs:1-148](file://codex-rs/exec/src/remote.rs#L1-L148)

## 架构总览

非交互执行的整体流程可以概括为：

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant CliMain as "顶层 CLI"
    participant Exec as "exec 执行核心"
    participant Remote as "远端分支"
    participant Processor as "事件处理器"
    participant Server as "应用服务器"
    
    Caller->>CliMain: "执行 codex exec"
    CliMain->>Exec: "传递 CLI 与配置"
    Exec->>Exec: "检测是否启用 --remote"
    alt 远端模式
        Exec->>Remote: "remote::run(cli, endpoint)"
        Remote->>Server: "RemoteAppServerClient::connect"
        Remote->>Server: "ThreadStart / ThreadResume"
        Remote->>Server: "TurnStart(trigger=\"exec\")"
    else 本地模式
        Exec->>Server: "启动本地 app-server 与工作区"
        Exec->>Server: "ThreadStart / ThreadResume"
        Exec->>Server: "TurnStart"
    end
    Server-->>Processor: "事件通知"
    Processor-->>Caller: "标准输出或错误输出"
```

**图表来源**
- [codex-rs/exec/src/remote.rs:60-148](file://codex-rs/exec/src/remote.rs#L60-L148)
- [codex-rs/exec/src/lib.rs:273-360](file://codex-rs/exec/src/lib.rs#L273-L360)
- [codex-rs/exec/src/lib.rs:1275-1480](file://codex-rs/exec/src/lib.rs#L1275-L1480)

## 详细组件分析

### 提示词输入方式

exec 支持多种提示词输入方式：

1. **位置参数提示词**  
   `codex exec "请帮我重构这个函数"`。

2. **从标准输入读取提示词**  
   - 管道输入时，如果没有位置参数，则标准输入作为提示词。
   - 使用 `-` 作为位置参数时，强制从标准输入读取。
   - 同时提供位置参数和管道输入时，标准输入被追加为上下文块，而不是替代提示词。

3. **带图片的提示词**  
   通过 `--image` 附加图片文件，图片会在提示词前附加。

4. **恢复或复制会话时的提示词**  
   `resume` 和 `fork` 都支持在恢复或复制后发送额外提示词。

5. **审查模式的提示词**  
   `review` 可通过位置参数或 `-` 从标准输入读取自定义审查指令。

在远端执行模式中，提示词来源遵循同样的本地语义：没有子命令时使用根提示词，`resume` 时合并额外提示词，然后包装成 `UserInput::Text` 提交。

```mermaid
flowchart TD
    Start["开始解析提示词"] --> HasPositional{"是否提供位置参数?"}
    HasPositional -->|是| IsDash{"是否为 '-'?"}
    IsDash -->|是| ForceStdin["强制从标准输入读取提示词"]
    IsDash -->|否| StdinBehavior["判断标准输入行为"]
    HasPositional -->|否| StdinBehavior
    StdinBehavior --> Piped{"标准输入是否被管道填充?"}
    Piped -->|是| AppendContext["作为附加上下文追加"]
    Piped -->|否| UsePositional["使用位置参数提示词"]
    ForceStdin --> End(["完成"])
    AppendContext --> End
    UsePositional --> End
```

**图表来源**
- [codex-rs/exec/src/lib.rs:2468-2544](file://codex-rs/exec/src/lib.rs#L2468-L2544)

**章节来源**
- [codex-rs/exec/src/cli.rs:1-200](file://codex-rs/exec/src/cli.rs#L1-L200)
- [codex-rs/exec/src/cli.rs:201-347](file://codex-rs/exec/src/cli.rs#L201-L347)
- [codex-rs/exec/src/lib.rs:2468-2544](file://codex-rs/exec/src/lib.rs#L2468-L2544)
- [codex-rs/exec/src/remote.rs:30-57](file://codex-rs/exec/src/remote.rs#L30-L57)

### 超时设置

在当前源码中，没有找到面向 `codex exec` 用户的 `--timeout` 参数定义。超时通常由更高层的应用服务器、网络客户端、重试机制或 CI/CD 平台控制，而不是直接暴露为 exec 子命令的参数。

这意味着：

- 不能假定 `codex exec --timeout 60` 可用。
- 超时相关行为应优先参考 CI/CD 平台的任务超时配置。
- 若需要精细控制，应关注应用服务器端、HTTP 客户端或远程执行环境的超时策略。

**章节来源**
- [codex-rs/exec/src/cli.rs:1-200](file://codex-rs/exec/src/cli.rs#L1-L200)
- [codex-rs/utils/cli/src/shared_options.rs:1-200](file://codex-rs/utils/cli/src/shared_options.rs#L1-L200)

### 工作目录配置

工作目录由 `--cd` 或 `-C` 控制。exec 会：

1. 接收 CLI 传入的工作目录。
2. 将其规范化为绝对路径。
3. 用于配置加载、工作树解析和后续线程运行的默认工作目录。
4. 在提交 `turn/start` 时，将默认工作目录传给服务端。

此外，`--worktree` 会创建一个托管 Git worktree，并将 exec 限制在受管工作区中。它与以下选项互斥或不兼容：

- 与 `--ignore-user-config` 不兼容。
- 与 `--ephemeral` 不兼容。
- 不支持 `resume`。
- 不支持 `review`。

在远端执行模式中，`--cd`、`--worktree` 和 `--add-dir` 均被禁止，因为这些工作区边界应通过服务端环境进行配置。

**章节来源**
- [codex-rs/utils/cli/src/shared_options.rs:1-200](file://codex-rs/utils/cli/src/shared_options.rs#L1-L200)
- [codex-rs/exec/src/lib.rs:320-380](file://codex-rs/exec/src/lib.rs#L320-L380)
- [codex-rs/exec/src/lib.rs:1275-1480](file://codex-rs/exec/src/lib.rs#L1275-L1480)
- [codex-rs/exec/src/remote.rs:8-57](file://codex-rs/exec/src/remote.rs#L8-L57)

### 沙箱选项

exec 的沙箱行为由共享 CLI 选项决定，核心选项包括：

| 选项 | 行为 |
|---|---|
| `--sandbox` | 显式选择沙箱策略。 |
| `--approve-for-me` | 自动审批，并使用工作区写入沙箱。 |
| `--dangerously-bypass-approvals-and-sandbox` | 完全跳过确认和沙箱，进入危险的全权限模式。 |
| `--dangerously-bypass-hook-trust` | 绕过钩子信任检查。 |

当启用 `--dangerously-bypass-approvals-and-sandbox` 时，exec 会把沙箱模式转换为危险全权限模式。该选项主要用于外部已经隔离的环境。

仓库中还定义了独立的沙箱调试命令，例如：

- Seatbelt（macOS）。
- Landlock（Linux）。
- Windows 受限令牌沙箱。

这些命令有自己的 `--sandbox-state-json`、`--permission-profile`、`--cd`、`--allow-unix-socket` 等平台特定选项，但它们与 `codex exec` 不同。

在远端执行模式中，所有沙箱和环境策略都应通过服务端配置确定，exec 不允许通过命令行再次注入沙箱行为。

**章节来源**
- [codex-rs/utils/cli/src/shared_options.rs:1-200](file://codex-rs/utils/cli/src/shared_options.rs#L1-L200)
- [codex-rs/cli/src/lib.rs:1-191](file://codex-rs/cli/src/lib.rs#L1-L191)
- [codex-rs/exec/src/lib.rs:340-360](file://codex-rs/exec/src/lib.rs#L340-L360)
- [codex-rs/exec/src/remote.rs:8-57](file://codex-rs/exec/src/remote.rs#L8-L57)

### 输出格式

exec 支持两种主要输出模式：

#### 人类可读模式

默认情况下，exec 使用人类可读输出：

- 标准错误用于进度、状态、命令执行摘要和渲染后的最终消息。
- 标准输出只保留最终消息，以便脚本能安全捕获模型回复。
- 颜色由 `--color` 控制，并根据终端能力自动推断。

人类可读处理器会渲染：

- 命令执行状态。
- MCP 工具调用状态。
- Web 搜索。
- 补丁应用状态。
- 代理消息。
- 推理摘要。
- 使用量信息。

远端执行同样采用 `EventProcessorWithHumanOutput`，区别在于人类可读处理器构造时不注入本地配置文件。

#### JSONL 模式

使用 `--json` 或 `--experimental-json` 时，标准输出变为结构化 JSONL 事件流：

- 每个事件一行。
- 事件类型包括线程启动、轮次开始、轮次完成、轮次失败、项开始、项更新、项完成、错误等。
- 其他诊断信息仍写入标准错误。

JSONL 事件模型包括：

| 事件或类型 | 含义 |
|---|---|
| `thread.started` | 新线程启动。 |
| `turn.started` | 新轮次开始。 |
| `turn.completed` | 轮次成功完成，附带使用量。 |
| `turn.failed` | 轮次失败，附带错误事件。 |
| `item.started` | 某个项开始。 |
| `item.updated` | 项状态更新。 |
| `item.completed` | 项到达终态。 |
| `error` | 不可恢复的错误事件。 |

远端执行与本地执行复用相同的 JSONL 事件模型，这使得消费端对两种执行路径可以使用一致的事件处理逻辑。

**章节来源**
- [codex-rs/exec/src/lib.rs:1-100](file://codex-rs/exec/src/lib.rs#L1-L100)
- [codex-rs/exec/src/event_processor_with_human_output.rs:1-200](file://codex-rs/exec/src/event_processor_with_human_output.rs#L1-L200)
- [codex-rs/exec/src/event_processor_with_jsonl_output.rs:1-200](file://codex-rs/exec/src/event_processor_with_jsonl_output.rs#L1-L200)
- [codex-rs/exec/src/exec_events.rs:1-200](file://codex-rs/exec/src/exec_events.rs#L1-L200)
- [codex-rs/exec/src/remote.rs:58-148](file://codex-rs/exec/src/remote.rs#L58-L148)

### 返回码与错误处理

exec 的错误处理分为两类：

1. **调用阶段错误**  
   例如配置加载失败、参数冲突、工作树初始化失败、远端参数校验失败或连接失败，通常会直接退出。

2. **执行阶段错误**  
   在事件循环中，exec 跟踪是否收到致命错误或失败的轮次。当轮次完成状态为失败或被中断时，会标记错误。

当前源码中没有看到明确的 `return_code` 变量或基于该变量的退出码映射逻辑。因此，不能简单断言所有失败都会返回固定的非零退出码；实际行为取决于具体错误路径和异常处理。

推荐在自动化中这样判断：

- 优先检查进程退出码。
- 对 JSONL 模式，还要检查标准输出事件流中是否存在 `turn.failed` 或 `error` 事件。
- 对人类可读模式，检查标准错误中的状态信息和是否写入了最终消息文件。
- 在使用远端模式时，同时区分“客户端参数错误”和“远端服务错误”，因为前者通常发生在本地进程退出阶段。

**章节来源**
- [codex-rs/exec/src/lib.rs:1275-1480](file://codex-rs/exec/src/lib.rs#L1275-L1480)
- [codex-rs/exec/src/event_processor.rs:1-47](file://codex-rs/exec/src/event_processor.rs#L1-L47)
- [codex-rs/exec/src/remote.rs:8-148](file://codex-rs/exec/src/remote.rs#L8-L148)

## 多环境 turn 目标约束

Codex 的 turn 可以在单个线程中同时选择多个执行环境。当存在多个目标环境时，工具调用不能隐式落到某个执行器上，否则会在工作区尚未就绪的执行器上产生不可预期的文件修改或命令执行。为此，本组变更新增了专用的类型来源，并为 exec 相关的 executor 工具补充显式 target 规则。

### 新 crate 作为环境 ID 成对类型的来源

`codex-rs/environment-id` crate 定义了执行器路由 ID 与 session 中模型侧别名的配对类型：

| 符号 | 作用 |
|---|---|
| `RegisteredEnvironmentId` | 已在 `EnvironmentManager` 中注册的执行器标识。 |
| `ModelEnvironmentId` | 在该 session 中分配给某一执行器的模型侧别名。 |
| `EnvironmentIdPair{registered, model}` | 在一次 turn 内绑定两者的成对结构。 |

该结构实现了 `ModelIdKind`，固定 `PREFIX` 与键、别名两种类型，并通过 `from_parts` 从注册 ID 与模型别名构造实例。crate 还通过 `pub use` 重导出 `RegisteredEnvironmentId` 与 `ModelEnvironmentId`，使 `codex-core` 可以直接使用。

**章节来源**
- [codex-rs/environment-id/src/lib.rs:1-37](file://codex-rs/environment-id/src/lib.rs#L1-L37)

### 每执行器 ID 分配会话级别名

`TurnEnvironmentSnapshot` 提供了 `environment_ids(mapping)` 方法。它按 `registered_ids()` 确定的顺序遍历每个已注册执行器 ID，通过 `SessionModelIdMapping::get_or_assign` 分配并缓存 session 内的模型别名，最终返回按捕获选择顺序排列的 `EnvironmentIdPair` 列表。该方法还负责在分配失败时包装为 `Fatal` 错误，从而避免把未分配 ID 泄漏给下游工具。

这保证了 `apply_patch`、`exec_command` 等 executor 工具拿到的是“注册 ID → 本 session 别名”的稳定映射，而别名会在同一 session 中被缓存并重复使用。

**章节来源**
- [codex-rs/core/src/environment_selection.rs:1335-1360](file://codex-rs/core/src/environment_selection.rs#L1335-L1360)

### 未选择目标时使用唯一环境作为默认目标

`TurnEnvironmentSnapshot::resolve_env(target: Option<&str>)` 的行为决定了缺省目标回退：

| 输入 | 已选环境数量 | 行为 |
|---|---|---|
| `Some(id)` | 任意 | 查找匹配执行器 ID；找不到时返回 `NotSelected(id)`。 |
| `None` | 0 | 返回 `NoSelection`。 |
| `None` | 1 | 使用该唯一环境作为默认目标。 |
| `None` | 多于 1 | 返回 `TargetRequired`。 |

这意味着：当只有一个执行器被选定，executor 工具仍可省略 `target`（例如 `environment_id`）参数，系统将唯一选定的执行器作为默认目标；但当选定了多个环境时，工具调用必须显式提供 `environment_id`，否则返回错误，提示目标为必填。

```mermaid
flowchart TD
    Resolve["resolve_env(target)"] --> HasTarget{"是否提供 target"}
    HasTarget -->|是| FindMatch{"是否在 selections 中找到 id"}
    FindMatch -->|否| NotSelected["返回 NotSelected(id)"]
    FindMatch -->|是| ReadyCheck{"环境是否已就绪"}
    ReadyCheck -->|否| Unavailable["返回 Unavailable"]
    ReadyCheck -->|是| Ok(["返回 TurnEnvironment"])
    HasTarget -->|否| Count{"selected environments 数量"}
    Count -->|0| NoSelection["返回 NoSelection"]
    Count -->|1| Only["使用该唯一环境"]
    Count -->|大于 1| TargetRequired["返回 TargetRequired"]
```

**图表来源**
- [codex-rs/core/src/environment_selection.rs:1451-1468](file://codex-rs/core/src/environment_selection.rs#L1451-L1468)

### apply_patch 等工具签名与头部中的 environment_id

在本组变更中，executor 工具在多环境场景下的 target 参数解析迁移至统一的 execution environment selection 校验逻辑。补丁工具的调用数据结构相应扩展：

- `ApplyPatchArgs` 新增 `environment_id: Option<String>` 字段，表示该补丁应用的显式目标执行器。
- 补丁头部的 `Environment ID: <id>` 行仍然保留，便于人工审阅和历史追踪。
- 补丁实际文件落盘接口 `apply_patch` 与 `apply_patch_with_options` 保持原有签名不变，由上层在解析 tool call 后决定是否需要显式 target。
- `MaybeParseApplyPatch` 及其 `verified` 版本继续在解析阶段判定是否命中 `apply_patch` 调用，并把解析出的 `ApplyPatchArgs` 传递给上层进行 target 校验。

因此，单环境场景下补丁仍能像过去一样工作；多环境场景中，上层必须通过 `environment_id` 指明目标，否则会触发 `TargetRequired` 校验错误。

**章节来源**
- [codex-rs/apply-patch/src/lib.rs:120-160](file://codex-rs/apply-patch/src/lib.rs#L120-L160)
- [codex-rs/apply-patch/src/lib.rs:317-345](file://codex-rs/apply-patch/src/lib.rs#L317-L345)
- [codex-rs/core/src/environment_selection.rs:1451-1468](file://codex-rs/core/src/environment_selection.rs#L1451-L1468)

### 对 exec 命令行与自动化流程的影响

`codex exec` 本身不直接暴露 `environment_id` 参数，但工具调用是由 exec 所驱动的 turn 生命周期触发的。新增的目标约束直接影响自动化调用的稳健性：

1. **单执行器执行器**  
   如果 turn 最终只选定了一个执行器，`apply_patch`、`exec_command` 等工具可省略 `environment_id`，系统会回退为该唯一执行器。

2. **多执行器 turn**  
   一旦选定多个执行器，工具调用必须携带显式 `environment_id`；否则解析层会返回 `TargetRequired`，使调用失败而非悄悄落到错误工作区。

3. **目标不存在**  
   如果指定了 `environment_id` 但该 ID 不在本次 turn 的 selections 中，会返回 `NotSelected(id)`。

4. **目标未就绪**  
   如果目标执行器仍在启动或初始化失败，会返回 `Unavailable(environment_id)`；权限计算仍会将未完成环境纳入评估，避免发现过程替换掉预留 ID。

对于 CI/CD 和批处理脚本，这条规则的实践意义是：**不要把“环境自动落到唯一目标”当作长期契约**。在多执行器场景下始终显式写出 `environment_id`，可以避免未来添加 remote executor、posix/windows 变体等工作区划分导致的历史兼容问题。

### 与远端模式的关系

远端 `--remote` 只是切换了连接通道：客户端把提示词通过现有服务端连接提交，服务端负责环境选择、线程创建和事件回放。因此，`TargetRequired` 与 `environment_id` 的约束在服务端 side 生效；远端 CLI 仍然不需要也不允许传入 `--cd`、`--worktree`、`--sandbox` 等本地工作区选项。远端 resume 也只支持按 UUID 精确恢复，无法依赖本地工作区历史解析多环境目标。

**章节来源**
- [codex-rs/exec/src/remote.rs:8-57](file://codex-rs/exec/src/remote.rs#L8-L57)
- [codex-rs/core/src/environment_selection.rs:1451-1468](file://codex-rs/core/src/environment_selection.rs#L1451-L1468)

## 依赖关系分析

exec 的核心依赖链如下：

```mermaid
graph LR
    CliMain["顶层 CLI 入口"] --> ExecMain["exec 主入口"]
    ExecMain --> ExecCli["exec CLI"]
    ExecCli --> SharedOptions["共享 CLI 选项"]
    ExecMain --> ExecCore["exec 执行核心"]
    ExecCore --> EventProcessor["事件处理器接口"]
    EventProcessor --> HumanOutput["人类可读处理器"]
    EventProcessor --> JsonOutput["JSONL 处理器"]
    ExecCore --> AppServerClient["应用服务器客户端"]
    AppServerClient --> RemoteClient["RemoteAppServerClient"]
    ExecCore --> Config["核心配置"]
    ExecCore --> Worktree["工作区管理器"]
    ExecCore --> Protocol["协议事件模型"]
    ExecCore --> RemoteBranch["远端执行分支"]
    ExecCore --> EnvSelection["执行环境选择"]
    EnvSelection --> EnvIdPair["环境 ID 配对类型"]
    EnvSelection --> ApplyPatch["补丁工具解析"]
```

**图表来源**
- [codex-rs/exec/src/main.rs:1-48](file://codex-rs/exec/src/main.rs#L1-L48)
- [codex-rs/exec/src/lib.rs:273-360](file://codex-rs/exec/src/lib.rs#L273-L360)
- [codex-rs/exec/src/event_processor.rs:1-47](file://codex-rs/exec/src/event_processor.rs#L1-L47)
- [codex-rs/exec/src/remote.rs:60-148](file://codex-rs/exec/src/remote.rs#L60-L148)
- [codex-rs/core/src/environment_selection.rs:1-60](file://codex-rs/core/src/environment_selection.rs#L1-L60)

**章节来源**
- [codex-rs/exec/src/main.rs:1-48](file://codex-rs/exec/src/main.rs#L1-L48)
- [codex-rs/exec/src/lib.rs:273-360](file://codex-rs/exec/src/lib.rs#L273-L360)
- [codex-rs/exec/src/event_processor.rs:1-47](file://codex-rs/exec/src/event_processor.rs#L1-L47)
- [codex-rs/exec/src/remote.rs:1-148](file://codex-rs/exec/src/remote.rs#L1-L148)

## 性能考虑

以下是基于源码行为的通用建议：

1. **避免阻塞标准输出**  
   人类可读模式下，标准输出只应包含最终消息。任何中间日志都应写入标准错误，否则会污染脚本捕获的输出。

2. **优先使用 JSONL 模式进行自动化解析**  
   JSONL 提供更稳定的结构化数据，适合 CI/CD 消费。人类可读文本更适合人工查看。

3. **减少不必要的大图片**  
   `--image` 会附加到提示词中，增大请求体。批量任务中应避免附带过大图片。

4. **谨慎使用危险模式**  
   `--dangerously-bypass-approvals-and-sandbox` 会跳过沙箱和确认，虽然可能减少审批开销，但安全风险很高。仅在外部已隔离的环境中启用。

5. **合理使用工作树**  
   `--worktree` 会创建和管理临时 Git worktree，适合隔离任务，但会带来额外初始化成本。

6. **控制日志级别**  
   exec 默认隐藏 OpenTelemetry 自诊断日志，除非通过环境变量显式启用。CI 中应避免泄漏过多诊断信息。

7. **利用结构化输出做最小化处理**  
   如果只需要最终答案，可使用 `--output-last-message` 将结果写入文件，避免解析大量中间事件。

8. **远端执行的优势与代价**  
   - 优势：跳过本地 app-server 启动、工作区和沙箱初始化成本；统一在现有服务进程中复用资源。
   - 代价：远端连接和网络往返成为额外因素；同时要求目标线程不存在活跃轮次。
   - 建议在需要共享模型、配置、工作区缓存或团队协作的执行场景中优先考虑远端模式。

[本节为通用指导，不直接分析具体代码片段]

## 故障排查指南

### 常见参数冲突

| 问题 | 原因 | 处理方式 |
|---|---|---|
| `--trust` 与 `--ignore-user-config` 冲突 | 保存信任决策需要读取项目信任状态。 | 移除其中一个选项。 |
| `--worktree` 与 `--ignore-user-config` 冲突 | worktree 需要加载用户配置。 | 移除 `--ignore-user-config`。 |
| `--worktree` 与 `--ephemeral` 冲突 | worktree 需要持久化管理。 | 移除 `--ephemeral`。 |
| `--worktree` 与 `resume` 不兼容 | 恢复会话不支持 worktree。 | 不使用 `--worktree`。 |
| `--worktree` 与 `review` 不兼容 | 审查不支持 worktree。 | 不使用 `--worktree`。 |
| `--cyber-access-program` 与 `review` 不兼容 | 审查模式不支持该实验选项。 | 移除该选项。 |
| fork 时使用 `--cyber-access-program` 但没有提示词 | fork 必须提供提示词。 | 添加位置参数提示词或 `-`。 |

**章节来源**
- [codex-rs/exec/src/lib.rs:273-360](file://codex-rs/exec/src/lib.rs#L273-L360)

### 远端模式常见问题

| 现象 | 原因 | 处理方式 |
|---|---|---|
| 使用 `--remote` 后立即报告参数非法 | 传入了模型、图片、沙箱、工作区、信任、会话生命周期等远端禁止选项。 | 删除禁止选项，改为在服务端配置代理行为。 |
| remote resume 报需要线程 UUID | 没有使用显式 UUID，或误用了 `--last`、`--all`、`--image`。 | 改为 `codex exec --remote 地址 -- exec resume 有效UUID "提示词"`。 |
| 报告目标线程已有活动轮次 | 远端线程尚未完成上一轮；非交互 exec 会等待并完成轮次后再退出。 | 先结束活跃轮次，或使用另一个空闲线程。 |
| 远端连接失败 | 端点地址无效、鉴权 token 缺失或网络不可达。 | 检查 `--remote` 地址和 `--remote-auth-token-env`。 |
| 远端执行未按预期使用某个模型或沙箱 | 这些能力应通过服务端配置，而非客户端选项。 | 修改服务端配置，不在 exec 命令行注入模型或沙箱参数。 |

**章节来源**
- [codex-rs/exec/src/remote.rs:8-57](file://codex-rs/exec/src/remote.rs#L8-L57)
- [codex-rs/exec/src/remote.rs:90-130](file://codex-rs/exec/src/remote.rs#L90-L130)

### 多环境目标约束导致的调用失败

| 现象 | 原因 | 处理方式 |
|---|---|---|
| 工具调用报告目标环境必填 | turn 选择了多个执行器，且工具未携带 `environment_id`。 | 在工具参数中显式指定 `environment_id`。 |
| 报告 unknown turn environment id | `environment_id` 不属于本次 turn 的 selections。 | 修正为实际选定的执行器 ID，不要硬编码 registry 名称。 |
| 报告选中环境不可用 | 目标环境仍在启动或启动失败。 | 检查环境准备状态；权限评估会仍将其视为 pending，但不把它当作 ready environment。 |
| 报告 no execution environment is selected | turn 完全没有选定任何执行器。 | 检查配置或模型返回的 turn environment request。 |
| 旧版 `apply_patch` 缺少 `environment_id` 后行为不符合预期 | 多环境场景下不再自动回落到首个环境。 | 补齐补丁头部的 `Environment ID: <id>` 与工具参数中的 `environment_id`。 |

**章节来源**
- [codex-rs/core/src/environment_selection.rs:1258-1266](file://codex-rs/core/src/environment_selection.rs#L1258-L1266)
- [codex-rs/core/src/environment_selection.rs:1451-1468](file://codex-rs/core/src/environment_selection.rs#L1451-L1468)
- [codex-rs/environment-id/src/lib.rs:1-37](file://codex-rs/environment-id/src/lib.rs#L1-L37)

### 输出无法被脚本正确解析

如果脚本期望只捕获最终消息，请检查：

1. 是否启用了 `--json`。
2. 是否误把标准错误当作标准输出。
3. 是否同时传入了图片和标准输入，导致上下文混合。
4. 是否使用了人类可读模式却期望纯文本结果。
5. 是否在远端模式下混入了本地工作区选项，导致执行提前失败。

**章节来源**
- [codex-rs/exec/src/lib.rs:1-100](file://codex-rs/exec/src/lib.rs#L1-L100)
- [codex-rs/exec/src/lib.rs:2468-2544](file://codex-rs/exec/src/lib.rs#L2468-L2544)
- [codex-rs/exec/src/remote.rs:8-57](file://codex-rs/exec/src/remote.rs#L8-L57)

### CI/CD 集成方案

推荐使用 JSONL 模式：

1. 使用 `codex exec --json` 启动任务。
2. 从标准输出解析 JSONL 事件。
3. 监听 `turn.completed` 表示成功，`turn.failed` 或 `error` 表示失败。
4. 如需最终答案，使用 `--output-last-message` 写入文件。
5. 通过 CI/CD 平台的任务超时控制整体执行时间。
6. 对高风险任务使用沙箱模式，不要在生产 CI 中直接使用危险模式。

远端 CI/CD 集成建议：

- 使用 `--remote` 连接到已运行的应用服务器，避免每次任务拉起完整本地进程栈。
- 通过 `--remote-auth-token-env` 注入安全的短期 token。
- 只在客户端传入提示词和必要输出选项。
- 在服务端集中管理模型、沙箱、工作区、信任策略和 MCP 能力。
- 对 JSONL 事件使用与服务端协议一致的解析器。
- 对失败情况区分本地参数错误、连接错误和远端轮次错误。

示例思路（伪代码）：

```text
执行: codex exec --json --remote $ENDPOINT --remote-auth-token-env TOKEN "$任务提示词"
解析标准输出: 读取 JSONL 行
判断: 是否出现 turn.failed 或 error
结果: 根据事件和进程退出码决定任务成功或失败
```

**章节来源**
- [codex-rs/exec/src/event_processor_with_jsonl_output.rs:1-200](file://codex-rs/exec/src/event_processor_with_jsonl_output.rs#L1-L200)
- [codex-rs/exec/src/exec_events.rs:1-200](file://codex-rs/exec/src/exec_events.rs#L1-L200)
- [codex-rs/exec/src/remote.rs:60-148](file://codex-rs/exec/src/remote.rs#L60-L148)

### 批处理脚本编写建议

- 使用位置参数传入短提示词。
- 使用 `-` 从管道或文件注入长提示词。
- 使用 `--json` 做稳定解析。
- 使用 `--output-last-message` 提取最终结果。
- 使用 `--model` 固定模型，避免 CI 中模型漂移。
- 使用 `--sandbox` 明确沙箱策略。
- 避免在自动化中使用 `--dangerously-bypass-approvals-and-sandbox`。
- 如果需要隔离工作区，使用 `--worktree`，并确保 CI 具备 Git 支持。
- 在共享执行基础设施中优先考虑 `--remote`，以减少本地启动开销并统一配置源。
- 对远端 resume 始终提供明确的 UUID，不要依赖 `--last`。
- 当 turn 可能涉及多个执行器时，始终为 `apply_patch` 等工具显式填写 `environment_id`；不要依赖“唯一环境自动成为目标”的历史便利，这并非稳定契约。

[本节为通用指导，不直接分析具体代码片段]

## 结论

`codex exec` 是一个面向自动化的非交互执行入口，重点在于：

- 清晰区分人类可读输出和结构化 JSONL 输出。
- 灵活支持位置参数、标准输入和图片等多种提示词输入方式。
- 通过共享 CLI 选项统一模型、沙箱、工作目录和工作树等行为。
- 在 CI/CD 中优先使用 JSONL 模式和结构化事件进行可靠判断。
- 谨慎使用危险模式，确保自动化环境本身具备足够的安全边界。

新增的 `--remote` 远端执行模式把 exec 的定位从“本地一次性进程 + 嵌入式服务”扩展到“轻量客户端 + 已有应用服务器”。远端模式只负责提示词、UUID resume 和输出展示；模型、沙箱、工作区、信任、配置等代理能力应部署在服务端，从而减少客户端与执行环境之间的语义分裂。

在本组变更之后，非交互执行还需要关注多环境 turn 的目标显式规则：`codex-rs/environment-id` crate 引入的 `EnvironmentIdPair` 把注册执行器 ID 与 session 内模型别名配对管理，`TurnEnvironmentSnapshot::environment_ids` 按选择顺序分配并缓存这些别名，而 `resolve_env` 在唯一选择时为默认目标回退、在多选择时返回 `TargetRequired`。相应地，`apply_patch` 等 executor 工具的 target 参数解析迁移到统一的 execution environment selection 校验，补丁头部的 `Environment ID: <id>` 行继续保留，以保证人工审阅和历史可追溯。

当前仓库源码没有暴露 `--timeout` 参数，也没有统一的 `return_code` 映射逻辑。因此，在自动化中应同时关注进程退出码、JSONL 事件和最终消息文件，并结合远端模式特有的参数校验、连接与线程状态错误，以及多环境目标约束带来的 `TargetRequired`、`NotSelected`、`Unavailable`、`NoSelection` 四类环境错误，获得最稳健的执行判断。