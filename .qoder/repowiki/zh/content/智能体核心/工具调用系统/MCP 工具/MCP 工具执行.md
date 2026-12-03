# MCP 工具执行

<cite>
**本文引用的文件**
- [codex-rs/codex-mcp/src/lib.rs](file://codex-rs/codex-mcp/src/lib.rs)
- [codex-rs/codex-mcp/src/binding.rs](file://codex-rs/codex-mcp/src/binding.rs)
- [codex-rs/codex-mcp/src/tools.rs](file://codex-rs/codex-mcp/src/tools.rs)
- [codex-rs/codex-mcp/src/connection_manager.rs](file://codex-rs/codex-mcp/src/connection_manager.rs)
- [codex-rs/codex-mcp/src/rmcp_client.rs](file://codex-rs/codex-mcp/src/rmcp_client.rs)
- [codex-rs/codex-mcp/src/rmcp_client/managed_client.rs](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs)
- [codex-rs/codex-mcp/src/catalog.rs](file://codex-rs/codex-mcp/src/catalog.rs)
- [codex-rs/codex-mcp/src/tool_catalog.rs](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs)
- [codex-rs/codex-mcp/src/startup.rs](file://codex-rs/codex-mcp/src/connection_manager/startup.rs)
- [codex-rs/codex-mcp/src/sandbox_metadata.rs](file://codex-rs/codex-mcp/src/sandbox_metadata.rs)
- [codex-rs/codex-mcp/src/resource_client.rs](file://codex-rs/codex-mcp/src/resource_client.rs)
- [codex-rs/app-server/src/dynamic_tools.rs](file://codex-rs/app-server/src/dynamic_tools.rs)
- [codex-rs/app-server-protocol/src/protocol/v2/item.rs](file://codex-rs/app-server-protocol/src/protocol/v2/item.rs)
- [codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts)
- [codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts)
- [codex-rs/app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts](file://codex-rs/app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts)
- [codex-rs/protocol/src/dynamic_tools.rs](file://codex-rs/protocol/src/dynamic_tools.rs)
- [codex-rs/protocol/src/items/display.rs](file://codex-rs/protocol/src/items/display.rs)
- [codex-rs/protocol/src/items.rs](file://codex-rs/protocol/src/items.rs)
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
9. [动态工具返回值类型](#动态工具返回值类型)
10. [MCP 协议与 app-server v2 扩展](#mcp-协议与-app-server-v2-扩展)
11. [工具开发指南](#工具开发指南)
12. [测试与调试](#测试与调试)
13. [结论](#结论)

## 引言

本文面向需要在 Codex 中理解、使用或扩展 MCP（Model Context Protocol）工具执行能力的开发者，重点覆盖以下主题：

- 工具调用的完整生命周期：参数预处理、远程方法调用和结果后处理。
- 工具发现机制：服务注册、能力协商、动态加载与目录规范化。
- 工具执行环境：上下文传递、环境变量管理、资源隔离以及沙箱策略注入。
- 工具结果处理：响应解析、结构化内容降级策略、数据转换与缓存。
- 动态工具返回值类型的行为：`structuredContent`、`errorMessage`、`DynamicToolCallOutputContentItem` 和 `PromptWellbeingResult`。
- 工具开发指南：接口约定、错误处理和性能优化建议。
- 测试方法与调试技巧：官方一致性测试、连接就绪状态检查和流式通知调试。

## 项目结构

Codex 的 MCP 实现位于 `codex-rs/codex-mcp` crate 中，围绕“运行时 → 连接集合 → 客户端 → 工具目录”分层组织：

- **运行时层**：线程级状态、发布与替换、环境选择、事件流。
- **连接管理层**：聚合多个 MCP 服务器连接、启动顺序、能力与工具目录聚合。
- **RMCP 客户端层**：传输初始化、OAuth 或认证、工具列表获取和调用封装。
- **绑定层**：将模型可见的工具名称映射到具体服务器和连接，并固化权限来源。
- **工具元数据层**：过滤、命名规范、去重与哈希后缀。
- **资源与事件层**：资源列表、模板、读取与事件订阅。
- **配置与目录层**：服务注册来源、优先级、协议模式与扩展能力。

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

- [codex-rs/codex-mcp/src/runtime.rs:1-200](file://codex-rs/codex-mcp/src/runtime.rs#L1-L200)
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-rs/codex-mcp/src/binding.rs:1-120](file://codex-rs/codex-mcp/src/binding.rs#L1-L120)
- [codex-rs/codex-mcp/src/catalog.rs:1-120](file://codex-rs/codex-mcp/src/catalog.rs#L1-L120)
- [codex-rs/codex-mcp/src/tools.rs:1-80](file://codex-rs/codex-mcp/src/tools.rs#L1-L80)
- [codex-rs/codex-mcp/src/connection_manager/startup.rs:1-80](file://codex-rs/codex-mcp/src/connection_manager/startup.rs#L1-L80)

**章节来源**

- [codex-rs/codex-mcp/src/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

## 核心组件

- **McpRuntime**：维护线程级 MCP 运行时，负责发布新的连接集、保留旧绑定租约、管理事件流取消和资源来源。
- **McpConnectionSet**：聚合所有 MCP 服务器的连接视图，协调启动、能力探测、工具目录刷新和就绪状态。
- **ManagedClient**：对底层 RmcpClient 的封装，包含工具目录、超时、会话授权、租赁共享和请求路由。
- **McpBinding / PreparedMcpCall**：将模型可见的工具名与具体服务器、连接、目录快照、权限来源绑定，并在调用时保证目录未变更。
- **ToolInfo / ToolFilter**：工具元数据与启用或禁用过滤；对外暴露可被模型使用的规范化名称。
- **Catalog / Server Source**：定义 MCP 服务器注册来源、优先级、协议模式和认证策略。
- **Resource Client / Event Stream**：资源分页、读取与事件订阅的生命周期管理。

**章节来源**

- [codex-rs/codex-mcp/src/runtime.rs:1-200](file://codex-rs/codex-mcp/src/runtime.rs#L1-L200)
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-rs/codex-mcp/src/rmcp_client/managed_client.rs:1-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L1-L184)
- [codex-rs/codex-mcp/src/binding.rs:1-120](file://codex-rs/codex-mcp/src/binding.rs#L1-L120)
- [codex-rs/codex-mcp/src/tools.rs:1-80](file://codex-rs/codex-mcp/src/tools.rs#L1-L80)
- [codex-rs/codex-mcp/src/catalog.rs:1-120](file://codex-rs/codex-mcp/src/catalog.rs#L1-L120)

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

- [codex-rs/codex-mcp/src/binding.rs:201-450](file://codex-rs/codex-mcp/src/binding.rs#L201-L450)
- [codex-rs/codex-mcp/src/rmcp_client/managed_client.rs:80-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L80-L184)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)

**章节来源**

- [codex-rs/codex-mcp/src/binding.rs:201-450](file://codex-rs/codex-mcp/src/binding.rs#L201-L450)
- [codex-rs/codex-mcp/src/rmcp_client/managed_client.rs:80-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L80-L184)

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

  通过 `McpBinding.prepare_call` 根据模型可见名称查找对应服务器与工具；`PreparedMcpCall.new` 固化目录快照、权限来源、服务器元数据和插件信息；可选的 `augment_sandbox_metadata` 注入沙箱策略与本地启动器路径。

- **远程方法调用**

  `call_with_preparation` 计算有效超时，添加可信访问上下文，并按剩余时间限制远端调用；`ManagedClient.call_tool` 在共享租赁范围内执行，必要时附加租赁 ID 到 `_meta`。

- **结果后处理**

  `call_tool_result_from_rmcp` 将 RMCP 结果转换为 Codex 协议中的 `CallToolResult`，并对内容做 JSON 序列化容错。

**图表来源**

- [codex-rs/codex-mcp/src/binding.rs:201-450](file://codex-rs/codex-mcp/src/binding.rs#L201-L450)
- [codex-rs/codex-mcp/src/rmcp_client/managed_client.rs:80-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L80-L184)

**章节来源**

- [codex-rs/codex-mcp/src/binding.rs:201-450](file://codex-rs/codex-mcp/src/binding.rs#L201-L450)
- [codex-rs/codex-mcp/src/rmcp_client/managed_client.rs:80-184](file://codex-rs/codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L80-L184)

### 工具发现与服务注册

工具发现由目录构建与连接管理协同完成：

- **服务注册来源**

  支持插件、显式选择、配置、兼容性与扩展等多种来源，并赋予不同优先级；区分主机拥有与执行器发现的配置，控制凭据解析权限。

- **能力协商**

  客户端能力与扩展在连接建立前根据服务器来源与网络策略生成；企业授权扩展、沙箱状态能力、工具目录缓存能力等按协议模式启用。

- **动态加载**

  启动阶段列出工具，应用每服务器工具过滤器，再针对 Codex Apps 或普通 MCP 工具进行规范化；支持通知驱动的目录刷新，避免频繁全量拉取。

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

- [codex-rs/codex-mcp/src/catalog.rs:1-200](file://codex-rs/codex-mcp/src/catalog.rs#L1-L200)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-rs/codex-mcp/src/tools.rs:1-200](file://codex-rs/codex-mcp/src/tools.rs#L1-L200)
- [codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs:1-120](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L1-L120)

**章节来源**

- [codex-rs/codex-mcp/src/catalog.rs:1-200](file://codex-rs/codex-mcp/src/catalog.rs#L1-L200)
- [codex-rs/codex-mcp/src/connection_manager.rs:201-568](file://codex-rs/codex-mcp/src/connection_manager.rs#L201-L568)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-rs/codex-mcp/src/tools.rs:1-200](file://codex-rs/codex-mcp/src/tools.rs#L1-L200)

### 工具执行环境与权限

- **权限来源**

  `McpPermissionSource` 区分“环境权限”和“线程权限”，分别来自文件系统沙箱上下文或线程权限配置；`PreparedMcpCall.permission_source` 在构造时锁定权限来源，避免后续配置变化提升权限。

- **环境变量管理**

  HTTP 传输支持 bearer token 环境变量与自定义头；存在显式 Authorization 头时视为已授权；执行器发现的服务不允许回退到主机环境变量解析凭据，仅允许执行器内凭据。

- **资源隔离与沙箱**

  沙箱策略以 `SandboxState` 形式注入 `_meta`，包含权限配置文件、Linux 沙箱可执行文件、工作目录等；本地 stdio 服务器可能获得 `codex/sandbox-launcher`，用于以相同权限运行子进程；远程或 HTTP 端点不共享宿主文件系统，因此不提供 launcher。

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

- [codex-rs/codex-mcp/src/binding.rs:201-350](file://codex-rs/codex-mcp/src/binding.rs#L201-L350)
- [codex-rs/codex-mcp/src/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)
- [codex-rs/codex-mcp/src/server.rs:1-120](file://codex-rs/codex-mcp/src/server.rs#L1-L120)

**章节来源**

- [codex-rs/codex-mcp/src/binding.rs:201-350](file://codex-rs/codex-mcp/src/binding.rs#L201-L350)
- [codex-rs/codex-mcp/src/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)
- [codex-rs/codex-mcp/src/server.rs:1-120](file://codex-rs/codex-mcp/src/server.rs#L1-L120)

### 工具结果处理与缓存策略

- **响应解析**

  RMCP 的 `CallToolResult` 被转换为 Codex 协议的 `CallToolResult`，内容项逐一序列化为 JSON 值，失败时使用占位字符串；结构化内容与错误标志直接透传，元数据也尝试序列化。

- **工具目录缓存**

  支持 `codex/tool-catalog-cache` 能力，按可缓存属性决定是否跨连接复用工具定义；Codex Apps 工具在连接尚未就绪时可共享启动期快照，避免阻塞调用。

- **资源与事件缓存**

  资源分页读取与事件订阅均附带租赁 ID，确保生命周期一致；事件订阅在服务器移除或连接关闭时主动取消。

**章节来源**

- [codex-rs/codex-mcp/src/binding.rs:450-537](file://codex-rs/codex-mcp/src/binding.rs#L450-L537)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-rs/codex-mcp/src/resource_client.rs:1-150](file://codex-rs/codex-mcp/src/resource_client.rs#L1-L150)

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

- [codex-rs/codex-mcp/src/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)
- [codex-rs/codex-mcp/src/runtime.rs:1-200](file://codex-rs/codex-mcp/src/runtime.rs#L1-L200)
- [codex-rs/codex-mcp/src/connection_manager.rs:1-200](file://codex-rs/codex-mcp/src/connection_manager.rs#L1-L200)
- [codex-rs/codex-mcp/src/binding.rs:1-120](file://codex-rs/codex-mcp/src/binding.rs#L1-L120)
- [codex-rs/codex-mcp/src/catalog.rs:1-120](file://codex-rs/codex-mcp/src/catalog.rs#L1-L120)
- [codex-rs/codex-mcp/src/tools.rs:1-80](file://codex-rs/codex-mcp/src/tools.rs#L1-L80)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-rs/codex-mcp/src/resource_client.rs:1-150](file://codex-rs/codex-mcp/src/resource_client.rs#L1-L150)

**章节来源**

- [codex-rs/codex-mcp/src/lib.rs:1-154](file://codex-rs/codex-mcp/src/lib.rs#L1-L154)

## 性能与缓存

- **默认超时**

  启动超时默认为 30 秒，工具调用超时默认也为 300 秒；调用时可进一步缩小超时为服务端配置的超时与请求超时的较小值。

- **工具目录缓存**

  支持可缓存目录的能力协商；Codex Apps 工具在启动期间可使用共享快照；通知驱动刷新避免每次全量拉取，仅在收到变更时更新。

- **连接共享与租赁**

  共享连接上的请求通过租赁 ID 路由回原会话，防止并发混淆；共享租赁取消时会拒绝操作，避免悬空请求。

- **指标与遥测**

  工具列表时长、Codex Apps 刷新时长等指标用于定位慢路径；启动就绪状态会记录是否缓存可用、是否为必需服务器。

**章节来源**

- [codex-rs/codex-mcp/src/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-rs/codex-mcp/src/rmcp_client/managed_client.rs:1-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L1-L184)
- [codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs:1-120](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L1-L120)

## 错误处理与故障恢复

- **认证与登录**

  启动失败若需要认证，会输出可读提示：GitHub MCP OAuth 不支持、企业授权需重新登录、远程服务器走 OAuth、本地服务器可通过命令登录；EMA 认证失败会标记为需要重新认证。

- **超时与重试**

  启动超时会在错误消息中提示调整 `startup_timeout_sec`；Codex Apps 的重连采用指数退避，最大退避时间为 30 秒。

- **目录变更保护**

  `PreparedMcpCall.call_with_preparation` 在目录变更后拒绝执行，保证调用始终基于准备的快照。

- **资源与事件错误**

  资源读取与事件订阅在连接关闭、取消或服务错误时返回明确错误；事件订阅在托管 MCP 事件服务器移除时主动取消。

**章节来源**

- [codex-rs/codex-mcp/src/connection_manager/startup.rs:1-143](file://codex-rs/codex-mcp/src/connection_manager/startup.rs#L1-L143)
- [codex-rs/codex-mcp/src/rmcp_client.rs:1-120](file://codex-rs/codex-mcp/src/rmcp_client.rs#L1-L120)
- [codex-rs/codex-mcp/src/binding.rs:201-450](file://codex-rs/codex-mcp/src/binding.rs#L201-L450)
- [codex-rs/codex-mcp/src/resource_client.rs:1-150](file://codex-rs/codex-mcp/src/resource_client.rs#L1-L150)

## 动态工具返回值类型

本节描述动态工具调用在 app-server 中的返回值格式，以及响应解码、内容校验和降级策略。它不是 MCP 协议自身的类型，而是 app-server 在动态工具回调中对远端响应进行解码后再提交给 Core 协议使用的中间表示。

### 返回值联合类型

TypeScript 生成产物将动态工具响应表示为三种形式的联合：

- **内容项列表**：`DynamicToolCallResponse`，即 `{ contentItems: DynamicToolCallOutputContentItem[], success: boolean }`。
- **结构化内容**：`{ structuredContent: JsonValue, success: boolean }`。
- **错误形式**：`{ errorMessage: string, success: false }`。

当前 schema 声明 `DynamicToolResultFormat = "structuredContent"`，表示客户端可以声明接受结构化返回格式；但这并不改变 app-server 对远端返回值的解码路径，因为真正的解码发生在 Rust 端。

**章节来源**

- [codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts:1-10](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolCallResult.ts#L1-L10)
- [codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts:1-5](file://codex-rs/app-server-protocol/schema/typescript/v2/DynamicToolResultFormat.ts#L1-L5)
- [codex-rs/app-server-protocol/src/protocol/v2/item.rs:1825-1841](file://codex-rs/app-server-protocol/src/protocol/v2/item.rs#L1825-L1841)

### 核心结果枚举与转换

app-server 的 `decode_response` 把远端 JSON 值解码为 Core 协议的 `DynamicToolCallResult`，其内部枚举包含三种形态：

| 核心形态 | 语义 | 成功标志来源 |
| --- | --- | --- |
| `ContentItems(DynamicToolResponse)` | 文本、图片或音频等 `DynamicToolCallOutputContentItem` 列表 | `response.success` |
| `StructuredContent { structured_content, success }` | 客户端声明接受结构化 JSON 时可能出现的字段 | `success` |
| `Error { error_message }` | 无法反序列化或检测到非法内容时的错误形式 | 错误语义隐含 |

当 `success` 字段缺失时，Core 的 `success()` 方法对非 `ContentItems` 分支的行为取决于对应实现的匹配逻辑，而 `ContentItems` 分支明确要求 `success` 字段存在。

**章节来源**

- [codex-rs/app-server/src/dynamic_tools.rs:47-96](file://codex-rs/app-server/src/dynamic_tools.rs#L47-L96)
- [codex-rs/protocol/src/dynamic_tools.rs:58-85](file://codex-rs/protocol/src/dynamic_tools.rs#L58-L85)

### 响应解码与内容校验

`decode_response` 的判定过程可分为四步：

1. **预检测结构化字段**

   如果响应同时缺少 `structuredContent` 与 `errorMessage`，则 `structured` 为假；只要存在其一，即使后续反序列化失败，也会进入更明确的错误分支。

2. **按 `DynamicToolCallResult` 反序列化**

   - 反序列化为 `ContentItems` 时先做内容校验。
   - 其他合法形状直接进入 `Ok(response)` 分支，再通过 `into()` 转换为 Core 版本。

3. **远程图片与音频校验**

   - 若任一内容项是远程 `inputImage`，日志记录远程图片 URL 错误，并返回 `fallback_response(REMOTE_IMAGE_URL_ERROR)`。
   - 若任一内容项的 `audio_url` 不是 `data:` 开头的 inline data URL，日志记录无效音频 URL 错误，并返回 `fallback_response(INVALID_AUDIO_URL_ERROR)`。

4. **反序列化失败时的降级**

   - 如果响应曾出现 `structuredContent` 或 `errorMessage`，说明调用方期望结构化形式，则返回 `CoreDynamicToolCallResult::Error { error_message: "dynamic tool response was invalid" }`。
   - 否则返回 `fallback_response("dynamic tool response was invalid")`，即 `{ success: false, contentItems: [InputText] }`。

```mermaid
flowchart TD
    Value["远端响应"] --> HasFields{"是否包含<br/>structuredContent 或<br/>errorMessage"}
    HasFields -->|否| Deserialize["反序列化 DynamicToolCallResult"]
    HasFields -->|是| Deserialize
    Deserialize --> ContentItems{"是否为<br/>ContentItems"}
    ContentItems -->|包含远程图片| FallbackRemoteImage["fallback_response(远程图片错误)"]
    ContentItems -->|包含非 data URL 音频| FallbackAudio["fallback_response(音频URL错误)"]
    ContentItems -->|内容合法| ToCore["转为 CoreDynamicToolCallResult"]
    Deserialize --> ErrorBranch{"反序列化失败"}
    ErrorBranch -->|已检测结构化字段| CoreError["CoreDynamicToolCallResult::Error"]
    ErrorBranch -->|未检测结构化字段| FallbackFallback["fallback_response(输入文本错误)"]
```

**图表来源**

- [codex-rs/app-server/src/dynamic_tools.rs:47-108](file://codex-rs/app-server/src/dynamic_tools.rs#L47-L108)

### 两种降级路径的差异

`fallback_response` 的关键点是它不会假设客户端选择了结构化结果：

- **失败但无结构化预期**：返回 `ContentItems`，其中只有一个 `InputText` 错误消息，且 `success: false`。
- **失败但有结构化预期**：返回 `Error`，不再包含 `structuredContent` 字段，仅通过 `error_message` 表达失败原因。

也就是说，“既无 `structuredContent` 也无 `errorMessage` 或 JSON 反序列化失败时退化为带 `InputText` 文本和 `success=false` 的内容项列表”这一结论只在 **没有预检测到结构化或错误字段** 的情况下成立；一旦响应中包含 `structuredContent` 或 `errorMessage`，即使后续反序列化失败，也会退化为 `Error` 形式。

**章节来源**

- [codex-rs/app-server/src/dynamic_tools.rs:98-108](file://codex-rs/app-server/src/dynamic_tools.rs#L98-L108)
- [codex-rs/protocol/src/dynamic_tools.rs:58-79](file://codex-rs/protocol/src/dynamic_tools.rs#L58-L79)

### 非结构化内容项的数据形态

`DynamicToolCallOutputContentItem` 支持三类内容：

| 内容项 | 字段 | 验证规则 |
| --- | --- | --- |
| `InputText` | `text: string` | 可直接作为错误降级消息使用 |
| `InputImage` | `image_url: string` | 不能为远程 HTTP/HTTPS URL |
| `InputAudio` | `audio_url: string` | 必须以 `data:` 开头，形成 inline data URL |

该枚举在 app-server protocol 层和 Core protocol 层都有定义，并通过 `From` 实现相互转换。

**章节来源**

- [codex-rs/app-server-protocol/src/protocol/v2/item.rs:1825-1854](file://codex-rs/app-server-protocol/src/protocol/v2/item.rs#L1825-L1854)
- [codex-rs/protocol/src/dynamic_tools.rs:94-101](file://codex-rs/protocol/src/dynamic_tools.rs#L94-L101)

### 单个评分输入的 well-being 评估

`PromptWellbeingResult` 表示某个待评分输入项目的 well-being 评估结果，由 app-server protocol 的 v2 TypeScript schema 和 Core protocol display 模块共同导出：

- **TypeScript 生成形态**：`{ inputItemId: string, scores: Record<string, number>, labels: Array<string> }`。
- **Rust 核心形态**：`PromptWellbeingResult { input_item_id, scores, labels }`，其中 `scores` 是从 `BTreeMap<String, serde_json::Number>` 生成的数值映射，JSON schema 暴露为数字。
- **传播位置**：Core 的 `AgentMessageModeration.prompt_wellbeing_results` 和 v2 的 `AgentMessageModeration` 都将 `promptWellbeingResults` 作为可选数组携带。
- **典型用途**：每个对象只对应一个 `inputItem`，`labels` 是可消费的分类标签，`scores` 提供各评分维度的数值结果。

它不属于 `DynamicToolCallResult` 的返回值体，而是随代理消息审核信息返回给客户端的历史与实时消息形态的一部分。

**章节来源**

- [codex-rs/app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts:1-8](file://codex-rs/app-server-protocol/schema/typescript/v2/PromptWellbeingResult.ts#L1-L8)
- [codex-rs/protocol/src/items/display.rs:125-137](file://codex-rs/protocol/src/items/display.rs#L125-L137)
- [codex-rs/protocol/src/items.rs:158-173](file://codex-rs/protocol/src/items.rs#L158-L173)
- [codex-rs/app-server-protocol/src/protocol/v2/item.rs:41-41](file://codex-rs/app-server-protocol/src/protocol/v2/item.rs#L41-L41)
- [codex-rs/app-server-protocol/src/protocol/v2/item.rs:160-163](file://codex-rs/app-server-protocol/src/protocol/v2/item.rs#L160-L163)

### 调用者如何判断成功与否

对于 `ContentItems` 或 `StructuredContent`，应读取 `success` 字段；对于 `Error`，应以错误分支接收，不应将其当作 `success` 为真的正常结果。若客户端只能看到非解构后的 JSON，那么：

- 优先检查是否存在 `errorMessage`。
- 其次检查是否存在 `structuredContent`。
- 最后退化为 `contentItems[0].type === "inputText"` 且 `success === false` 的错误形式。

**章节来源**

- [codex-rs/app-server/src/dynamic_tools.rs:47-96](file://codex-rs/app-server/src/dynamic_tools.rs#L47-L96)
- [codex-rs/protocol/src/dynamic_tools.rs:68-85](file://codex-rs/protocol/src/dynamic_tools.rs#L68-L85)

## MCP 协议与 app-server v2 扩展

本节补充与 MCP 工具执行和线程通信相关的 app-server v2 协议扩展。它们并非 MCP 工具自身的方法，但会影响客户端如何解析错误、如何处理搜索结果的通知流，以及如何理解账户状态变更。

### 生物策略错误 bioPolicy

在 Core 层产生的生物策略拦截会通过 `CoreCodexErrorInfo::BioPolicy` 映射到 v2 协议中的 `CodexErrorInfo::BioPolicy` 枚举成员。这意味着客户端不再只看到通用的 “other” 或其他模糊错误类型，而是可以依据明确的驼峰错误码区分生物策略拦截。该行为在 v2 协议单元测试中有断言，确认 `CoreCodexErrorInfo::BioPolicy` 对应 `json!("bioPolicy")`。

- **触发条件**

  Core 安全策略检测到违反生物策略的请求。

- **对外表现**

  `CodexErrorInfo::BioPolicy` 在序列化中使用驼峰值 `"bioPolicy"`。

- **客户端含义**

  可在前端或 SDK 中以 `bio_policy = "bioPolicy"` 的形式识别并展示特定交互提示。

```mermaid
flowchart TD
    Core["Core 层 BioPolicy 拦截"] --> Mapper["v2 错误映射"]
    Mapper --> CodexError["CodexErrorInfo::BioPolicy"]
    CodexError --> Client["客户端按 bioPolicy 分支处理"]
```

**图表来源**

- [codex-rs/app-server-protocol/src/protocol/v2/shared.rs:92-182](file://codex-rs/app-server-protocol/src/protocol/v2/shared.rs#L92-L182)
- [codex-rs/app-server-protocol/src/protocol/v2/tests.rs:5038](file://codex-rs/app-server-protocol/src/protocol/v2/tests.rs#L5038)
- [sdk/python/generated/v2_all.py:584](file://sdk/python/src/openai_codex/generated/v2_all.py#L584)

**章节来源**

- [codex-rs/app-server-protocol/src/protocol/v2/shared.rs:92-182](file://codex-rs/app-server-protocol/src/protocol/v2/shared.rs#L92-L182)
- [sdk/python/generated/notification_registry.py:1-300](file://sdk/python/src/openai_codex/generated/notification_registry.py#L1-L300)

### 线程搜索流式请求 thread/search/stream 与部分通知 thread/search/partial

协议新增了实验性的流式线程搜索能力：`thread/search/stream` 是一个尽力而行的分片搜索结果通知通道，其最终响应是权威结果；`thread/search/partial` 是在正式页面之前发送的部分匹配批次。同时新增 `thread/search/stream/cancel` 用于在同一连接上取消流式搜索。

- **请求语义**

  `thread/search/stream` 使用与 `thread/search` 相同的 `ThreadSearchParams`，并限定 `search_term` 的最大长度：截去空白字符后最多 65536 个 UTF-8 字节。该请求标记为 `manual_payload_conversion`，表明其负载不会完全自动序列化为标准响应格式。取消请求使用 `thread/search/stream/cancel`，并以同一连接上的 `requestId` 匹配正在执行的流。

- **部分通知语义**

  `ThreadSearchPartialNotification` 携带当前连接的 `requestId` 与一批 `ThreadSearchResult`。它是“尽力而为”的发现通知：行唯一、按发现顺序到达，但在负载较重时可能丢包，也可能不在最终排序页中。最终响应或错误出现后，不再发送后续 partial；客户端应以后者覆盖临时匹配项。

- **终止与取消语义**

  `thread/search/cancel` 仅影响同步 `thread/search`；`thread/search/stream/cancel` 仅影响 `thread/search/stream`。取消幂等：取消响应确认后，中断的搜索会以错误完成，先停止并回收子进程。如果完成与取消竞争，原有搜索仍可能成功；已完成搜索不受取消影响。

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

- [codex-rs/app-server-protocol/src/protocol/common.rs:893-910](file://codex-rs/app-server-protocol/src/protocol/common.rs#L893-L910)
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:1601-1740](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L1601-L1740)
- [codex-rs/app-server-protocol/schema/json/v2/ThreadSearchPartialNotification.json:1-30](file://codex-rs/app-server-protocol/schema/json/v2/ThreadSearchPartialNotification.json#L1-L30)

**章节来源**

- [codex-rs/app-server-protocol/src/protocol/common.rs:893-910](file://codex-rs/app-server-protocol/src/protocol/common.rs#L893-L910)
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:1601-1740](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L1601-L1740)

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

  `providerId`：配置的默认模型提供方 ID。

- **适用场景**

  为新线程设置默认提供方；在未指定 scoped model list 时使用该提供方作为默认项。

```mermaid
flowchart TD
    Params["ModelProviderDefaultSetParams{providerId}"] --> Default["设置默认模型提供方"]
    Default --> NewThreads["新线程使用 providerId"]
    Default --> UnscopedLists["未作用域模型列表使用 providerId"]
```

**图表来源**

- [codex-rs/app-server-protocol/schema/json/v2/ModelProviderDefaultSetParams.json:1-14](file://codex-rs/app-server-protocol/schema/json/v2/ModelProviderDefaultSetParams.json#L1-L14)

**章节来源**

- [codex-rs/app-server-protocol/schema/json/v2/ModelProviderDefaultSetParams.json:1-14](file://codex-rs/app-server-protocol/schema/json/v2/ModelProviderDefaultSetParams.json#L1-L14)

## 工具开发指南

### 接口与元数据约定

- **工具元数据**

  使用 `ToolInfo` 表达服务器名、并行能力、模型可见名称、命名空间、原始 MCP 工具定义、连接器信息等。模型可见名称经过清洗、去重与哈希后缀，确保唯一且不超过 API 长度限制。

- **可见性控制**

  工具可通过 `ui.visibility` 字段声明是否对模型可见；未声明则默认可见。

- **文件名参数**

  Codex Apps 工具支持 `openai/fileParams` 可选字段，用于描述每个文件输入参数的额外元数据。

**章节来源**

- [codex-rs/codex-mcp/src/tools.rs:1-200](file://codex-rs/codex-mcp/src/tools.rs#L1-L200)
- [codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs:1-120](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L1-L120)

### 动态工具返回值设计约定

编写动态工具时，应遵循 app-server 解码路径所接受的响应形式：

| 目标行为 | 推荐响应 |
| --- | --- |
| 返回结构化数据 | `{ structuredContent: ..., success: true }` |
| 返回结构化数据但失败 | `{ structuredContent: ..., success: false }` |
| 只返回普通错误 | `{ errorMessage: string, success: false }` |
| 使用内容项列表 | `{ contentItems: [...], success: bool }` |
| 降级为明文错误 | 由 app-server 返回 `InputText` 内容项与 `success: false` |

如果客户端声明 `DynamicToolResultFormat = "structuredContent"`，但远端返回了无法解析为任意已知分支的值，解码路径会回到 `Error { error_message }` 而非隐藏错误。因此，工具实现应避免返回既不符合结构化内容、也不符合错误表单、又不符合内容项表单的畸形 JSON。

此外，工具不要向 `InputImage` 返回远程 URL，也不要向 `InputAudio` 返回非 `data:` 前缀的地址，否则会触发独立错误降级路径。

**章节来源**

- [codex-rs/app-server/src/dynamic_tools.rs:47-108](file://codex-rs/app-server/src/dynamic_tools.rs#L47-L108)
- [codex-rs/protocol/src/dynamic_tools.rs:68-101](file://codex-rs/protocol/src/dynamic_tools.rs#L68-L101)

### 错误处理最佳实践

- **认证失败**

  明确区分 OAuth、Bearer Token、EMA 认证失败，并在提示中给出恢复步骤。

- **超时与取消**

  调用应尊重服务端配置的超时，并在请求侧设置更严格的截止时间；共享租赁取消时立即失败，避免悬挂任务。

- **目录变更**

  如果工具调用需要强一致性，应在准备阶段捕获目录快照并在执行前校验。

- **生物策略拦截**

  客户端收到 `bioPolicy` 错误时应将其视为可分类的安全策略错误，而不是通用 unknown 错误。

**章节来源**

- [codex-rs/codex-mcp/src/connection_manager/startup.rs:1-143](file://codex-rs/codex-mcp/src/connection_manager/startup.rs#L1-L143)
- [codex-rs/codex-mcp/src/rmcp_client/managed_client.rs:80-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L80-L184)
- [codex-rs/codex-mcp/src/binding.rs:201-450](file://codex-rs/codex-mcp/src/binding.rs#L201-L450)
- [codex-rs/app-server-protocol/src/protocol/v2/shared.rs:92-182](file://codex-rs/app-server-protocol/src/protocol/v2/shared.rs#L92-L182)

### 性能优化建议

- **减少工具列表频率**

  利用通知驱动的目录刷新，仅在服务器通知变更时重新拉取。

- **复用连接与缓存**

  使用共享连接并在同一会话内复用；对于 Codex Apps 工具，优先使用启动期快照。

- **限制输出大小**

  可为特定工具配置 `output_token_limit`，限制单次调用的输出预算。

- **避免不必要的全量扫描**

  使用 `list_all_tools` 与过滤器结合，只收集模型可见工具。

**章节来源**

- [codex-rs/codex-mcp/src/connection_manager.rs:201-568](file://codex-rs/codex-mcp/src/connection_manager.rs#L201-L568)
- [codex-rs/codex-mcp/src/rmcp_client/managed_client.rs:1-184](file://codex-rs/codex-mcp/src/rmcp_client/managed_client.rs#L1-L184)
- [codex-rs/codex-mcp/src/binding.rs:201-350](file://codex-rs/codex-mcp/src/binding.rs#L201-L350)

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

### 动态工具的调试入口

- **观察 on_call_response 入口**

  `on_call_response` 先等待远端 `ClientRequestResult`，再将结果交给 `decode_response`；请求失败或 receive 结束时，会使用统一失败的降级消息。

- **检查反序列化失败原因**

  若日志出现 `failed to deserialize DynamicToolCallResult`，应确认响应确实满足 `DynamicToolCallResponse | { structuredContent } | { errorMessage }` 三者之一。

- **检查图片和音频校验**

  若日志出现远程图片 URL 错误或无效音频 URL 错误，应改为 inline data URL 或返回结构化内容。

- **区分两条 fallback 路径**

  查看响应是否含有 `structuredContent` 或 `errorMessage`，从而判断最终落在 `CoreDynamicToolCallResult::Error` 还是 `ContentItems` 降级路径。

**章节来源**

- [codex-rs/app-server/src/dynamic_tools.rs:22-44](file://codex-rs/app-server/src/dynamic_tools.rs#L22-L44)
- [codex-rs/app-server/src/dynamic_tools.rs:47-108](file://codex-rs/app-server/src/dynamic_tools.rs#L47-L108)

### 调试技巧

- **查看启动就绪状态**

  通过连接集合记录每个服务器的启动阶段、是否缓存可用、是否为必需服务器。

- **检查沙箱策略与启动器**

  确认 MCP 服务端是否声明 `codex/sandbox-state` 能力；检查 `_meta` 中是否注入策略与 launcher。

- **定位认证问题**

  根据错误提示判断是否需要 GitHub Personal Access Token、企业登录或本地登录命令。

- **追踪目录刷新**

  观察工具列表时长指标与通知刷新日志，识别缓慢或失败的目录拉取。

- **观察线程搜索流**

  验证 `thread/search/partial` 是否在最终响应前出现，并最终用权威响应覆盖临时结果；确认 `thread/search/stream/cancel` 只在对应连接上取消同名 `requestId` 的流式搜索。

**章节来源**

- [codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs:1-120](file://codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L1-L120)
- [codex-rs/codex-mcp/src/sandbox_metadata.rs:1-82](file://codex-rs/codex-mcp/src/sandbox_metadata.rs#L1-L82)
- [codex-rs/codex-mcp/src/connection_manager/startup.rs:1-143](file://codex-rs/codex-mcp/src/connection_manager/startup.rs#L1-L143)
- [codex-rs/app-server-protocol/src/protocol/v2/thread.rs:1601-1740](file://codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L1601-L1740)

## 结论

Codex 的 MCP 工具执行体系以“运行时—连接集合—客户端—绑定—工具目录”为主线，提供了安全的权限隔离、灵活的认证协商、稳定的目录缓存与可靠的错误恢复。

动态工具返回值的处理则由 `decode_response` 统一收敛：它首先检测远端响应是否包含结构化或错误字段，再按内容项、结构化内容和错误分支处理，并对远程图片与非 data URL 音频做专门校验；只有在既没有结构化预期、又无法成功解码时才退化为带 `InputText` 的失败内容项。`PromptWellbeingResult` 则作为独立评分条目出现在代理消息审核信息中，不参与 `DynamicToolCallResult` 的返回值联合体。

结合 app-server v2 协议扩展后，生物策略错误可通过明确的 `bioPolicy` 错误码区分，线程搜索可提供部分匹配的增量通知并在最终响应中收敛，账户更新也可携带更丰富的路由就绪信号。对开发者而言，理解工具元数据、权限来源、沙箱策略、目录规范化、动态工具返回值降级语义与协议错误语义，是实现稳定 MCP 集成与扩展的关键。配合官方一致性测试与生产回归基线，可在保证协议合规的同时持续改进稳定性与性能。