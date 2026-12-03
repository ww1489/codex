# MCP 服务器管理

<cite>
**本文引用的文件**   
- [MCP 子命令实现](file://codex-rs/cli/src/mcp_cmd.rs)
- [OAuth 登录流程与回调处理](file://codex-rs/cli/src/mcp_login.rs)
- [CLI MCP 文档](file://codex-rs/codex-mcp/README.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可观测性](#性能与可观测性)
8. [故障排查](#故障排查)
9. [安全与权限控制](#安全与权限控制)
10. [结论](#结论)

## 简介
本文面向 Codex 中 MCP（Model Context Protocol）服务器管理能力的技术文档，覆盖以下目标：
- 说明 `codex mcp` 子命令的用法，包括服务器注册、配置、认证和管理操作。
- 记录 MCP 协议的连接建立、消息交换和服务发现机制。
- 提供外部 MCP 服务器的集成示例和调试技巧。
- 给出安全配置和权限控制的指导，包括 OAuth、企业令牌、沙箱元数据以及工具审批策略。

当前仓库不保存独立的“MCP 协议”“全局 MCP 配置加载器”等已迁移或变更来源的实现；本页只引用经过验证的目标版本实现。其中涉及模型搜索的旧能力——包括 Search MCP 路由、`web_search_provider` 模型字段、`tools.client_search_provider` 配置提示以及 `hosted_search_policy` 特性开关——已被移除，不应出现在本页面中。

## 项目结构
Codex 对 MCP 的管理以 CLI 为中心，负责用户交互、配置编辑与 OAuth 登录；实际的 MCP 运行时、协议模式、连接聚合、RMCP 客户端等能力在其它模块中由上层服务消费。根据本次更新要求，仅保留可直接从证据文件确认的范围：

| 层级 | 代码位置 | 职责 |
|---|---|---|
| CLI 命令层 | `codex-rs/cli/src/mcp_cmd.rs` | `list`、`get`、`add`、`remove`、`login`、`logout` 子命令 |
| CLI 认证辅助层 | `codex-rs/cli/src/mcp_login.rs` | OAuth 登录模式、回调输入、scope 重试、Ctrl-C 取消 |
| 公开使用说明 | `codex-rs/codex-mcp/README.md` | 面向用户的 MCP 文档入口 |

```mermaid
graph TB
    subgraph "命令行"
        CLI["MCP 子命令<br/>list / get / add / remove / login / logout"]
        LoginFlow["OAuth 登录辅助<br/>浏览器模式 / 粘贴回调 / Scope 重试"]
    end

    subgraph "运行期被调用方"
        Config["外部配置与服务器清单"]
        Manager["MCPManager 与管理逻辑"]
        Runtime["MCP 运行时与协议能力"]
    end

    CLI --> Config
    CLI --> Manager
    LoginFlow --> CLI
    CLI --> Runtime
```

**图表来源**
- [MCP 子命令实现:1-200](file://codex-rs/cli/src/mcp_cmd.rs#L1-L200)
- [OAuth 登录流程与回调处理:1-260](file://codex-rs/cli/src/mcp_login.rs#L1-L260)
- [CLI MCP 文档:1-37](file://codex-rs/codex-mcp/README.md#L1-L37)

## 核心组件
### CLI 子命令
- `codex mcp list [--json]`  
  列出已配置的 MCP 服务器。
- `codex mcp get <name> [--json]`  
  查看单个服务器的配置详情。
- `codex mcp add <NAME> (--url URL | -- <COMMAND>...)`  
  向全局配置中添加一个 stdio 或 Streamable HTTP 服务器，支持环境变量、Bearer Token 环境变量、预注册 OAuth 客户端信息、客户端注册策略和 OAuth resource 参数。
- `codex mcp remove <name>`  
  从全局配置中删除指定的 MCP 服务器条目。
- `codex mcp login <name> [--no-browser] [--scopes SCOPE,SCOPE] [--oauth-client-registration AUTO\|CIMD\|DCR]`  
  对已配置的 Streamable HTTP 服务器执行 OAuth 登录。
- `codex mcp logout <name>`  
  删除该 MCP 服务器的 OAuth 凭据；企业 EMA 授权不在登出范围内。

### OAuth 登录辅助
- **登录模式**  
  - `Browser`：打印授权 URL 并尝试通过浏览器完成授权。  
  - `PasteCallback`：交互式或非交互式终端粘贴完整回调 URL。
- **Scope 重试**  
  若提供方拒绝发现的 scope，登录逻辑会自动再尝试一次空 scope 请求。
- **回调输入保护**  
  回调输入存在 64 KiB 上限；非交互式管道中的回调读取由分离线程处理以避免阻塞进程关闭。
- **中断支持**  
  粘贴回调模式下 Ctrl-C 可取消登录；原始终端模式也通过事件流处理取消。

**章节来源**
- [MCP 子命令实现:1-200](file://codex-rs/cli/src/mcp_cmd.rs#L1-L200)
- [MCP 子命令实现:200-641](file://codex-rs/cli/src/mcp_cmd.rs#L200-L641)
- [OAuth 登录流程与回调处理:1-260](file://codex-rs/cli/src/mcp_login.rs#L1-L260)
- [CLI MCP 文档:1-37](file://codex-rs/codex-mcp/README.md#L1-L37)

## 架构总览
MCP 管理的典型生命周期如下：
1. 用户通过 `codex mcp` 子命令添加、查询、删除服务器，或发起登录、登出。
2. `mcp_cmd.rs` 负责解析参数、校验传输类型、构造配置、加载全局 MCP 服务器清单并将新增条目写入配置。
3. `add` 在写入前探测服务器的 OAuth 支持情况，必要时立即启动浏览器登录流程。
4. 独立的 `login` 子命令从现有服务器配置中解析 URL、Header、scope、回调地址等信息，并通过 `perform_oauth_login_retry_without_scopes` 完成令牌获取。
5. 实际运行时与服务端连接、工具目录、状态发布由上层 `McpManager` 与运行时模块负责；本页面仅描述本模块参与的部分。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant MCPCmd as "MCP 子命令"
    participant Config as "全局 MCP 配置"
    participant LoginHelper as "OAuth 登录辅助"
    participant Server as "外部 MCP 服务器"

    User->>MCPCmd: "codex mcp add/login/list/get/remove/logout"
    MCPCmd->>Config: "读取 ~/.codex/config.toml"
    alt 新增服务器
        MCPCmd->>Server: "探测 OAuth 支持"
        alt 已确认支持
            MCPCmd->>LoginHelper: "启动浏览器登录"
            LoginHelper->>Server: "OAuth 授权与令牌交换"
        else 不支持或未知
            MCPCmd-->>User: "输出提示"
        end
        MCPCmd->>Config: "写入新的 MCP 服务器条目"
    else 独立登录
        MCPCmd->>LoginHelper: "按配置发起 OAuth 登录"
        LoginHelper->>Server: "授权 / 回调 / 令牌交换"
    end
```

**图表来源**
- [MCP 子命令实现:200-641](file://codex-rs/cli/src/mcp_cmd.rs#L200-L641)
- [OAuth 登录流程与回调处理:1-260](file://codex-rs/cli/src/mcp_login.rs#L1-L260)

## 详细组件分析

### 服务器注册：`add`
`codex mcp add` 支持两种互斥传输方式：

| 方式 | 关键字段 | 行为 |
|---|---|---|
| `--command ...` | `command`、`args`、`env`、`env_vars`、`cwd` | 将服务器配置为本地 stdio 模式。 |
| `--url URL` | `url`、`bearer_token_env_var`、HTTP Header 字段 | 将服务器配置为 Streamable HTTP 模式。 |
| 其他 | 必须显式选择其一 | 未选择任一传输时会报错。 |

注册过程中的关键步骤：
- 名称校验与传参校验。
- stdio 模式下提取第一个 token 作为可执行命令，后续参数作为命令参数。
- 若提供了 `--oauth-client-secret`，要求同时提供非空的 `--oauth-client-id`。
- 通过 `oauth_login_support` 探测服务端 OAuth 支持，并决定回调模式：
  - 支持的回调使用服务端返回的回调模式。
  - 不支持或未知的回调采用稳定回调 ID 防御方案。
- 如果包含 OAuth 客户端标识，生成 `callback_url` 并写入配置。
- 使用 `ConfigEditsBuilder` 替换全局 MCP 服务器清单。
- 若服务端已确认支持 OAuth，立即触发浏览器登录流程。

```mermaid
flowchart TD
    Start(["执行 codex mcp add"]) --> ParseArgs["解析 NAME 与传输参数"]
    ParseArgs --> ValidateName["校验服务器名称"]
    ValidateName --> ChooseTransport{"stdio 还是 http?"}
    ChooseTransport -->|stdio| BuildStdio["构造 McpServerTransportConfig::Stdio"]
    ChooseTransport -->|http| BuildHttp["构造 McpServerTransportConfig::StreamableHttp"]
    BuildStdio --> Probe["探测 OAuth 支持"]
    BuildHttp --> Probe
    Probe --> Save["写入 ~/_/config.toml"]
    Save --> MaybeLogin{"是否已确认支持 OAuth?"}
    MaybeLogin -->|是| Browser["浏览器登录并保存凭据"]
    MaybeLogin -->|否| Done(["结束"])
```

**图表来源**
- [MCP 子命令实现:200-641](file://codex-rs/cli/src/mcp_cmd.rs#L200-L641)

**章节来源**
- [MCP 子命令实现:120-420](file://codex-rs/cli/src/mcp_cmd.rs#L120-L420)

### 服务器查询与删除：`list`、`get`、`remove`
- `run_list` 与 `run_get` 使用 `McpManager` 加载已配置的服务器。
- `run_remove` 不会依赖完整的运行上下文：
  - 解析 CLI overrides。
  - 查找 `CODEX_HOME`。
  - 加载全局 MCP 服务器列表。
  - 从映射中移除指定名称。
  - 只有在确实存在时才写回配置。
- 成功移除后提示 removed；不存在时提示未找到。

```mermaid
flowchart TD
    RemoveStart["执行 codex mcp remove <name>"] --> LoadServers["加载全局 MCP 服务器"]
    LoadServers --> Find{"是否存在"}
    Find -->|否| NotFound["输出未找到提示"]
    Find -->|是| Delete["从映射中删除并写回配置"]
    Delete --> Removed["输出已移除提示"]
```

**图表来源**
- [MCP 子命令实现:420-520](file://codex-rs/cli/src/mcp_cmd.rs#L420-L520)

**章节来源**
- [MCP 子命令实现:420-520](file://codex-rs/cli/src/mcp_cmd.rs#L420-L520)

### 服务器登录：`login`
`codex mcp login` 的行为与 `add` 的自动登录不同：它是基于已有配置的主动认证入口。

主要流程：
1. 通过 `load_mcp_manager(config)` 构建 `McpManager`。
2. 读取所有已配置服务器。
3. 若目标是 `EmaAuth`，直接报错并引导用户使用账户登录。
4. 检查传输方式是否为 `streamable_http`。
5. 应用 `apply_http_headers_helper` 动态 Header。
6. 在未显式配置 scope 且服务器也无静态 scope 时进行 scope 发现。
7. 解析 scope、凭据名、回调 URL。
8. 调用 `perform_oauth_login_retry_without_scopes` 完成授权。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant MCPCmd as "MCP 子命令"
    participant Manager as "McpManager"
    participant Login as "perform_oauth_login_retry_without_scopes"
    participant Provider as "OAuth 提供方"

    User->>MCPCmd: "codex mcp login <name>"
    MCPCmd->>Manager: "loaded configured servers"
    MCPCmd->>Manager: "构造 Http Client"
    alt EMA 授权
        MCPCmd-->>User: "提示使用账户登录"
    else Streamable HTTP
        MCPCmd->>Login: "按 url/header/scopes/callback 登录"
        Login->>Provider: "授权 URL 或回调"
        Provider-->>Login: "访问令牌或错误"
        Login-->>MCPCmd: "成功或失败"
    end
```

**图表来源**
- [MCP 子命令实现:520-641](file://codex-rs/cli/src/mcp_cmd.rs#L520-L641)

**章节来源**
- [MCP 子命令实现:520-641](file://codex-rs/cli/src/mcp_cmd.rs#L520-L641)

### 服务器登出：`logout`
- 首先加载已配置服务器。
- 若目标是 `EmaAuth`，行为与登录一致：企业 EMA 授权不由普通 OAuth 登出管理。
- 否则针对普通 MCP OAuth 凭据删除。

注意：当前实现的删除目标取决于服务器类型与企业账号系统；具体凭据后端属于下游实现细节，不应在本页面泛化其行为边界。

**章节来源**
- [MCP 子命令实现:641-700](file://codex-rs/cli/src/mcp_cmd.rs#L641-L700)

### OAuth 登录内部逻辑
`perform_oauth_login_retry_without_scopes` 是 CLI 侧的登录核心辅助函数，负责：
- 保持浏览粘贴回调与浏览器模式。
- 先使用初始 scope 集登录；若提供方明确拒绝 discover 的 scope，再重试空 scope。
- 在粘贴回调模式中监听 Ctrl-C。
- 将回调输入限制为 64 KiB。
- 区分交互式终端与非交互式标准输入。
- 为非交互式管道使用分离线程读取，避免阻塞主流程关闭。

```mermaid
flowchart TD
    Init(["进入 perform_oauth_login_retry_without_scopes"]) --> FirstAttempt["使用首次 scope 集登录"]
    FirstAttempt --> Decide{"是否需要无 scope 重试?"}
    Decide -->|是| SecondAttempt["空 scope 再次登录"]
    Decide -->|否| Return["返回结果"]
    SecondAttempt --> Return
```

**图表来源**
- [OAuth 登录流程与回调处理:20-140](file://codex-rs/cli/src/mcp_login.rs#L20-L140)

**章节来源**
- [OAuth 登录流程与回调处理:1-260](file://codex-rs/cli/src/mcp_login.rs#L1-L260)

### 关于模型搜索相关旧能力的说明
本次更新从 MCP 服务器管理文档中删除以下内容，因为它们不再由 MCP 管理路径驱动：
- 模型选择的 Search MCP 路由
- `web_search_provider` 模型元数据
- `tools.client_search_provider` 配置提示
- `hosted_search_policy` 特性开关

这些旧能力不再构成 MCP 配置、CLI 命令或 `codex-mcp/README.md` 中的公开行为；当前 Web Search 的选择逻辑也不应由 MCP 页面描述。

**章节来源**
- [MCP 子命令实现:1-700](file://codex-rs/cli/src/mcp_cmd.rs#L1-L700)
- [CLI MCP 文档:1-37](file://codex-rs/codex-mcp/README.md#L1-L37)

## 依赖关系分析
- `mcp_cmd.rs` 直接依赖：
  - `codex_config`：加载配置、MCP 类型、全局 MCP 服务器加载与编辑。
  - `codex_core`：`McpManager` 与配置文件构建。
  - `codex_exec_server`：`RouteAwareHttpClient`、`HttpClient`。
  - `codex_login`：账户相关的 `AuthManager`。
  - `codex_mcp`：OAuth 能力、头处理、scope 解析、EMA 帮助函数等。
  - `codex_rmcp_client`：OAuth 登录、回调模式、client registration、enterprise token 删除等底层动作。
- `mcp_login.rs` 依赖：
  - `codex_config`：OAuth 配置与 keyring 后端类型。
  - `codex_exec_server`：HTTP 客户端抽象。
  - `codex_mcp`：scope 解析与重试判断。
  - `codex_rmcp_client`：实际 OAuth 登录实现。
  - `crossterm`、`tokio`、`futures`：交互式终端、信号与异步协程。

```mermaid
graph LR
    MCmd["mcp_cmd.rs"] --> Config["codex_config"]
    MCmd --> Core["codex_core"]
    MCmd --> ExecClient["codex_exec_server"]
    MCmd --> MCP["codex_mcp"]
    MCmd --> RMCP["codex_rmcp_client"]
    Login["mcp_login.rs"] --> Config
    Login --> MCP
    Login --> RMCP
```

**图表来源**
- [MCP 子命令实现:1-120](file://codex-rs/cli/src/mcp_cmd.rs#L1-L120)
- [OAuth 登录流程与回调处理:1-60](file://codex-rs/cli/src/mcp_login.rs#L1-L60)

**章节来源**
- [MCP 子命令实现:1-120](file://codex-rs/cli/src/mcp_cmd.rs#L1-L120)
- [OAuth 登录流程与回调处理:1-60](file://codex-rs/cli/src/mcp_login.rs#L1-L60)

## 性能与可观测性
本节不引入未经本次证据文件证实的内部指标；仅总结 CLI 层的可观测点：
- 控制台输出：
  - 新增服务器成功提示。
  - 自动生成并输出 OAuth 回调 URL。
  - OAuth 登录成功或失败提示。
  - “Enterprise MCP authorization is managed by Codex account sign-in.” 的企业账号引导错误。
- 排障建议：
  - 使用 `--json` 查看配置输出，避免手工解析 TOML。
  - 比较 `add` 输出的 callback URL 与 OAuth 提供方注册的回调 URL。
  - 对于本地 stdio 服务器，先验证命令是否在 PATH 中并可单独执行。
  - 使用 `remove` 清理错误的旧条目后再重新 `add`。

[本节仅整理 CLI 可见输出与通用实践]

## 故障排查
### 常见问题

| 现象 | 可能原因 | 处理方式 |
|---|---|---|
| “No MCP server named X found.” | 名称错误或尚未 `add` | 运行 `codex mcp list` 确认名称；使用 `codex mcp get X` 查看详情。 |
| “OAuth login is only supported for streamable HTTP servers.” | 使用了 `--command` | 改用 `--url` 配置远程 MCP 服务器。 |
| “Enterprise MCP authorization is managed by Codex account sign-in.” | 目标服务器类型为 EMA 授权 | 打开 Codex 进行账户登录；不要使用 `mcp login`。 |
| `--oauth-client-secret` 报错 | 未提供 `--oauth-client-id` 或 secret 为空 | 同时传入非空 client_id 与 client_secret。 |
| 回调 URL 无法解析或提供方返回回调不匹配 | 回调模式与提供方期望不一致 | 确认 `add` 阶段输出的 callback URL；检查全局回调地址与提供商注册值。 |
| 粘贴回调无响应或进程卡住 | 标准输入仍被上游进程占用 | 在非终端环境中检查管道行为；避免让其它程序继续读取同一 stdin。 |

### 调试建议
1. 先用 `codex mcp list --json` 确认配置结构。
2. 使用 `codex mcp get <name>` 查看完整服务器条目。
3. 对 HTTP 服务器优先使用 `--bearer-token-env-var`，避免明文 Bearer Token。
4. 对新注册服务器，观察 `add` 是否立即启动浏览器登录流程。
5. 手动登录时使用 `--no-browser` 并在终端粘贴完整回调 URL。
6. 遇到问题时先 `remove`，再重新 `add`，确保配置完全重建。

**章节来源**
- [MCP 子命令实现:200-641](file://codex-rs/cli/src/mcp_cmd.rs#L200-L641)
- [OAuth 登录流程与回调处理:1-260](file://codex-rs/cli/src/mcp_login.rs#L1-L260)

## 安全与权限控制
### 认证策略
- **OAuth**  
  由 MCP 服务器管理路径处理；支持预注册客户端、客户端注册策略、resource 参数和回调地址。
- **ChatGPT 会话与企业 EMA**  
  `login` 会拒绝 `EmaAuth` 类型的 MCP 服务器，强制使用 Codex 账户登录管理企业授权。
- **凭据存储**  
  OAuth 凭据由运行时提供的凭据存储后端管理；CLI 仅传递密钥环后端类型与存储模式。

### 配置与安全头
- 推荐使用 `--bearer-token-env-var` 替代明文 Token。
- HTTP 服务器支持静态 Header 和动态 Header 注入；敏感值应放在受保护的命名空间中，避免日志或配置快照泄漏。
- Callback URL 在 `add` 阶段可能输出到标准输出，部署脚本应避免直接收集全部 CLI 输出。

### 工具审批与权限边界
- MCP 工具与资源的管理逻辑由 `McpManager` 与运行时承担，不在本文件范围内。
- 本页面强调：CLI 只负责任务编排、配置编辑与认证入口，不替代运行时权限检查。

**章节来源**
- [MCP 子命令实现:120-700](file://codex-rs/cli/src/mcp_cmd.rs#L120-L700)
- [OAuth 登录流程与回调处理:1-260](file://codex-rs/cli/src/mcp_login.rs#L1-L260)
- [CLI MCP 文档:1-37](file://codex-rs/codex-mcp/README.md#L1-L37)

## 结论
Codex 的 MCP 服务器管理由 CLI 子命令提供统一入口：  
- `add` 负责将 stdio 或 Streamable HTTP 服务器声明到全局配置，并在检测到 OAuth 支持时引导登录。  
- `list`、`get`、`remove` 维护服务器清单。  
- `login`、`logout` 管理 OAuth 凭证和企业账号授权边界。  

实际连接、协议协商、工具目录、资源与权限由 `McpManager` 及 MCP 运行时实现，不在本模块源码范围。对于不再存在的旧搜索相关能力，应从 MCP 服务器管理文档中剔除，避免把已被移除的路由、模型字段和配置提示当作现行行为。部署时请优先使用环境变量承载凭据、明确回调地址、区分企业账户登录与普通 OAuth，并通过 CLI 输出诊断问题。