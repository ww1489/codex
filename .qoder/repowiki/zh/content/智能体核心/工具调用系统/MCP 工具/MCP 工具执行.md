# MCP 工具执行

<cite>
**本文引用的文件**   
- [codex-mcp/lib.rs](file://codex-rs/codex-mcp/src/lib.rs)
- [codex-mcp/server.rs](file://codex-rs/codex-mcp/src/server.rs)
- [codex-mcp/tools.rs](file://codex-rs/codex-mcp/src/tools.rs)
- [codex-mcp/binding.rs](file://codex-rs/codex-mcp/src/binding.rs)
- [codex-mcp/connection_manager.rs](file://codex-rs/codex-mcp/src/connection_manager.rs)
- [codex-mcp/catalog.rs](file://codex-rs/codex-mcp/src/catalog.rs)
- [codex-mcp/rmcp_client.rs](file://codex-rs/codex-mcp/src/rmcp_client.rs)
- [codex-mcp/managed_client.rs](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs)
- [codex-mcp/runtime.rs](file://codex-rs/codex-mcp/src/runtime.rs)
- [codex-mcp/tool_catalog.rs](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs)
- [codex-mcp/startup.rs](file://codex-rs/codex-mcp/src/connection_manager/startup.rs)
- [codex-mcp/sandbox_metadata.rs](file://codex-rs/codex-mcp/src/sandbox_metadata.rs)
- [codex-mcp/resource_client.rs](file://codex-rs/codex-mcp/src/resource_client.rs)
- [codex-mcp/README.md](file://codex-rs/codex-mcp/README.md)
- [scripts/mcp_conformance/README.md](file://scripts/mcp_conformance/README.md)
- [app-server-protocol/common.rs](file://codex-rs/app-server-protocol/src/protocol/common.rs)
- [app-server-protocol/v2/thread.rs](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs)
- [app-server-protocol/v2/shared.rs](file://codex-rs/app-server-protocol/src/protocol/v2/shared.rs)
- [app-server-protocol/schema/json/v2/ThreadSearchPartialNotification.json](file://codex-rs/app-server-protocol/schema/json/v2/ThreadSearchPartialNotification.json)
- [app-server-protocol/schema/json/v2/ModelProviderDefaultSetParams.json](file://codex-rs/app-server-protocol/schema/json/v2/ModelProviderDefaultSetParams.json)
- [sdk/python/generated/notification_registry.py](file://sdk/python/src/openai_codex/generated/notification_registry.py)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与缓存](#性能与缓存)
8. [错误处理与故障恢复](#错误处理与故障恢复)
9. [MCP 协议与 app-server v2 扩展](#mcp-协议与-app-server-v2-扩展)
10. [工具开发指南](#工具开发指南)
11. [测试与调试](#测试与调试)
12. [结论](#结论)

## 引言
本文件面向需要在 Codex 中理解、使用或扩展 MCP（Model Context Protocol）工具执行能力的开发者。文档围绕以下目标展开：
- 说明工具调用的完整生命周期：参数预处理、远程方法调用、结果后处理。
- 解释工具发现机制：服务注册、能力协商、动态加载与目录规范化。
- 描述工具执行环境：上下文传递、环境变量管理、权限与沙箱隔离。
- 总结结果处理策略：响应解析、数据转换、缓存和事件订阅。
- 提供工具开发指南：接口约定、错误处理、性能优化建议。
- 给出测试方法与调试技巧，包括官方一致性测试和生产回归测试。
- 说明 app-server v2 协议中与工具调用相关的错误、线程搜索流式通知以及账户通知字段扩展。

## 项目结构
Codex 的 MCP 实现位于 `codex-rs/codex-mcp` crate 中，围绕“运行时 → 连接集合 → 客户端 → 工具目录”分层组织：
- 运行时层：线程级状态、发布/替换、环境选择、事件流。
- 连接管理层：聚合多个 MCP 服务器连接、启动顺序、能力与工具目录聚合。
- RMCP 客户端层：传输初始化、OAuth/认证、工具列表获取、调用封装。
- 绑定层：将模型可见的工具名称映射到具体服务器和连接，并固化权限来源。
- 工具元数据层：过滤、命名规范、去重与哈希后缀。
- 资源与事件层：资源列表、模板、读取与事件订阅。
- 配置与目录层：服务注册来源、优先级、协议模式与扩展能力。

```mermaid
graph TB
    Runtime["McpRuntime<br/>线程级运行时"] --> ConnectionSet["McpConnectionSet<br/>连接集合"]
    ConnectionSet --> ManagedClient["ManagedClient<br/>受管客户端"]
    ManagedClient --> RmcpClient["RmcpClient<br/>底层 RMCP 客户端"]
    Binding["McpBinding<br/>不可变绑定"] --> PreparedCall["PreparedMcpCall<br/>已准备调用"]
    Catalog["目录构建<br/>catalog.rs"] --> Tools["工具元数据<br/>tools.rs"]
    Startup["启动流程<br/>startup.rs"] --> ConnectionSet
```

**图表来源**
- [codex-mcp/runtime.rs:1-200](file://codex-rs/codex-mcp/src/runtime.rs#L1-L200)
- [codex-mcp/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-mcp/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-mcp/binding.rs:1-120](file://codex-rs/codex-mcp/src/binding.rs#L1-L120)
- [codex-mcp/catalog.rs:1-120](file://codex-rs/codex-mcp/src/catalog.rs#L1-L120)
- [codex-mcp/tools.rs:1-80](file://codex-rs/codex-mcp/src/tools.rs#L1-L80)
- [codex-mcp/startup.rs:1-80](file://codex-rs/codex-mcp/src/connection_manager/startup.rs#L1-L80)

**章节来源**
- [codex-mcp/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

## 核心组件
- **McpRuntime**：维护线程级 MCP 运行时，负责发布新的连接集、保留旧绑定租约、管理事件流取消和资源来源。
- **McpConnectionSet**：聚合所有 MCP 服务器的连接视图，协调启动、能力探测、工具目录刷新和就绪状态。
- **ManagedClient**：对底层 RmcpClient 的封装，包含工具目录、超时、会话授权、租赁共享和请求路由。
- **McpBinding / PreparedMcpCall**：将模型可见的工具名与具体服务器、连接、目录快照、权限来源绑定，并在调用时保证目录未变更。
- **ToolInfo / ToolFilter**：工具元数据与启用/禁用过滤；对外暴露可被模型使用的规范化名称。
- **Catalog / Server Source**：定义 MCP 服务器注册来源、优先级、协议模式和认证策略。
- **Resource Client / Event Stream**：资源分页、读取与事件订阅的生命周期管理。

**章节来源**
- [codex-mcp/runtime.rs:1-200](file://codex-rs/codex-mcp/src/runtime.rs#L1-L200)
- [codex-mcp/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-mcp/managed_client.rs:1-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L1-L184)
- [codex-mcp/binding.rs:1-120](file://codex-rs/codex-mcp/src/binding.rs#L1-L120)
- [codex-mcp/tools.rs:1-80](file://codex-rs/codex-mcp/src/tools.rs#L1-L80)
- [codex-mcp/catalog.rs:1-120](file://codex-rs/codex-mcp/src/catalog.rs#L1-L120)

## 架构总览
下图展示从模型侧发起工具调用到 MCP 服务端响应的关键路径，以及各层的职责边界。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Runtime as "McpRuntime"
    participant Binding as "McpBinding"
    participant Prepared as "PreparedMcpCall"
    participant Client as "ManagedClient"
    participant Rmcp as "RmcpClient"
    participant Server as "MCP 服务端"

    Caller->>Runtime: 选择工具并传入参数
    Runtime->>Binding: prepare_call(server, tool)
    Binding-->>Caller: PreparedMcpCall(含权限来源与目录快照)
    Caller->>Prepared: call(arguments, meta, timeout)
    Prepared->>Client: call_tool(name, arguments, meta_for_session, timeout)
    Client->>Rmcp: 发送工具调用请求
    Rmcp->>Server: 远程工具方法
    Server-->>Rmcp: CallToolResult
    Rmcp-->>Client: 原始结果
    Client-->>Prepared: 原始结果
    Prepared-->>Caller: CallToolResult(标准化内容)
```

**图表来源**
- [codex-mcp/binding.rs:201-450](file://codex-rs/codex-mcp/src/binding.rs#L201-L450)
- [codex-mcp/managed_client.rs:80-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L80-L184)
- [codex-mcp/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)

**章节来源**
- [codex-mcp/binding.rs:201-450](file://codex-rs/codex-mcp/src/binding.rs#L201-L450)
- [codex-mcp/managed_client.rs:80-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L80-L184)

## 详细组件分析

### 工具调用流程
工具调用分为三个阶段：参数预处理、远程调用、结果后处理。

```mermaid
flowchart TD
    Start(["开始"]) --> Prepare["准备调用<br/>固定目录快照与权限来源"]
    Prepare --> Meta["附加元数据<br/>沙箱策略/网络策略/会话租赁ID"]
    Meta --> Timeout["计算有效超时<br/>服务端超时与请求超时的最小值"]
    Timeout --> Remote["调用 ManagedClient.call_tool"]
    Remote --> Result["标准化结果<br/>content/structured_content/is_error/meta"]
    Result --> End(["结束"])
```

- **参数预处理**
  - 通过 `McpBinding.prepare_call` 根据模型可见名称查找对应服务器与工具。
  - `PreparedMcpCall.new` 固化目录快照、权限来源、服务器元数据和插件信息。
  - 可选的 `augment_sandbox_metadata` 注入沙箱策略与本地启动器路径。
- **远程方法调用**
  - `call_with_preparation` 计算有效超时，添加可信访问上下文，并按剩余时间限制远端调用。
  - `ManagedClient.call_tool` 在共享租赁范围内执行，必要时附加租赁 ID 到 `_meta`。
- **结果后处理**
  - `call_tool_result_from_rmcp` 将 RMCP 结果转换为 Codex 协议中的 `CallToolResult`，并对内容做 JSON 序列化容错。

**图表来源**
- [codex-mcp/binding.rs:201-450](file://codex-rs/codex-mcp/src/binding.rs#L201-L450)
- [codex-mcp/managed_client.rs:80-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L80-L184)

**章节来源**
- [codex-mcp/binding.rs:201-450](file://codex-rs/codex-mcp/src/binding.rs#L201-L450)
- [codex-mcp/managed_client.rs:80-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L80-L184)

### 工具发现与服务注册
工具发现由目录构建与连接管理协同完成：

- **服务注册来源**
  - 支持插件、显式选择、配置、兼容性与扩展等多种来源，并赋予不同优先级。
  - 区分主机拥有与执行器发现的配置，控制凭据解析权限。
- **能力协商**
  - 客户端能力与扩展在连接建立前根据服务器来源与网络策略生成。
  - 企业授权扩展、沙箱状态能力、工具目录缓存能力等按协议模式启用。
- **动态加载**
  - 启动阶段列出工具，应用每服务器工具过滤器，再针对 Codex Apps 或普通 MCP 工具进行规范化。
  - 支持通知驱动的目录刷新，避免频繁全量拉取。

```mermaid
flowchart TD
    Register["注册服务<br/>catalog.rs"] --> Resolve["解析来源与优先级"]
    Resolve --> Negotiate["协商能力与扩展"]
    Negotiate --> ListTools["列出工具<br/>rmcp_client.rs"]
    ListTools --> Filter["应用工具过滤器<br/>tools.rs"]
    Filter --> Normalize["规范化模型可见名称<br/>tools.rs"]
    Normalize --> Publish["发布目录快照<br/>tool_catalog.rs"]
```

**图表来源**
- [codex-mcp/catalog.rs:1-200](file://codex-rs/codex-mcp/src/catalog.rs#L1-L200)
- [codex-mcp/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-mcp/tools.rs:1-200](file://codex-rs/codex-mcp/src/tools.rs#L1-L200)
- [codex-mcp/tool_catalog.rs:1-120](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L1-L120)

**章节来源**
- [codex-mcp/catalog.rs:1-200](file://codex-rs/codex-mcp/src/catalog.rs#L1-L200)
- [codex-mcp/connection_manager.rs:201-568](file://codex-rs/codex-mcp/src/connection_manager.rs#L201-L568)
- [codex-mcp/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-mcp/tools.rs:1-200](file://codex-rs/codex-mcp/src/tools.rs#L1-L200)

### 工具执行环境与权限
- **权限来源**
  - `McpPermissionSource` 区分“环境权限”和“线程权限”，分别来自文件系统沙箱上下文或线程权限配置。
  - `PreparedMcpCall.permission_source` 在构造时锁定权限来源，避免后续配置变化提升权限。
- **环境变量管理**
  - HTTP 传输支持 bearer token 环境变量与自定义头；存在显式 Authorization 头时视为已授权。
  - 执行器发现的服务不允许回退到主机环境变量解析凭据，仅允许执行器内凭据。
- **资源隔离与沙箱**
  - 沙箱策略以 `SandboxState` 形式注入 `_meta`，包含权限配置文件、Linux 沙箱可执行文件、工作目录等。
  - 本地 stdio 服务器可能获得 `codex/sandbox-launcher`，用于以相同权限运行子进程。
  - 远程或 HTTP 端点不共享宿主文件系统，因此不提供 launcher。

```mermaid
classDiagram
    class McpPermissionSource {
        +profile() PermissionProfile
    }
    class PreparedMcpCall {
        +permission_source() McpPermissionSource
        +augment_sandbox_metadata(meta, state)
        +sandbox_codex_executable() AbsolutePathBuf
    }
    class SandboxState {
        +permission_profile
        +codex_linux_sandbox_exe
        +sandbox_cwd
        +use_legacy_landlock
        +use_mxc
    }

    PreparedMcpCall --> McpPermissionSource : "返回"
    PreparedMcpCall --> SandboxState : "注入 _meta"
```

**图表来源**
- [codex-mcp/binding.rs:201-350](file://codex-rs/codex-mcp/src/binding.rs#L201-L350)
- [codex-mcp/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)
- [codex-mcp/server.rs:1-120](file://codex-rs/codex-mcp/src/server.rs#L1-L120)

**章节来源**
- [codex-mcp/binding.rs:201-350](file://codex-rs/codex-mcp/src/binding.rs#L201-L350)
- [codex-mcp/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)
- [codex-mcp/server.rs:1-120](file://codex-rs/codex-mcp/src/server.rs#L1-L120)

### 工具结果处理与缓存策略
- **响应解析**
  - RMCP 的 `CallToolResult` 被转换为 Codex 协议的 `CallToolResult`，内容项逐一序列化为 JSON 值，失败时使用占位字符串。
  - 结构化内容与错误标志直接透传，元数据也尝试序列化。
- **工具目录缓存**
  - 支持 `codex/tool-catalog-cache` 能力，按可缓存属性决定是否跨连接复用工具定义。
  - Codex Apps 工具在连接尚未就绪时可共享启动期快照，避免阻塞调用。
- **资源与事件缓存**
  - 资源分页读取与事件订阅均附带租赁 ID，确保生命周期一致。
  - 事件订阅在服务器移除或连接关闭时主动取消。

**章节来源**
- [codex-mcp/binding.rs:450-537](file://codex-rs/codex-mcp/src/binding.rs#L450-L537)
- [codex-mcp/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-mcp/resource_client.rs:1-150](file://codex-rs/codex-mcp/src/resource_client.rs#L1-L150)

## 依赖关系分析
MCP 模块之间的依赖关系如下：

```mermaid
graph LR
    Lib["lib.rs 导出"] --> Runtime["runtime.rs"]
    Lib --> Binding["binding.rs"]
    Lib --> ConnectionManager["connection_manager.rs"]
    Lib --> Catalog["catalog.rs"]
    Lib --> Tools["tools.rs"]
    Lib --> RmcpClient["rmcp_client.rs"]
    Lib --> ResourceClient["resource_client.rs"]
    Runtime --> ConnectionManager
    ConnectionManager --> RmcpClient
    Binding --> ConnectionManager
    Binding --> Tools
    Catalog --> Tools
```

**图表来源**
- [codex-mcp/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [codex-mcp/runtime.rs:1-200](file://codex-rs/codex-mcp/src/runtime.rs#L1-L200)
- [codex-mcp/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-mcp/binding.rs:1-120](file://codex-rs/codex-mcp/src/binding.rs#L1-L120)
- [codex-mcp/catalog.rs:1-120](file://codex-rs/codex-mcp/src/catalog.rs#L1-L120)
- [codex-mcp/tools.rs:1-80](file://codex-rs/codex-mcp/src/tools.rs#L1-L80)
- [codex-mcp/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-mcp/resource_client.rs:1-150](file://codex-rs/codex-mcp/src/resource_client.rs#L1-L150)

**章节来源**
- [codex-mcp/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

## 性能与缓存
- **默认超时**
  - 启动超时默认为 30 秒，工具调用超时默认也为 300 秒。
  - 调用时可进一步缩小超时为服务端配置的超时与请求超时的较小值。
- **工具目录缓存**
  - 支持可缓存目录的能力协商；Codex Apps 工具在启动期间可使用共享快照。
  - 通知驱动刷新避免每次全量拉取，仅在收到变更时更新。
- **连接共享与租赁**
  - 共享连接上的请求通过租赁 ID 路由回原会话，防止并发混淆。
  - 共享租赁取消时会拒绝操作，避免悬空请求。
- **指标与遥测**
  - 工具列表时长、Codex Apps 刷新时长等指标用于定位慢路径。
  - 启动就绪状态会记录是否缓存可用、是否为必需服务器。

**章节来源**
- [codex-mcp/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-mcp/managed_client.rs:1-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L1-L184)
- [codex-mcp/tool_catalog.rs:1-120](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L1-L120)

## 错误处理与故障恢复
- **认证与登录**
  - 启动失败若需要认证，会输出可读提示：GitHub MCP OAuth 不支持、企业授权需重新登录、远程服务器走 OAuth、本地服务器可通过命令登录。
  - EMA 认证失败会标记为需要重新认证。
- **超时与重试**
  - 启动超时会在错误消息中提示调整 `startup_timeout_sec`。
  - Codex Apps 的重连采用指数退避，最大退避时间为 30 秒。
- **目录变更保护**
  - `PreparedMcpCall.call_with_preparation` 在目录变更后拒绝执行，保证调用始终基于准备的快照。
- **资源与事件错误**
  - 资源读取与事件订阅在连接关闭、取消或服务错误时返回明确错误。
  - 事件订阅在托管 MCP 事件服务器移除时主动取消。

**章节来源**
- [codex-mcp/startup.rs:1-143](file://codex-rs/codex-mcp/src/connection_manager/startup.rs#L1-L143)
- [codex-mcp/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-mcp/binding.rs:201-450](file://codex-rs/codex-mcp/src/binding.rs#L201-L450)
- [codex-mcp/resource_client.rs:1-150](file://codex-rs/codex-mcp/src/resource_client.rs#L1-L150)

## MCP 协议与 app-server v2 扩展
本节补充与 MCP 工具执行和线程通信相关的 app-server v2 协议扩展。它们并非 MCP 工具自身的方法，但会影响客户端如何解析错误、如何处理搜索结果的通知流，以及如何理解账户状态变更。

### 生物策略错误 bioPolicy
在 Core 层产生的生物策略拦截会通过 `CoreCodexErrorInfo::BioPolicy` 映射到 v2 协议中的 `CodexErrorInfo::BioPolicy` 枚举成员。这意味着客户端不再只看到通用的 “other” 或其他模糊错误类型，而是可以依据明确的驼峰错误码区分生物策略拦截。该行为在 v2 协议单元测试中有断言，确认 `CoreCodexErrorInfo::BioPolicy` 对应 `json!("bioPolicy")`。

- **触发条件**
  - Core 安全策略检测到违反生物策略的请求。
- **对外表现**
  - `CodexErrorInfo::BioPolicy` 在序列化中使用驼峰值 `"bioPolicy"`。
- **客户端含义**
  - 可在前端或 SDK 中以 `bio_policy = "bioPolicy"` 的形式识别并展示特定交互提示。

```mermaid
flowchart TD
    Core["Core 层 BioPolicy 拦截"] --> Mapper["v2 错误映射"]
    Mapper --> CodexError["CodexErrorInfo::BioPolicy"]
    CodexError --> Client["客户端按 bioPolicy 分支处理"]
```

**图表来源**
- [app-server-protocol/v2/shared.rs:92-182](file://codex-rs/app-server-protocol/src/protocol/v2/shared.rs#L92-L182)
- [app-server-protocol/v2/tests.rs:5038](file://codex-rs/app-server-protocol/src/protocol/v2/tests.rs#L5038)
- [sdk/python/generated/v2_all.py:584](file://sdk/python/src/openai_codex/generated/v2_all.py#L584)

**章节来源**
- [app-server-protocol/v2/shared.rs:92-182](file://codex-rs/app-server-protocol/src/protocol/v2/shared.rs#L92-L182)
- [sdk/python/generated/notification_registry.py:1-300](file://sdk/python/src/openai_codex/generated/notification_registry.py#L1-L300)

### 线程搜索流式请求 thread/search/stream 与部分通知 thread/search/partial
协议新增了实验性的流式线程搜索能力：`thread/search/stream` 是一个尽力而行的分片搜索结果通知通道，其最终响应是权威结果；`thread/search/partial` 是在正式页面之前发送的部分匹配批次。同时新增 `thread/search/stream/cancel` 用于在同一连接上取消流式搜索。

- **请求语义**
  - `thread/search/stream` 使用与 `thread/search` 相同的 `ThreadSearchParams`，并限定 `search_term` 的最大长度：截去空白字符后最多 65536 个 UTF-8 字节。
  - 该请求标记为 `manual_payload_conversion`，表明其负载不会完全自动序列化为标准响应格式。
  - 取消请求使用 `thread/search/stream/cancel`，并以同一连接上的 `requestId` 匹配正在执行的流。
- **部分通知语义**
  - `ThreadSearchPartialNotification` 携带当前连接的 `requestId` 与一批 `ThreadSearchResult`。
  - 它是“尽力而为”的发现通知：行唯一、按发现顺序到达，但在负载较重时可能丢包，也可能不在最终排序页中。
  - 最终响应或错误出现后，不再发送后续 partial；客户端应以后者覆盖临时匹配项。
- **终止与取消语义**
  - `thread/search/cancel` 仅影响同步 `thread/search`；`thread/search/stream/cancel` 仅影响 `thread/search/stream`。
  - 取消幂等：取消响应确认后，中断的搜索会以错误完成，先停止并回收子进程。
  - 如果完成与取消竞争，原有搜索仍可能成功；已完成搜索不受取消影响。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant Server as "app-server"

    Client->>Server: thread/search/stream(params)
    loop 部分匹配批
        Server-->>Client: thread/search/partial{requestId, data}
    end
    Server-->>Client: thread/search stream 最终响应或错误
    Client->>Server: thread/search/stream/cancel{requestId}
    Server-->>Client: stream cancel 确认或后续中止错误
```

**图表来源**
- [app-server-protocol/common.rs:893-910](file://codex-rs/app-server-protocol/src/protocol/common.rs#L893-L910)
- [app-server-protocol/v2/thread.rs:1601-1740](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L1601-L1740)
- [app-server-protocol/schema/json/v2/ThreadSearchPartialNotification.json:1-30](file://codex-rs/app-server-protocol/schema/json/v2/ThreadSearchPartialNotification.json#L1-L30)

**章节来源**
- [app-server-protocol/common.rs:893-910](file://codex-rs/app-server-protocol/src/protocol/common.rs#L893-L910)
- [app-server-protocol/v2/thread.rs:1601-1740](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L1601-L1740)

### 账户通知 account/updated 的 reason 字段
账户更新通知的生成产物已在 Python SDK 注册表中以 `AccountUpdatedNotification` 表示，并被 `notification_registry.py` 注册到 `account/updated` 通知类型。更新要求新增可空的 `reason` 字段，用于表达首次保存工作区路由就绪且认证所有者未变时的初始路由通知场景。

由于本次更新的证据主要来源于现有生成文件与通知注册表，而不包含具体的 Pydantic 模型定义差异，因此在实际应用中：
- 客户端应按 `AccountUpdatedNotification.reason` 为可空字段进行解析。
- 当值为 `workspaceRoutingReady` 时，表示工作区路由已就绪且所有者未发生变化，这是连接初始化阶段的初始路由通知语义。
- 该通知即使在线程连接初始化前即就绪也应发出，用于提前暴露路由状态。

```mermaid
stateDiagram
    [*] --> Initializing
    Initializing --> WorkspaceRoutingReady : account/updated(reason=workspaceRoutingReady)
    WorkspaceRoutingReady --> Active : 正常账户更新
```

**图表来源**
- [sdk/python/generated/notification_registry.py:100-220](file://sdk/python/src/openai_codex/generated/notification_registry.py#L100-L220)

**章节来源**
- [sdk/python/generated/notification_registry.py:100-220](file://sdk/python/src/openai_codex/generated/notification_registry.py#L100-L220)

### 模型提供方默认设置 ModelProviderDefaultSetParams
`ModelProviderDefaultSetParams` 表示设置新线程和未作用域模型列表默认的模型提供方，其必需字段为 `providerId`。它与 MCP 工具目录无关，但与 Codex 模型选择能力相关，常出现在线程或会话初始化上下文中，影响后续调用默认选用的模型提供方。

- **字段语义**
  - `providerId`：配置的默认模型提供方 ID。
- **适用场景**
  - 为新线程设置默认提供方。
  - 在未指定 scoped model list 时使用该提供方作为默认项。

```mermaid
flowchart TD
    Params["ModelProviderDefaultSetParams{providerId}"] --> Default["设置默认模型提供方"]
    Default --> NewThreads["新线程使用 providerId"]
    Default --> UnscopedLists["未作用域模型列表使用 providerId"]
```

**图表来源**
- [app-server-protocol/schema/json/v2/ModelProviderDefaultSetParams.json:1-14](file://codex-rs/app-server-protocol/schema/json/v2/ModelProviderDefaultSetParams.json#L1-L14)

**章节来源**
- [app-server-protocol/schema/json/v2/ModelProviderDefaultSetParams.json:1-14](file://codex-rs/app-server-protocol/schema/json/v2/ModelProviderDefaultSetParams.json#L1-L14)

## 工具开发指南

### 接口与元数据约定
- **工具元数据**
  - 使用 `ToolInfo` 表达服务器名、并行能力、模型可见名称、命名空间、原始 MCP 工具定义、连接器信息等。
  - 模型可见名称经过清洗、去重与哈希后缀，确保唯一且不超过 API 长度限制。
- **可见性控制**
  - 工具可通过 `ui.visibility` 字段声明是否对模型可见；未声明则默认可见。
- **文件名参数**
  - Codex Apps 工具支持 `openai/fileParams` 可选字段，用于描述每个文件输入参数的额外元数据。

**章节来源**
- [codex-mcp/tools.rs:1-200](file://codex-rs/codex-mcp/src/tools.rs#L1-L200)
- [codex-mcp/tool_catalog.rs:1-120](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L1-L120)

### 错误处理最佳实践
- **认证失败**
  - 明确区分 OAuth、Bearer Token、EMA 认证失败，并在提示中给出恢复步骤。
- **超时与取消**
  - 调用应尊重服务端配置的超时，并在请求侧设置更严格的截止时间。
  - 共享租赁取消时立即失败，避免悬挂任务。
- **目录变更**
  - 如果工具调用需要强一致性，应在准备阶段捕获目录快照并在执行前校验。
- **生物策略拦截**
  - 客户端收到 `bioPolicy` 错误时应将其视为可分类的安全策略错误，而不是通用 unknown 错误。

**章节来源**
- [codex-mcp/startup.rs:1-143](file://codex-rs/codex-mcp/src/connection_manager/startup.rs#L1-L143)
- [codex-mcp/managed_client.rs:80-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L80-L184)
- [codex-mcp/binding.rs:201-450](file://codex-rs/codex-mcp/src/binding.rs#L201-L450)
- [app-server-protocol/v2/shared.rs:92-182](file://codex-rs/app-server-protocol/src/protocol/v2/shared.rs#L92-L182)

### 性能优化建议
- **减少工具列表频率**
  - 利用通知驱动的目录刷新，仅在服务器通知变更时重新拉取。
- **复用连接与缓存**
  - 使用共享连接并在同一会话内复用；对于 Codex Apps 工具，优先使用启动期快照。
- **限制输出大小**
  - 可为特定工具配置 `output_token_limit`，限制单次调用的输出预算。
- **避免不必要的全量扫描**
  - 使用 `list_all_tools` 与过滤器结合，只收集模型可见工具。

**章节来源**
- [codex-mcp/connection_manager.rs:201-568](file://codex-rs/codex-mcp/src/connection_manager.rs#L201-L568)
- [codex-mcp/managed_client.rs:1-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L1-L184)
- [codex-mcp/binding.rs:201-350](file://codex-rs/codex-mcp/src/binding.rs#L201-L350)

## 测试与调试

### 官方一致性测试
Codex 的可执行程序通过 Python 脚本接入 Model Context Protocol 官方一致性套件，覆盖：
- 传统、中间与现代协议版本。
- localhost HTTP 与 stdio 传输。
- OAuth 认证与附加安全回归夹具。

运行方式要点：
- 安装冻结的工作区依赖并构建 Codex。
- 使用仓库中锁定的 Node.js 版本与 Python 3.10+。
- 指定已构建的 Codex 二进制与上游 JavaScript 测试运行器。
- 基线报告用于断言无新增失败；不得通过再生成基线来隐藏回归。

**章节来源**
- [scripts/mcp_conformance/README.md:1-121](file://scripts/mcp_conformance/README.md#L1-L121)

### 调试技巧
- **查看启动就绪状态**
  - 通过连接集合记录每个服务器的启动阶段、是否缓存可用、是否为必需服务器。
- **检查沙箱策略与启动器**
  - 确认 MCP 服务端是否声明 `codex/sandbox-state` 能力；检查 `_meta` 中是否注入策略与 launcher。
- **定位认证问题**
  - 根据错误提示判断是否需要 GitHub Personal Access Token、企业登录或本地登录命令。
- **追踪目录刷新**
  - 观察工具列表时长指标与通知刷新日志，识别缓慢或失败的目录拉取。
- **观察线程搜索流**
  - 验证 `thread/search/partial` 是否在最终响应前出现，并最终用权威响应覆盖临时结果。
  - 确认 `thread/search/stream/cancel` 只在对应连接上取消同名 `requestId` 的流式搜索。

**章节来源**
- [codex-mcp/tool_catalog.rs:1-120](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L1-L120)
- [codex-mcp/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)
- [codex-mcp/startup.rs:1-143](file://codex-rs/codex-mcp/src/connection_manager/startup.rs#L1-L143)
- [app-server-protocol/v2/thread.rs:1601-1740](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L1601-L1740)

## 结论
Codex 的 MCP 工具执行体系以“运行时—连接集合—客户端—绑定—工具目录”为主线，提供了安全的权限隔离、灵活的认证协商、稳定的目录缓存与可靠的错误恢复。结合 app-server v2 协议扩展后，生物策略错误可通过明确的 `bioPolicy` 错误码区分，线程搜索可提供部分匹配的增量通知并在最终响应中收敛，账户更新也可携带更丰富的路由就绪信号。对开发者而言，理解工具元数据、权限来源、沙箱策略、目录规范化与协议错误语义，是实现稳定 MCP 集成与扩展的关键。配合官方一致性测试与生产回归基线，可在保证协议合规的同时持续改进稳定性与性能。