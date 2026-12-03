# 受管网关 OAuth 发现与客户端标识校验

<cite>
**本文引用的文件**   
- [discovery.rs](file://codex-rs/cloud-config/src/discovery.rs)
- [discovery_tests.rs](file://codex-rs/cloud-config/src/discovery_tests.rs)
- [config_server.rs](file://codex-rs/cloud-config/src/config_server.rs)
- [service.rs](file://codex-rs/cloud-config/src/service.rs)
- [bundle_loader.rs](file://codex-rs/cloud-config/src/bundle_loader.rs)
- [config_server.rs](file://codex-rs/config/src/config_server.rs)
- [Unix Domain Socket 通信.md](file://docs/skills/codex-dev/references/repowiki/zh/content/架构总览/通信协议/Unix Domain Socket 通信.md)
</cite>

## 目录
1. [背景与范围](#背景与范围)
2. [配置模型](#配置模型)
3. [OAuth 发现决策流程](#oauth-发现决策流程)
4. [客户端标识强制校验](#客户端标识强制校验)
5. [发现元数据可用性与错误语义](#发现元数据可用性与错误语义)
6. [设备授权端点与端到端路径保护](#设备授权端点与端到端路径保护)
7. [与服务生命周期和匿名访问的关系](#与服务生命周期和匿名访问的关系)
8. [配置与排查参考](#配置与排查参考)
9. [结论](#结论)

## 背景与范围

Codex 的受管网关（Config Server）允许组织通过外部配置服务器下发工作区管理策略。该服务可以选择使用显式 OAuth 参数，也可以让配置服务器在 OAuth 授权服务元数据中发布 `authorization_endpoint`、`token_endpoint` 以及可选的设备授权端点。

当前实现把两类职责集中在云配置模块的解析链路中：

| 职责 | 主要实现位置 |
|---|---:|
| 将 `ConfigServer` 解析为可复用的 `ConfigServerResolution` | [resolve_config_server](file://codex-rs/cloud-config/src/discovery.rs#L22-L54) |
| 根据 `ConfigServerOAuth::Explicit` 或 `ConfigServerOAuth::Discover` 生成 `OAuthSessionConfig` | [resolve_oauth](file://codex-rs/cloud-config/src/discovery.rs#L56-L109) |
| OAuth 配置类型定义及静态验证 | [ConfigServerOAuth、OAuthDiscoveryOverrides、validated_base_url](file://codex-rs/config/src/config_server.rs#L9-L29) |
| 设备代码登录失败时的提示 | [bundle_loader.rs](file://codex-rs/cloud-config/src/bundle_loader.rs#L76-L88) |
| 启动与缓存的生命周期控制 | [CloudConfigBundleService](file://codex-rs/cloud-config/src/service.rs#L34-L130) |
| 测试约束与预期错误文本 | [discovery_tests.rs](file://codex-rs/cloud-config/src/discovery_tests.rs#L34-L119) |

需要特别说明的是：本节的“受管网关”特指通过 `ConfigServer` 提供的托管配置后端，而不是命令行工具进程内部用于本地 IPC 的 Unix Domain Socket；后者属于独立的 UDS 通信机制，见“[W028 Unix Domain Socket 通信](file://docs/skills/codex-dev/references/repowiki/zh/content/架构总览/通信协议/Unix Domain Socket 通信.md)”。两者都使用安全绑定原则，但错误来源与定位方式完全不同。

## 配置模型

### 两种 OAuth 表达方式

`ConfigServer.oauth` 采用不带标签枚举，要求配置者只能选择其中一种语义：

| 选项 | 含义 | 运行时影响 |
|---|---|---|
| `explicit_oauth` / `ConfigServerOAuth::Explicit` | 同时提供 `authorization_url`、`token_url`、`client_id` | 不发起远程 OAuth 发现请求 |
| `discover` / `ConfigServerOAuth::Discover` | 通过元数据获取授权端点和令牌端点 | 调用 RMCP 中的 OAuth 授权服务发现 API |

这两种选项还共享一组可选覆盖字段：

| 字段 | 用途 |
|---|---:|
| `client_id` | 由发现流程强制要求 |
| `scopes` | 叠加或替换发现的授权范围 |
| `resource` | 向令牌服务器声明资源主体 |
| `redirect_port` | 必须非零 |
| `device_authorization_url` | 覆盖从 `metadata.additional_fields` 读取的设备授权端点 |

**章节来源**
- [ConfigServerOAuth 与 OAuthDiscoveryOverrides 定义](file://codex-rs/config/src/config_server.rs#L9-L29)
- [ConfigServerOAuth::Explicit 未触发发现](file://codex-rs/cloud-config/src/discovery.rs#L57-L60)

### 基础 URL 与 HTTPS 白名单

`ConfigServer` 会先对 `base_url` 执行 HTTPS 与查询参数检查，然后再进入 OAuth 处理。这使发现过程始终建立在与受管网关一致的出站代理策略上，并避免把 `?foo=bar` 等边界形式混入授权会话构造中。

**章节来源**
- [Base URL 与 HTTPS 校验](file://codex-rs/config/src/config_server.rs#L82-L99)
- [Resolved base URL 再校验](file://codex-rs/cloud-config/src/discovery.rs#L24-L32)

## OAuth 发现决策流程

```mermaid
flowchart TD
    Start(["接收 ConfigServer"]) --> ValidateUrl["校验 base_url"]
    ValidateUrl --> BaseOk{"基础 URL 有效？"}
    BaseOk -->|否| UrlError["返回 I/O 错误"]
    BaseOk -->|是| ChooseAuth["判断 oauth 配置"]
    ChooseAuth --> Explicit["显式 authorization_url<br/>与 token_url"]
    ChooseAuth --> Discover["Discover 模式或无 oauth"]
    Explicit --> ReturnExplicit["直接返回 OAuthSessionConfig"]
    Discover --> CallMetadata["超时 5 秒调用发现元数据"]
    CallMetadata --> MetadataOk{"获得元数据？"}
    MetadataOk -->|否| NoMetaCheck{"是否提供了 discover 覆盖项？"}
    NoMetaCheck -->|是| MetaRequiredError["报错：需发布 metadata<br/>或设置 authorization_url/token_url"]
    NoMetaCheck -->|否| AnonymousAllowed["允许作为匿名配置回退"]
    MetadataOk --> RequireClientId["强制要求 client_id"]
    RequireClientId --> ClientIdProvided{"已提供？"}
    ClientIdProvided -->|否| ClientIdError["报错：gateway.auth.client_id<br/>或 config_server.oauth.client_id"]
    ClientIdProvided -->|是| ResolveDevice["合并设备授权端点"]
    ResolveDevice --> DeviceValid{"格式合法？"}
    DeviceValid -->|否| DeviceError["报错：设备端点无效"]
    DeviceValid --> BuildSession["构建 OAuthSessionConfig"]
    Explicit --> Done(["返回 ConfigServerResolution"])
    BuildSession --> Done
    AnonymousAllowed --> Done
```

图表来源
- [resolve_config_server 主流程](file://codex-rs/cloud-config/src/discovery.rs#L22-L54)
- [resolve_oauth 分支逻辑](file://codex-rs/cloud-config/src/discovery.rs#L56-L109)

关键行为如下：

1. **显式优先。** 若配置了 `ConfigServerOAuth::Explicit`，则不再发起任何元数据请求。
2. **发现结果只存在于内存。** 每次 `resolve_config_server` 收到新的 `ConfigServer`、出站代理策略或系统代理回退策略时，都会重新评估；否则返回已解析对象以避免重复网络往返。
3. **发现超时固定为 5 秒。** 超过 `DISCOVERY_TIMEOUT` 会返回 `io::ErrorKind::TimedOut`。
4. **网络策略区分普通出站与本地引导。** 发现请求经过 `RouteAwareHttpClient`，其出站策略应服从当前工作区的网络策略；但若被拒绝，测试确保没有发出请求。
5. **成功解析后写入 `ConfigServerResolution`。** 上游 `ConfigServerSource` 与 bundle loader 以该结果为身份依据。

**章节来源**
- [发现超时与错误包装](file://codex-rs/cloud-config/src/discovery.rs#L16-L18)
- [重试判定与缓存比较](file://codex-rs/cloud-config/src/discovery.rs#L28-L40)
- [解析为 ConfigServerResolution](file://codex-rs/cloud-config/src/discovery.rs#L42-L54)
- [测试：严格限制企业侧发现时长](file://codex-rs/cloud-config/src/discovery_tests.rs#L168-L189)
- [测试：遵循本地网络策略且不需要已拉取策略](file://codex-rs/cloud-config/src/discovery_tests.rs#L193-L230)

## 客户端标识强制校验

### 为什么需要强制 client_id

当配置处于“发现模式”或“无显式 OAuth 配置”时，服务端无法从配置层自动确认哪个工作区应用向授权服务器证明自身身份。因此实现要求下游在构建 OAuth 会话前提供 `client_id`。

如果缺失，解析函数立即返回 `io::ErrorKind::InvalidInput`，错误文本明确引用两个实际配置入口：

- `gateway.auth.client_id`
- `config_server.oauth.client_id`

这条错误消息不是通用描述，而是运维人员定位 TOML 层级时的直接线索。

**章节来源**
- [强制 client_id 的错误](file://codex-rs/cloud-config/src/discovery.rs#L83-L87)
- [显式与发现模式均复用同一 client_id 来源](file://codex-rs/config/src/config_server.rs#L95-L116)

### 不同配置路径的行为差异

| 配置状态 | 是否需要 metadata | 缺少 `client_id` 的结果 |
|---|---|---|
| 显式 `authorization_url` + `token_url` + `client_id` | 否 | 不走 discovery 分支，不会抛出 `client_id` 缺失错误 |
| `ConfigServerOAuth::Discover`，但不带 `client_id` | 是 | 先拿到 metadata；随后仍报缺少 `client_id` |
| 未配置 `oauth` | 条件性 | 若 metadata 不可用则静默回退到匿名；若 metadata 可用但仍缺 `client_id`，则返回 `InvalidInput` |
| 设置了除 `client_id` 外的覆盖项 | 是 | metadata 不可用时直接报错，不允许静默降级 |

最后一项非常重要：**只要存在 discover 覆盖配置，就不会把“找不到 metadata”视为正常工作态**。这一点在 `discovers_endpoints_and_uses_configured_scopes` 测试中被显式断言。

**章节来源**
- [未提供 OAuth 时可选择匿名](file://codex-rs/cloud-config/src/discovery.rs#L74-L81)
- [仅携带 scopes 仍然需要 client_id](file://codex-rs/cloud-config/src/discovery_tests.rs#L106-L132)
- [覆盖项导致 metadata 不可用时必须报错](file://codex-rs/cloud-config/src/discovery_tests.rs#L95-L105)

## 发现元数据可用性与错误语义

当前代码并不要求在 `authorization_url` 和 `token_url` 之外强制提供二者：

- `ConfigServerOAuth::Discover` 会取得 metadata 中的 `authorization_endpoint` 与 `token_endpoint`；
- 最终生成的 `OAuthSessionConfig` 同时填充这两个字段；
- 因此即使配置中没有显式写 `authorization_url`/`token_url`，也不会由这段 discovery 代码产生缺失错误。

真正被禁止的情形是：

1. **覆盖配置声明了 discover，但远端不提供授权服务元数据。**
2. **`device_authorization_endpoint` 出现在 metadata 中，却不是一个合法的 `String`。**

第二种情况会产生“OAuth discovery device endpoint is invalid”，而不会误吞非法设备端点。测试覆盖了数组形或其他异常序列化的情形，并确保返回值不会被当作可设备登录的配置。

另外，当 metadata 完全不可达且未设置 discover 覆盖项时，`resolve_oauth` 返回 `Ok(None)`。此时上层仍可把受管网关当作匿名服务使用。这是向后兼容语义，但也意味着不能靠此处错误推断“企业策略一定开启”；若期望企业配置生效，应补充 `client_id`。

**章节来源**
- [从 metadata 提取授权端点和令牌端点](file://codex-rs/cloud-config/src/discovery.rs#L100-L103)
- [设备端点非法错误](file://codex-rs/cloud-config/src/discovery.rs#L91-L97)
- [无覆盖项时的匿名回退](file://codex-rs/cloud-config/src/discovery.rs#L74-L81)
- [设备端点反序列化错误](file://codex-rs/cloud-config/src/discovery_tests.rs#L140-L165)

## 设备授权端点与端到端路径保护

设备登录路径还需要额外一步保护：如果调用方请求设备代码登录，而 `OAuthSessionConfig` 缺少 `device_authorization_url`，则 `bundle_loader` 会主动拒绝，并提示应配置 `config_server.oauth.device_authorization_url`。

这一设计把三层检查分开：

| 阶段 | 负责模块 | 检查目标 |
|---|---|---|
| 发现阶段 | [discovery.rs](file://codex-rs/cloud-config/src/discovery.rs) | 元数据可用性、`client_id`、设备端点 JSON 合法性 |
| 配置验证阶段 | [config_server.rs](file://codex-rs/config/src/config_server.rs) | HTTPS、非空 `client_id`、非零 `redirect_port` |
| 登录入口阶段 | [bundle_loader.rs](file://codex-rs/cloud-config/src/bundle_loader.rs) | 设备代码登录前再次确认端点存在 |

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Loader as "managed_config_bundle_loader_for_service"
    participant Discovery as "resolve_oauth"
    participant Metadata as "授权服务发现"
    participant Login as "bundle_loader 设备登录入口"
    participant Idp as "设备授权服务器"

    Caller->>Loader : "需要受管网关策略"
    Loader->>Discovery : "解析 ConfigServerOAuth"
    alt 发现模式
        Discovery->>Metadata : "获取授权服务元数据"
        Metadata-->>Discovery : "授权端点、令牌端点、设备端点"
        Discovery->>Caller : "错误或 OAuthSessionConfig"
    else 显式 OAuth
        Discovery-->>Caller : "直接使用配置"
    end
    Caller->>Login : "请求设备代码登录"
    Login->>Login : "校验 device_authorization_url"
    Login->>Idp : "创建设备授权会话"
    Idp-->>Caller : "用户完成授权后返回令牌"
```

图表来源
- [设备登录入口校验](file://codex-rs/cloud-config/src/bundle_loader.rs#L76-L88)
- [设备端点来自配置或 metadata](file://codex-rs/cloud-config/src/discovery.rs#L89-L98)

**章节来源**
- [设备登录失败信息](file://codex-rs/cloud-config/src/bundle_loader.rs#L76-L88)
- [设备端点优先级与反序列化校验](file://codex-rs/cloud-config/src/discovery.rs#L89-L97)
- [保留显式 client_id 与可选设备端点的用例](file://codex-rs/cloud-config/src/discovery_tests.rs#L41-L83)

## 与服务生命周期和匿名访问的关系

`resolve_config_server` 的结果是 `ConfigServerResolution`，它缓存了：

- 原始 `configured` 配置；
- 已解析 `resolved` 配置；
- 出站代理策略；
- 是否允许系统代理回退。

`create_config_server_service` 把该解析结果传给 bundle 加载链，并在首次失败后使用一次性延迟重建。这意味着：

- 初始化失败的第一次读取会暴露错误；
- 后续读操作可以重试元数据发现；
- 成功加载后会保留刷新 worker，避免每次都重新发现。

对于 Git 等不应打开操作系统密钥环的场景，还提供 `anonymous_config_server_bundle_loader`：如果受管网关要求保护登录，则拒绝匿名策略检查，从而防止 Git 间接走需要交互式凭据的发现与登录链路。

```mermaid
flowchart LR
    Input["ConfigServer"] --> Resolve["resolve_config_server"]
    Resolve --> Resolution["ConfigServerResolution"]
    Resolution --> Service["config_server_service"]
    Service --> Bundle["CloudConfigBundleService"]
    Bundle --> Cache["磁盘与内存缓存"]
    Bundle --> Backend["受管网关后端"]
    Failure["首次失败"] --> Retry["惰性重试加载器"]
    Bundle --> Retry
```

图表来源
- [bundle loader 初始化和失败恢复](file://codex-rs/cloud-config/src/config_server.rs#L20-L68)
- [匿名场景下拒绝保护登录](file://codex-rs/cloud-config/src/config_server.rs#L104-L135)
- [服务生命周期常量](file://codex-rs/cloud-config/src/service.rs#L24-L33)

**章节来源**
- [Lazy failure loader](file://codex-rs/cloud-config/src/config_server.rs#L136-L200)
- [Anonymous 受管网关禁止 OAuth](file://codex-rs/cloud-config/src/config_server.rs#L104-L135)
- [启动超时、指标与缓存快照](file://codex-rs/cloud-config/src/service.rs#L34-L130)

## 配置与排查参考

### 典型错误及其定位顺序

| 错误现象 | 可能原因 | 下一步排查 |
|---|---|---|
| `InvalidInput`：`OAuth discovery requires a client ID` | 使用了 discover 或无 oauth，但未提供 `client_id` | 检查 `gateway.auth.client_id` 与 `config_server.oauth.client_id` |
| `OAuth metadata unavailable; publish discovery metadata or set authorization_url and token_url` | 设置了 discover 覆盖项，但没有可用的授权服务元数据 | 检查配置服务器的 `.well-known/oauth-authorization-server` 响应，或改用显式两端点 |
| `OAuth discovery timed out` | 授权服务元数据请求超过 5 秒 | 检查 DNS、代理规则、出站网络策略、跨域证书 |
| `OAuth discovery device endpoint is invalid` | metadata 中的 `device_authorization_endpoint` 不是字符串 | 修正授权服务元数据结构 |
| 设备代码登录失败 | `device_authorization_url` 未被发现或显式配置 | 查看 bundle_loader 提示的 `config_server.oauth.device_authorization_url` |
| Git 策略检查失败：“Git cannot verify Codex workspace policy using a protected login” | 受管网关启用了 OAuth | 改用匿名配置或先完成工作区登录 |

### 建议的最小配置

- 至少提供 `config_server.base_url`。
- 要么提供显式的 `authorization_url`、`token_url` 和 `client_id`。
- 要么通过 discover 获取端点，同时在 `gateway.auth` 或 `config_server.oauth` 中提供 `client_id`。
- 需要设备代码登录时，确保发现元数据包含合法 `device_authorization_endpoint`，或在 `config_server.oauth` 中显式覆盖。
- `redirect_port` 必须是非零值，且相关 URL 必须是 HTTPS。

**章节来源**
- [client_id 与覆盖项组合测试](file://codex-rs/cloud-config/src/discovery_tests.rs#L84-L132)
- [设备端点非法测试](file://codex-rs/cloud-config/src/discovery_tests.rs#L140-L165)
- [显式 OAuth 不经发现](file://codex-rs/cloud-config/src/discovery_tests.rs#L191-L220)

## 结论

这套实现的当前契约可以概括为以下几点：

1. 显式 `authorization_url` 与 `token_url` 总是优先且不触发发现。
2. 一旦配置声明使用 discover 覆盖项，就不得静默降级到匿名；metadata 不可用时应直接报错。
3. 在任何依赖 OAuth 的发现路径上，`client_id` 都是必填项，错误信息同时指向网关与配置服务器的命名位置。
4. 设备授权端点既可由授权服务元数据提供，也可由配置覆盖；非法类型会被拒绝而非忽略。
5. 成功解析结果通过 `ConfigServerResolution` 复用，避免频繁重新发现，并在失败后进行惰性重试。
6. 这些行为位于云配置服务发现链路中，与 W028 描述的 Unix Domain Socket 本地进程间通信相互独立，不应互相混淆。