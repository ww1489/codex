# Unix Domain Socket 通信

<cite>
**本文引用的文件**   
- [uds/lib.rs](file://codex-rs/uds/src/lib.rs)
- [stdio-to-uds/lib.rs](file://codex-rs/stdio-to-uds/src/lib.rs)
- [tcp-tunnel/lib.rs](file://codex-rs/tcp-tunnel/src/lib.rs)
- [mcp.rs](file://codex-rs/app-server-protocol/src/protocol/v2/mcp.rs)
- [ListMcpServerStatusResponse.json](file://codex-rs/app-server-protocol/schema/json/v2/ListMcpServerStatusResponse.json)
- [McpServerStatus.ts](file://codex-rs/app-server-protocol/schema/typescript/v2/McpServerStatus.ts)
- [mcp_server_status.rs](file://codex-rs/app-server/tests/suite/v2/mcp_server_status.rs)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [MCP 服务器状态接口与端点暴露](#mcp-服务器状态接口与端点暴露)
7. [依赖关系分析](#依赖关系分析)
8. [性能与可靠性](#性能与可靠性)
9. [安全与权限控制](#安全与权限控制)
10. [操作系统兼容性](#操作系统兼容性)
11. [连接配置、超时与错误处理](#连接配置超时与错误处理)
12. [使用示例与调试方法](#使用示例与调试方法)
13. [与其他通信方式对比](#与其他通信方式对比)
14. [故障排查指南](#故障排查指南)
15. [结论](#结论)

## 引言
本文面向 Codex CLI 的本地进程间通信机制，重点说明以下能力：
- Unix Domain Socket（UDS）连接的建立、监听、接受、连接和关闭。
- stdio 到 UDS 的双向转发实现。
- TCP 隧道的工作原理：通过 HTTP/3 CONNECT 在回环 TCP 上暴露受控端口，并复用 MASQUE 代理连接。
- `ListMcpServerStatusResponse`（v2 协议）对 HTTP 与插件 MCP 服务器的完整配置端点（含 path 与 query）的新增暴露，以及旧服务端向后兼容行为。
- Windows 与 Unix 平台上的安全模型差异，包括所有者目录、DACL、提权检查和重解析点防护。
- 连接配置选项、超时策略、诊断输出以及常见错误的定位方法。
- 与管道、TCP、HTTP/WebSocket 等其他方式的取舍原则。

该文档既适合初次接触 Codex 内部 IPC 的开发人员，也适合作为运维排障参考。

## 项目结构
Codex 中与 UDS 和 TCP 隧道相关的代码主要分布在三个 Rust crate 中：
- `codex-rs/uds`：跨平台 UDS 抽象层，提供 `UnixListener`、`UnixStream`、私有目录准备、Windows 对端提权检查等能力。
- `codex-rs/stdio-to-uds`：将标准输入输出与 UDS 流双向桥接的轻量工具。
- `codex-rs/tcp-tunnel`：在本地回环 TCP 上监听，并通过 HTTP/3 CONNECT 把流量转发给 MASQUE 代理。
- `codex-rs/app-server-protocol`：定义 v2 MCP 状态响应中的端点字段，用于向上层客户端揭示当前 MCP 服务器的可访问 URL。

```mermaid
graph TB
    subgraph "CLI"
        cli_main["cli/main.rs<br/>参数解析、子命令路由"]
    end

    subgraph "本地 IPC"
        uds_lib["uds/lib.rs<br/>UnixListener / UnixStream<br/>prepare_private_socket_directory"]
        stdio_bridge["stdio-to-uds/*<br/>stdin/stdout ↔ UDS"]
    end

    subgraph "网络隧道"
        tcp_tunnel["tcp-tunnel/*<br/>回环 TCP → HTTP/3 CONNECT"]
    end

    subgraph "协议状态"
        mcp_proto["app-server-protocol/v2/mcp.rs<br/>httpOrigin / httpUrl"]
    end

    cli_main --> stdio_bridge
    stdio_bridge --> uds_lib
    cli_main --> tcp_tunnel
    tcp_tunnel --> mcp_proto
```

图表来源
- [uds/lib.rs:1-120](file://codex-rs/uds/src/lib.rs#L1-L120)
- [stdio-to-uds/lib.rs:1-46](file://codex-rs/stdio-to-uds/src/lib.rs#L1-L46)
- [tcp-tunnel/lib.rs:1-120](file://codex-rs/tcp-tunnel/src/lib.rs#L1-L120)
- [mcp.rs:88-121](file://codex-rs/app-server-protocol/src/protocol/v2/mcp.rs#L88-L121)

章节来源
- [uds/lib.rs:1-120](file://codex-rs/uds/src/lib.rs#L1-L120)
- [stdio-to-uds/lib.rs:1-46](file://codex-rs/stdio-to-uds/src/lib.rs#L1-L46)
- [tcp-tunnel/lib.rs:1-120](file://codex-rs/tcp-tunnel/src/lib.rs#L1-L120)
- [mcp.rs:88-121](file://codex-rs/app-server-protocol/src/protocol/v2/mcp.rs#L88-L121)

## 核心组件
- UDS 抽象层：统一 Unix 与 Windows 的行为，暴露 `bind`、`accept`、`connect`、`is_stale_socket_path`、`prepare_private_socket_directory` 等方法；在 Windows 上还提供非提权对端校验。
- stdio 到 UDS 转换器：接收一个 socket 路径，将 stdin 写入 UDS，并把 UDS 数据复制到 stdout，同时负责半关闭和错误包装。
- TCP 隧道：绑定回环地址，读取来自 stdin 的凭据和控制头，通过 HTTP/3 CONNECT 将本地 TCP 请求转发到远程 MASQUE 代理，并在代理断开时自动重连。
- v2 MCP 状态接口：`McpServerStatus` 暴露 `http_origin`（不含 path/query）和 `http_url`（含完整 path 与 query），stdtio 模式下返回 null，并对 Rust 调试输出进行脱敏。

章节来源
- [uds/lib.rs:1-120](file://codex-rs/uds/src/lib.rs#L1-L120)
- [stdio-to-uds/lib.rs:1-46](file://codex-rs/stdio-to-uds/src/lib.rs#L1-L46)
- [tcp-tunnel/lib.rs:1-120](file://codex-rs/tcp-tunnel/src/lib.rs#L1-L120)
- [mcp.rs:88-121](file://codex-rs/app-server-protocol/src/protocol/v2/mcp.rs#L88-L121)

## 架构总览
Codex 的本地通信链路可以理解为三层：
1. 应用层：CLI 或外部调用方发起请求。
2. 传输适配层：根据场景选择 stdio 到 UDS 或直接使用 UDS，或通过 TCP 隧道访问远程代理。
3. 后端服务：例如 app-server、exec-server、MCP 或其他支持 UDS/TCP 的后端。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Cli as "CLI"
    participant Bridge as "stdio-to-uds"
    participant Uds as "uds/lib.rs"
    participant Backend as "后端服务"

    Caller->>Cli: 启动子命令或传入 socket 路径
    Cli->>Bridge: 运行 stdio 到 UDS 转换
    Bridge->>Uds: connect(socket_path)
    Uds-->>Bridge: UnixStream
    Bridge->>Backend: 双向复制 stdin/stdout
    Backend-->>Caller: 响应数据经 stdout 返回
```

图表来源
- [stdio-to-uds/lib.rs:1-46](file://codex-rs/stdio-to-uds/src/lib.rs#L1-L46)
- [uds/lib.rs:1-120](file://codex-rs/uds/src/lib.rs#L1-L120)

## 详细组件分析

### UDS 抽象层
UDS 抽象层提供跨平台接口，屏蔽 Unix 原生 socket 与 Windows `uds_windows` 实现的差异。关键职责包括：
- 创建私有 socket 目录：Unix 上使用 `0o700`，Windows 上构造仅当前用户可继承的 DACL。
- 监听与连接：封装 `UnixListener`、`UnixStream`，并提供异步读写语义。
- 陈旧路径检测：Unix 上检查是否为 socket 文件类型，Windows 上检查路径存在性。
- Windows 对端安全检查：要求对端属于当前用户且未提权。

```mermaid
classDiagram
    class UnixListener {
        +bind(socket_path)
        +accept()
    }
    class UnixStream {
        +connect(socket_path)
        +ensure_non_elevated_peer()
        +poll_read()
        +poll_write()
        +poll_flush()
        +poll_shutdown()
    }
    class Platform {
        <<trait or module>>
        +prepare_private_socket_directory()
        +bind_listener()
        +connect_stream()
        +is_stale_socket_path()
    }
    UnixListener --> Platform : "委托"
    UnixStream --> Platform : "委托"
```

图表来源
- [uds/lib.rs:1-120](file://codex-rs/uds/src/lib.rs#L1-L120)
- [uds/lib.rs:201-375](file://codex-rs/uds/src/lib.rs#L201-L375)

#### Unix 行为
- 私有目录模式固定为 `0o700`，确保只有所有者可遍历和创建 socket。
- 如果目录已存在但权限不是期望值，会尝试修复为 `0o700`。
- 连接失败时，若检测到无效输入路径，会先 canonicalize 再重试，以应对符号链接目标过长的问题。
- 陈旧 socket 判断基于文件类型是否为 socket。

#### Windows 行为
- 私有目录创建使用 SDDL 生成仅当前用户可写的 DACL，拒绝不安全已有目录。
- 连接前不自动修复 ACL，而是通过只读验证防止替换攻击。
- 连接时使用阻塞 IO 任务包装，避免 Windows socket API 阻塞 Tokio 运行时。
- 对端校验使用内核 PID 查询、令牌比较和提权标志检查，拒绝提权进程之间的隐式复用。

章节来源
- [uds/lib.rs:1-120](file://codex-rs/uds/src/lib.rs#L1-L120)
- [uds/lib.rs:201-375](file://codex-rs/uds/src/lib.rs#L201-L375)

### stdio 到 UDS 转换器
该组件是一个最小化桥梁：
- 接受一个 socket 路径作为唯一参数。
- 连接到 UDS。
- 将 stdin 复制到 socket writer。
- 将 socket reader 复制到 stdout。
- 在复制完成后尝试 shutdown 写端，忽略某些平台上报的 `NotConnected`。
- 使用 `try_join!` 并行执行两个方向的数据流，任一方向失败都会整体失败。

```mermaid
flowchart TD
    Start(["进入 run"]) --> Connect["连接 UDS"]
    Connect --> Split["拆分读写端"]
    Split --> CopyStdin["stdin → socket"]
    Split --> CopySocket["socket → stdout"]
    CopyStdin --> Shutdown["shutdown 写端"]
    CopySocket --> Join["等待两端完成"]
    Shutdown --> Join
    Join --> Exit(["退出"])
```

图表来源
- [stdio-to-uds/lib.rs:1-46](file://codex-rs/stdio-to-uds/src/lib.rs#L1-L46)

章节来源
- [stdio-to-uds/lib.rs:1-46](file://codex-rs/stdio-to-uds/src/lib.rs#L1-L46)

### TCP 隧道
TCP 隧道的目标是让本地程序通过回环 TCP 访问远端 MASQUE 代理。其核心流程如下：
1. 解析并校验命令行参数，包括代理 URL、可信代理来源列表、目标 authority、监听地址、认证 token 和控制头开关。
2. 从 stdin 读取可选的 CONNECT 扩展头和初始 Bearer token，并可持续更新 token。
3. 绑定回环 TCP 监听器，并发出就绪信号。
4. 通过 QUIC 和 HTTP/3 CONNECT 建立与代理的连接。
5. 将本地 TCP 请求桥接到 HTTP/3 流，并在代理断开时指数退避重连。

```mermaid
sequenceDiagram
    participant Local as "本地进程"
    participant Tunnel as "tcp-tunnel"
    participant H3 as "HTTP/3 CONNECT"
    participant Proxy as "MASQUE 代理"

    Local->>Tunnel: 启动并传入参数
    Tunnel->>Tunnel: 校验 proxy_url、target、listen_addr
    Tunnel->>Local: 从 stdin 读取控制头与 bearer
    Tunnel->>H3: 建立 QUIC + HTTP/3
    H3-->>Tunnel: 连接成功
    Tunnel->>Local: 输出 LISTENING 地址
    Local->>Tunnel: 发送 CONNECT 请求
    Tunnel->>Proxy: 转发 CONNECT
    Proxy-->>Tunnel: 200 OK
    Tunnel->>Local: 建立双向数据桥
```

图表来源
- [tcp-tunnel/lib.rs:1-200](file://codex-rs/tcp-tunnel/src/lib.rs#L1-L200)
- [tcp-tunnel/lib.rs:201-533](file://codex-rs/tcp-tunnel/src/lib.rs#L201-L533)

#### 关键实现要点
- 代理 URL 必须是 HTTPS origin，不能包含用户名、密码、查询参数、片段和非空路径。
- 目标 authority 必须包含非零端口，且不包含凭名字符。
- 控制头必须使用 `x-` 前缀，禁止 `x-forwarded-*` 和 `x-real-ip`。
- Bearer token 和扩展头长度有限制，敏感 header 被标记为 sensitive。
- 连接阶段有 QUIC handshake 超时、CONNECT 超时、HTTP/3 构建超时。
- 隧道生命周期内，单个 TCP 流不会回放；共享连接丢失后才会触发重连。

章节来源
- [tcp-tunnel/lib.rs:1-200](file://codex-rs/tcp-tunnel/src/lib.rs#L1-L200)
- [tcp-tunnel/lib.rs:201-533](file://codex-rs/tcp-tunnel/src/lib.rs#L201-L533)

## MCP 服务器状态接口与端点暴露

### 变更概览
`ListMcpServerStatusResponse` 的 v2 数据项 `McpServerStatus` 新增/扩展了两个字段，用于向上层客户端描述当前 MCP 服务器的实际可访问端点：
- `httpOrigin`：有效配置端点的 HTTP origin，包含插件服务器；不含凭据、path、query 与 fragment；非 HTTP 传输时为 null。
- `httpUrl`：完整的配置 HTTP 端点 URL，包含 path 与 query；stdio 模式下为 null。该字段对旧服务端保持向后兼容（optional），旧服务可能省略它。

这一变更意味着：
- HTTP 与插件 MCP 服务器会在响应中返回可用于调用的完整 URL。
- stdio 模式下的 MCP 服务器继续返回 null。
- TypeScript 侧字段类型为 `Option<Option<String>>`，即 `string | null | undefined`，由 JSON schema 与 ts-rs 生成的声明共同约束。
- JSON schema 中对 `httpUrl` 的描述明确指出“包含任何 path 和 query”“stdio 为 null”“旧服务器省略此字段”。
- Rust 调试输出会对该字段进行脱敏，防止终端日志泄露凭据、path 或 query 信息。

```mermaid
classDiagram
    class McpServerStatus {
        +name : string
        +environmentId : string | null
        +runtimeStatus : McpServerConnectionStatus | null
        +pluginId : string | null
        +httpOrigin : string | null
        +httpUrl : string | null
        +serverInfo : McpServerInfo | null
        +serverCapabilities : JsonValue | null
        +toolListMeta : JsonValue | null
        +tools : map<string, Tool>
        +toolsError : string | null
        +resources : Resource[]
        +resourceTemplates : ResourceTemplate[]
        +authStatus : McpAuthStatus
    }
    class ListMcpServerStatusResponse {
        +data : McpServerStatus[]
        +nextCursor : string | null
    }
    McpServerStatus --> McpServerStatus : "属于 ListMcpServerStatusResponse.data[]"
```

图表来源
- [mcp.rs:88-121](file://codex-rs/app-server-protocol/src/protocol/v2/mcp.rs#L88-L121)
- [ListMcpServerStatusResponse.json](file://codex-rs/app-server-protocol/schema/json/v2/ListMcpServerStatusResponse.json)
- [McpServerStatus.ts](file://codex-rs/app-server-protocol/schema/typescript/v2/McpServerStatus.ts)

### 字段语义与取值规则
| 字段 | 类型 | 含义 | stdio 模式 | 非 HTTP 传输 | 向后兼容说明 |
|---|---|---|---|---|---|
| `httpOrigin` | `string \| null` | 有效配置端点的 HTTP origin | null | null | 已在现有协议中存在 |
| `httpUrl` | `string \| null \| undefined` | 完整配置 HTTP 端点 URL，含 path 与 query | null | null | optional，旧服务端可能省略 |
| `name` | `string` | MCP 服务器名称 | 适用 | 适用 | 不变 |
| `runtimeStatus` | `McpServerConnectionStatus \| null` | 当前线程运行时连接状态 | 适用 | 适用 | 不变 |
| `pluginId` | `string \| null` | 插件标识 | 适用 | 适用 | 不变 |
| `toolsError` | `string \| null` | 工具发现失败的错误消息 | 适用 | 适用 | 不变 |

测试覆盖表明：
- 当 MCP 启动失败时，`httpOrigin` 与 `httpUrl` 都为 null。
- 当 MCP 正常注册时，`httpOrigin` 等于 MCP server URL，`httpUrl` 等于包含 path 与 query 的完整 endpoint。
- 序列化后的调试文本不包含原始 `httpUrl`，以防止凭据泄露。

章节来源
- [mcp.rs:88-121](file://codex-rs/app-server-protocol/src/protocol/v2/mcp.rs#L88-L121)
- [ListMcpServerStatusResponse.json](file://codex-rs/app-server-protocol/schema/json/v2/ListMcpServerStatusResponse.json)
- [McpServerStatus.ts](file://codex-rs/app-server-protocol/schema/typescript/v2/McpServerStatus.ts)
- [mcp_server_status.rs:1136-1190](file://codex-rs/app-server/tests/suite/v2/mcp_server_status.rs#L1136-L1190)

## 依赖关系分析
CLI 是入口，它会根据子命令决定直接调用 UDS 相关逻辑，还是启动 stdio 到 UDS 转换器，或是启动 TCP 隧道。v2 MCP 状态协议则在上层 app-server 中作为响应 Schema 对外暴露。

```mermaid
graph LR
    main_rs["cli/main.rs"] --> stdio_to_uds["stdio-to-uds/lib.rs"]
    main_rs --> tcp_tunnel_lib["tcp-tunnel/lib.rs"]
    stdio_to_uds --> uds_lib["uds/lib.rs"]
    tcp_tunnel_lib --> control_mod["tcp-tunnel/control.rs"]
    tcp_tunnel_lib --> diagnostics_mod["tcp-tunnel/diagnostics.rs"]
    app_server_protocol["app-server-protocol/v2/mcp.rs"] --> mcp_schema_json["ListMcpServerStatusResponse.json"]
    app_server_protocol --> mcp_ts["McpServerStatus.ts"]
```

图表来源
- [uds/lib.rs:1-120](file://codex-rs/uds/src/lib.rs#L1-L120)
- [stdio-to-uds/lib.rs:1-46](file://codex-rs/stdio-to-uds/src/lib.rs#L1-L46)
- [tcp-tunnel/lib.rs:1-120](file://codex-rs/tcp-tunnel/src/lib.rs#L1-L120)
- [mcp.rs:88-121](file://codex-rs/app-server-protocol/src/protocol/v2/mcp.rs#L88-L121)
- [ListMcpServerStatusResponse.json](file://codex-rs/app-server-protocol/schema/json/v2/ListMcpServerStatusResponse.json)
- [McpServerStatus.ts](file://codex-rs/app-server-protocol/schema/typescript/v2/McpServerStatus.ts)

## 性能与可靠性
- UDS 路径开销低，适合同一主机上的进程间通信，尤其是 CLI 与后台服务之间。
- stdio 到 UDS 转换器使用 tokio 的 `copy` 和 `try_join!`，具备简单高效的流式转发能力。
- TCP 隧道复用 HTTP/3 连接，减少握手成本；当代理连接关闭时，会进行指数退避重连，但不会回放单个 TCP 流。
- QUIC 层设置 keep-alive 和 idle timeout，有助于维持长连接并检测死连接。
- 重连策略采用随机退避区间，避免同步风暴。
- MCP 状态响应只暴露脱敏后的调试输出；`httpOrigin` 与 `httpUrl` 的存在性由协议层保证，前端无需为缺少字段做额外容错推断。

[本节为通用性能讨论，不直接分析具体代码行]

## 安全与权限控制
UDS 的安全模型与操作系统密切相关：

| 平台 | 目录保护 | 连接校验 | 风险缓解 |
|---|---|---|---|
| Unix | 目录权限设为 `0o700`，所有者可遍历但组和其他不可访问 | 无额外进程身份校验 | 防止其他用户发现或写入 socket 目录 |
| Windows | 使用 SDDL 创建仅当前用户可继承的 DACL | 对端 PID、SID、提权状态校验 | 阻止提权进程和不同用户进程隐式复用 |
| Windows 客户端 | 对已有目录进行只读验证，保留句柄防止替换 | 检查 owner、DACL、ACE 数量和继承标志 | 防御重解析点和目录替换攻击 |

此外：
- CLI 沙箱允许显式放行特定 UDS 路径，而不是开放所有 socket。
- TCP 隧道限制监听地址为回环，并要求代理 URL 为可信 HTTPS origin。
- 控制输入中的敏感信息被标记为 sensitive，诊断输出不包含原始错误链和密钥。
- MCP 状态响应的 `httpUrl` 使用 `RedactedString` 承载，Rust `Debug` 输出中不包含完整 URL，避免终端日志泄露凭据、path 或 query 信息。
- `httpOrigin` 刻意剥离凭据、path、query 与 fragment，降低误曝风险。

章节来源
- [uds/lib.rs:1-120](file://codex-rs/uds/src/lib.rs#L1-L120)
- [mcp.rs:88-121](file://codex-rs/app-server-protocol/src/protocol/v2/mcp.rs#L88-L121)
- [mcp_server_status.rs:1189-1190](file://codex-rs/app-server/tests/suite/v2/mcp_server_status.rs#L1189-L1190)

## 操作系统兼容性
- Unix：
  - 使用原生 `tokio::net::UnixListener` 和 `UnixStream`。
  - socket 目录通过文件系统权限隔离。
  - 连接失败时尝试 canonicalize 路径，解决符号链接导致的超长路径问题。
- Windows：
  - 使用 `uds_windows` 提供的 UDS 实现，并通过 `async_io` 适配 Tokio。
  - 目录创建和验证使用 Win32 安全描述符和 ACE。
  - 对端身份校验依赖内核 PID 和 Windows 令牌。
  - 部分 socket 操作需要放入 blocking task，避免阻塞异步运行时。
- 跨平台抽象层对外暴露一致的 `bind`、`accept`、`connect`、`is_stale_socket_path`、`prepare_private_socket_directory` 接口。
- v2 MCP 状态字段在 Unix 与 Windows 表现一致：HTTP 传输返回 `httpOrigin` 与 `httpUrl`，stdio 与无法确定端点时返回 null；旧客户端仍可正常解析缺失字段。

章节来源
- [uds/lib.rs:1-120](file://codex-rs/uds/src/lib.rs#L1-L120)
- [uds/lib.rs:201-375](file://codex-rs/uds/src/lib.rs#L201-L375)
- [mcp.rs:88-121](file://codex-rs/app-server-protocol/src/protocol/v2/mcp.rs#L88-L121)

## 连接配置、超时与错误处理

### UDS 连接
- 目录准备：
  - Unix：创建 `0o700` 目录，若已存在则修复权限。
  - Windows：创建仅当前用户的 DACL 目录，拒绝不安全已有目录。
- 连接：
  - Unix：失败时 canonicalize 并重试。
  - Windows：通过 blocking task 调用底层 socket API。
- 陈旧路径：
  - Unix：检查文件类型。
  - Windows：检查路径是否存在。

章节来源
- [uds/lib.rs:1-120](file://codex-rs/uds/src/lib.rs#L1-L120)
- [uds/lib.rs:201-375](file://codex-rs/uds/src/lib.rs#L201-L375)

### stdio 到 UDS
- 参数：
  - 仅接受一个 socket 路径。
- 错误：
  - 连接失败会带上 socket 路径上下文。
  - stdin 到 socket 复制失败会报告具体错误。
  - 写端 shutdown 的非连接错误会被捕获。
  - 两端任一路径失败都会导致整体失败。

章节来源
- [stdio-to-uds/lib.rs:1-46](file://codex-rs/stdio-to-uds/src/lib.rs#L1-L46)

### TCP 隧道
- 必需参数：
  - `--proxy-url`：HTTPS origin。
  - `--proxy-origins-file`：可信代理来源列表。
  - `--target`：目标 authority，必须包含非零端口。
  - `--auth-token-stdin`：从 stdin 读取 bearer。
- 可选参数：
  - `--listen-address`：默认回环地址加随机端口。
  - `--auth-token-updates-stdin`：持续更新 bearer。
  - `--connect-headers-stdin`：读取 CONNECT 扩展头。
  - `--diagnostics-json`：输出结构化诊断。
- 超时：
  - QUIC handshake 超时约 5 秒。
  - 整体代理连接超时约 10 秒。
  - HTTP/3 transport idle timeout 30 秒。
  - keep-alive 间隔 10 秒。
- 错误分类：
  - 启动阶段、连接阶段、传输阶段、控制阶段。
  - 结构化错误包含 phase、code、http_status、terminal 字段。
  - 人类可读模式下打印可读消息；JSON 模式下输出受限 JSON。

章节来源
- [tcp-tunnel/lib.rs:1-200](file://codex-rs/tcp-tunnel/src/lib.rs#L1-L200)
- [tcp-tunnel/lib.rs:201-533](file://codex-rs/tcp-tunnel/src/lib.rs#L201-L533)

### MCP 状态端点字段错误与兼容性
- 当 MCP 初始化失败或服务端不可达时，`httpOrigin` 与 `httpUrl` 均为 null。
- 当 MCP 注册成功时，`httpOrigin` 填写 HTTP origin，`httpUrl` 填写完整 endpoint。
- 对于 stdio 传输，`httpUrl` 始终为 null。
- 对旧服务端而言，`httpUrl` 是可选字段；客户端不应将其当作必填。
- 客户端在拼接调用 URL 时应优先使用 `httpUrl`，在缺失时回退为 `httpOrigin`。
- 调试输出不包含 `httpUrl` 原文，因此不建议从日志中直接解析完整 URL。

章节来源
- [mcp.rs:88-121](file://codex-rs/app-server-protocol/src/protocol/v2/mcp.rs#L88-L121)
- [ListMcpServerStatusResponse.json](file://codex-rs/app-server-protocol/schema/json/v2/ListMcpServerStatusResponse.json)
- [McpServerStatus.ts](file://codex-rs/app-server-protocol/schema/typescript/v2/McpServerStatus.ts)
- [mcp_server_status.rs:1155-1190](file://codex-rs/app-server/tests/suite/v2/mcp_server_status.rs#L1155-L1190)

## 使用示例与调试方法

### 使用 stdio 到 UDS 转换器
典型用法是将 CLI 或外部工具的 stdin/stdout 桥接到某个 UDS：
- 在 CLI 中，可通过子命令或参数指定 socket 路径，然后调用 stdio 到 UDS 转换器。
- 外部进程只需向标准输入写入协议数据，并从标准输出读取响应。

注意事项：
- 必须确保 socket 路径指向有效的服务端 socket。
- 如果服务端快速关闭连接，可能触发平台相关的 write shutdown 错误，转换器会忽略 `NotConnected`。
- 若 socket 不存在或服务端不可用，应优先检查目录权限、服务端是否启动、路径是否正确。

### 查看 MCP 服务器状态端点
通过 v2 `mcp/server/status/list` 接口获取 MCP 服务器状态后：
- 检查 `runtimeStatus` 确认连接是否可达。
- 检查 `httpOrigin` 获得无凭据的 origin。
- 检查 `httpUrl` 获取含 path 与 query 的完整调用 URL。
- 若 `httpUrl` 为 null 或未返回，说明服务端为 stdio 模式或为旧版本。
- 在调试输出中不要手工拼接 `httpUrl`，因为完整值不参与 `Debug` 表示。

章节来源
- [mcp.rs:88-121](file://codex-rs/app-server-protocol/src/protocol/v2/mcp.rs#L88-L121)
- [mcp_server_status.rs:1155-1190](file://codex-rs/app-server/tests/suite/v2/mcp_server_status.rs#L1155-L1190)

### 使用 TCP 隧道
典型步骤：
1. 准备可信代理来源文件，每行一个 HTTPS origin。
2. 启动 TCP 隧道，传入代理 URL、可信来源文件、目标 authority。
3. 通过 stdin 发送 CONNECT 扩展头和 Bearer token。
4. 本地程序连接输出的回环地址，即可通过 HTTP/3 CONNECT 访问远端。

调试建议：
- 开启 `--diagnostics-json`，观察 stderr 中的结构化记录。
- 关注 phase 字段，区分 startup、control、connect、transport。
- 关注 code 字段，区分 failed、timeout、rejected、closed、draining、invalid_input。
- 如果是 CONNECT 被拒绝，查看 http_status 字段。
- 如果代理连接不稳定，检查 QUIC 握手、keep-alive 和网络连通性。

章节来源
- [tcp-tunnel/lib.rs:1-200](file://codex-rs/tcp-tunnel/src/lib.rs#L1-L200)
- [tcp-tunnel/lib.rs:201-533](file://codex-rs/tcp-tunnel/src/lib.rs#L201-L533)

## 与其他通信方式对比

| 通信方式 | 适用场景 | 优点 | 缺点 | 选择原则 |
|---|---|---|---|---|
| Unix Domain Socket | 同机进程间通信 | 低延迟、内核级拷贝、无需网络栈 | 仅限本机，跨进程需考虑权限 | 同机高性能 IPC 首选 |
| 管道 | 简单父子进程通信 | 实现简单 | 不适合高并发多连接 | 简单单向或双向小流量 |
| TCP | 跨主机或容器间通信 | 通用、可穿越防火墙 | 有网络开销和安全风险 | 需要跨主机或跨网络边界 |
| HTTP/WebSocket | 标准化 API 或实时事件 | 生态成熟、易于调试 | 协议开销较大 | 需要标准化接口或浏览器集成 |
| TCP 隧道 | 通过 HTTP/3 CONNECT 复用远端代理 | 复用连接、可控本地入口 | 依赖代理、配置复杂 | 需要通过 MASQUE 或 HTTP/3 代理访问远端 |
| MCP 状态接口 | 上报 MCP 服务器启停、工具目录与可用端点 | 暴露 origin 与完整 URL，便于客户端直连 | 字段行为因传输方式而异 | 需要在同一进程中列举 MCP 能力并复用其 HTTP 端点 |

[本节为概念性对比，不直接分析具体代码行]

## 故障排查指南

### UDS 无法连接
- 检查 socket 路径是否存在。
- Unix：确认 socket 目录权限为 `0o700`，且当前用户拥有目录。
- Windows：确认目录由当前用户创建且 DACL 符合预期；不要手动修改为宽松权限。
- 如果路径经过符号链接，注意 Unix 侧会自动 canonicalize，但仍需确保最终目标有效。
- 若出现“隐式 daemon 连接需要非提权的当前用户令牌”，请检查当前进程和对端进程是否提权。

章节来源
- [uds/lib.rs:1-120](file://codex-rs/uds/src/lib.rs#L1-L120)
- [uds/lib.rs:201-375](file://codex-rs/uds/src/lib.rs#L201-L375)

### stdio 到 UDS 无输出或提前退出
- 检查是否传入了唯一的 socket 路径。
- 检查服务端是否正在监听对应 socket。
- 如果服务端快速关闭，write shutdown 可能报错，转换器会忽略 `NotConnected`；若仍有错误，应检查服务端关闭时机。
- 若 stdin 写入失败，会直接报告复制错误。

章节来源
- [stdio-to-uds/lib.rs:1-46](file://codex-rs/stdio-to-uds/src/lib.rs#L1-L46)

### MCP 状态中 httpUrl 为空
- 若 MCP 尚未启动或启动失败，`httpOrigin` 与 `httpUrl` 都应为 null，可优先检查 `toolsError`。
- 若 MCP 使用 stdio 传输，`httpUrl` 预期为 null，应从 `httpOrigin` 推断基础地址。
- 若调用方是老版本服务端，`httpUrl` 可能根本不在 JSON 中，应按 optional 处理。
- 不要在日志中拼凑 `httpUrl`，因为完整值会被脱敏。

章节来源
- [mcp.rs:88-121](file://codex-rs/app-server-protocol/src/protocol/v2/mcp.rs#L88-L121)
- [ListMcpServerStatusResponse.json](file://codex-rs/app-server-protocol/schema/json/v2/ListMcpServerStatusResponse.json)
- [mcp_server_status.rs:1155-1190](file://codex-rs/app-server/tests/suite/v2/mcp_server_status.rs#L1155-L1190)

### TCP 隧道启动失败
- 检查 `--proxy-url` 是否为合法的 HTTPS origin。
- 检查 `--proxy-origins-file` 是否包含代理 URL 的 origin。
- 检查 `--target` 是否包含非零端口且不含凭名字符。
- 检查 listen address 是否为回环地址。
- 如果使用 `--diagnostics-json`，优先根据 phase 和 code 定位问题。

章节来源
- [tcp-tunnel/lib.rs:1-120](file://codex-rs/tcp-tunnel/src/lib.rs#L1-L120)
- [tcp-tunnel/lib.rs:201-533](file://codex-rs/tcp-tunnel/src/lib.rs#L201-L533)

### TCP 隧道连接中断
- 观察 diagnostics 是否报告 closed、draining 或 timeout。
- 如果是代理连接丢失，隧道会尝试重连；检查网络、QUIC 握手和代理可用性。
- 如果是 CONNECT 被拒绝，查看 http_status。
- 避免依赖单次 TCP 流的生命周期，因为重连会丢弃未完成流。

章节来源
- [tcp-tunnel/lib.rs:201-533](file://codex-rs/tcp-tunnel/src/lib.rs#L201-L533)

## 结论
Codex 的 UDS 通信机制以跨平台抽象为核心，兼顾 Unix 的文件权限模型和 Windows 的 DACL 与令牌模型。stdio 到 UDS 转换器提供了简洁可靠的本地桥接，而 TCP 隧道则在回环 TCP 之上实现了基于 HTTP/3 CONNECT 的可复用代理通道。

随着 v2 MCP 状态接口新增 `httpOrigin` 与 `httpUrl`，上层客户端可以在不重复拼接 socket 路径的情况下，直接使用 MCP 服务器的完整 HTTP 端点。这一设计同时兼顾了安全性与兼容性：origin 不含敏感段，完整 URL 在调试输出中被脱敏，旧服务端仍然可以通过省略 optional 字段向后兼容。

在实际使用中：
- 同机高性能 IPC 优先选择 UDS。
- 需要绕过代理或复用远端连接时使用 TCP 隧道。
- 通过 v2 MCP 状态接口选取可用的 HTTP 端点，并妥善降级处理 missing 字段。
- 始终遵循最小权限原则，避免公开 socket 目录或放宽 ACL。
- 遇到问题时，优先检查路径、权限、提权状态、代理来源和诊断输出。