# Statsig 引导服务初始化

<cite>
**本文引用的文件**
- [statsig.rs](file://codex-rs/backend-client/src/client/statsig.rs)
- [client.rs](file://codex-rs/backend-client/src/client.rs)
- [lib.rs](file://codex-rs/backend-client/src/lib.rs)
</cite>

## 目录

1. [引言](#引言)
2. [代码位置与公开范围](#代码位置与公开范围)
3. [上下文数据模型](#上下文数据模型)
4. [请求端点与路径分发机制](#请求端点与路径分发机制)
5. [认证与安全边界](#认证与安全边界)
6. [超时与错误处理](#超时与错误处理)
7. [响应数据结构](#响应数据结构)
8. [调用时序](#调用时序)
9. [依赖关系分析](#依赖关系分析)
10. [与后端交互的安全职责划分](#与后端交互的安全职责划分)
11. [排查指南](#排查指南)
12. [结论](#结论)

## 引言

Statsig 引导是 Codex 后端客户端的一个安全相关扩展。它的目标是：利用已建立的 Codex 后端身份，向服务端发起一次非交互式引导请求，由服务端将本地上报的设备与环境目标值，与已认证的账户、用户身份信息合并后计算 Statsig 载荷。调用方并不持有账号或用户的完整隐私字段，因此该能力适合归类为“基于已有认证身份的有限服务器端扩展”。

本节不直接分析具体实现源码；详细行为见后续章节。

[本节不引用具体源代码文件]

## 代码位置与公开范围

Statsig 引导逻辑位于 `codex-rs/backend-client` 子模块中：

| 层级 | 作用 |
|---:|---|
| `client/statsig.rs` | 定义引导上下文结构、引导响应结构，以及 `Client::statsig_bootstrap` |
| `client.rs` | 定义 `PathStyle` 分发枚举，供引导接口按基础地址选择端点前缀 |
| `lib.rs` | 向上层重新导出 `StatsigBootstrapContext` |

```mermaid
graph TB
    Caller["上层业务调用方"]
    Lib["backend-client 对外 API<br/>lib.rs"]
    Client["后端 HTTP 客户端"]
    PathStyle["路径风格枚举"]
    Endpoint["Statsig 服务端引导接口"]
    Payload["Statsig 决策载荷"]

    Caller --> Lib
    Lib --> Client
    Client --> PathStyle
    PathStyle --> Endpoint
    Endpoint --> Payload
```

**图示来源**
- [lib.rs:1-62](file://codex-rs/backend-client/src/lib.rs#L1-L62)
- [client.rs:120-175](file://codex-rs/backend-client/src/client.rs#L120-L175)
- [statsig.rs:1-58](file://codex-rs/backend-client/src/client/statsig.rs#L1-L58)

**本节来源**
- [statsig.rs:1-58](file://codex-rs/backend-client/src/client/statsig.rs#L1-L58)
- [client.rs:1-60](file://codex-rs/backend-client/src/client.rs#L1-L60)
- [lib.rs:1-62](file://codex-rs/backend-client/src/lib.rs#L1-L62)

## 上下文数据模型

`StatsigBootstrapContext` 表示客户端主动提交的引导上下文。它不包含密码、令牌或会话密文，属于可随网络请求传输的环境信息集合。

| 字段 | 类型 | 语义 |
|---:|---|---|
| `target_app` | 静态字符串切片 | Statsig 目标应用名称，由后端映射到相应客户端 SDK 配置 |
| `stable_id` | 字符串 | 用于区分设备或实例的稳定标识 |
| `app_version` | 字符串 | 客户端应用的版本信息 |
| `locale` | 可选字符串 | 区域设置，可为空 |
| `system_name` | 字符串 | 操作系统名称 |
| `system_version` | 字符串 | 操作系统版本 |
| `window_type` | 静态字符串切片 | 窗口或服务运行类型 |
| `brand_name` | 静态字符串切片 | 产品品牌名 |

需要强调的是，当前结构只承载客户端提供的目标属性。账号级目标与用户级目标不是由调用方构造，而是由具备认证状态的服务端填充。这种设计降低了客户端侧泄露身份的风险，也把最终的目标判定权留给服务层。

**本节来源**
- [statsig.rs:12-26](file://codex-rs/backend-client/src/client/statsig.rs#L12-L26)

## 请求端点与路径分发机制

引导方法不会硬编码单一 URL，而是根据 `PathStyle` 在两个端点前缀之间选择：

| `PathStyle` | 最终拼接的 URL 后缀 |
|---:|---|
| `CodexApi` | `/api/codex/statsig/bootstrap` |
| `ChatGptApi` | `/wham/statsig/bootstrap` |

完整的请求 URL 由 `base_url` 与所选路径拼接而成。当 `base_url` 中包含 `/backend-api` 时，客户端会把样式视为 ChatGPT 后端模式；否则使用 Codex API 模式。这样可以让同一客户端库同时服务于不同后端部署形态。

```mermaid
flowchart TD
    Start(["进入 statsig_bootstrap"]) --> Choose["读取 path_style 字段"]
    Choose --> Codex{"是否指向 Codex API ?"}
    Codex -->|是| CodexPath["/api/codex/statsig/bootstrap"]
    Codex -->|否| ChatGptPath["/wham/statsig/bootstrap"]
    CodexPath --> Combine["与 base_url 拼接"]
    ChatGptPath --> Combine
    Combine --> Send["发送 POST 请求"]
    Send --> End(["返回解码后的负载字符串"])
```

**图示来源**
- [statsig.rs:30-38](file://codex-rs/backend-client/src/client/statsig.rs#L30-L38)
- [client.rs:140-170](file://codex-rs/backend-client/src/client.rs#L140-L170)

**本节来源**
- [statsig.rs:30-38](file://codex-rs/backend-client/src/client/statsig.rs#L30-L38)
- [client.rs:140-170](file://codex-rs/backend-client/src/client.rs#L140-L170)

## 认证与安全边界

### 使用既有身份

该方法没有接收新的凭据参数。它复用 `Client` 中的认证提供者完成以下工作：

1. 通过 `auth.validate_destination` 校验目标 URL 是否在允许范围内。
2. 通过 `self.headers().await` 附加已解析的请求头。

这意味着 Statsig 引导请求不是匿名请求，也不会额外要求输入凭证。它继承的是创建 `Client` 时建立的授权状态。

### 安全边界说明

| 维度 | 现有行为 |
|---|---|
| 凭据方向 | 仅上传客户端提供的目标和环境字段，不上传密码或会话密文 |
| 身份来源 | 复用已有认证状态，不进行二次登录 |
| 目标字段来源 | 客户端字段与服务端身份字段共同决定最终目标 |
| 权限来源 | 请求是否成功取决于底层认证提供者及出站策略 |
| 输出语义 | 只把后端返回的统计与功能开关负载交给调用方 |

因此，应将此方法理解为“带认证的受控服务器端特征计算入口”，而不是新的鉴权通道。

**本节来源**
- [statsig.rs:38-48](file://codex-rs/backend-client/src/client/statsig.rs#L38-L48)
- [client.rs:20-55](file://codex-rs/backend-client/src/client.rs#L20-L55)

## 超时与错误处理

### 超时

请求使用 10 秒超时。如果网络延迟、代理服务转发或后端评估时间超过该阈值，请求会在 HTTP 客户端层失败，并被封装成通用错误。

### 状态码

只有成功状态会被继续解析。对于任何非成功状态码，方法会立即报错并中断响应体解析流程。这一策略避免了对失败响应的盲目 JSON 转换。

### 错误来源

可能的错误大致分为：

| 类别 | 触发条件 |
|---:|---|
| 目标校验失败 | `validate_destination` 拒绝 URL |
| HTTP 层错误 | 连接、重定向、超时等 |
| 响应码失败 | 非 2xx 状态码 |
| 响应体解析失败 | 无法把 JSON 反序列化为预期响应结构 |

由于非 2xx 请求直接转为错误，上层无法仅凭返回值判断“返回了空负载”与“服务端拒绝访问”的差异；两者都表现为异常。这对调试和监控很重要。

```mermaid
flowchart TD
    Entry(["请求开始"]) --> Timeout["等待最多 10 秒"]
    Timeout --> Success{"HTTP 状态是否为成功?"}
    Success -->|否| Error["构造失败错误并返回"]
    Success -->|是| Parse["尝试读取 JSON 响应体"]
    Parse --> ParseOk{"解析是否成功?"}
    ParseOk -->|是| Return["返回 statsig_payload 字段"]
    ParseOk -->|否| BodyError["报告响应读取失败"]
    BodyError --> Error
    Error --> Exit(["调用者获得错误"])
    Return --> Exit
```

**图示来源**
- [statsig.rs:40-56](file://codex-rs/backend-client/src/client/statsig.rs#L40-L56)

**本节来源**
- [statsig.rs:40-56](file://codex-rs/backend-client/src/client/statsig.rs#L40-L56)

## 响应数据结构

服务端返回的引导响应被映射为一个只含单个字段的简单结构，并通过驼峰命名反序列化：

| 响应字段 | 内部类型 | 说明 |
|---:|---|---|
| `statsig_payload` | 字符串 | 服务端计算出的 Statsig 决策负载原始内容 |

返回值的 Rust 类型是一个字符串。调用方负责根据 Statsig 客户端 SDK 的预期格式进行解析和使用。当前实现没有进一步解码负载内部的布尔标志或字典结构。

这种“透传字符串”设计减少了本地对 Statsig 私有数据格式的紧耦合，也让后端能够独立演进负载内部契约。

**本节来源**
- [statsig.rs:28-34](file://codex-rs/backend-client/src/client/statsig.rs#L28-L34)
- [statsig.rs:50-56](file://codex-rs/backend-client/src/client/statsig.rs#L50-L56)

## 调用时序

下图展示了一次 Statsig 引导调用的完整时序，包括路径选择、认证校验、请求发送、状态检查、JSON 解码与返回。

```mermaid
sequenceDiagram
    participant App as "上层业务"
    participant Lib as "外部 API"
    participant Ctx as "引导上下文"
    participant Cli as "后端客户端"
    participant Auth as "认证提供者"
    participant Api as "Statsig 服务端"

    App->>Lib: 获取公共导出
    Lib-->>App: StatsigBootstrapContext
    App->>Cli: 传入上下文执行引导
    Cli->>Auth: 校验目标地址
    Cli->>Cli: 根据路径风格拼接请求 URL
    Cli->>Cli: 构建请求头
    Cli->>Api: POST 10 秒超时的引导请求
    Api-->>Cli: 响应状态与 JSON 负载
    Cli->>Cli: 检查状态是否为成功
    Cli->>Cli: 解析 statsig_payload
    Cli-->>App: 返回字符串负载或错误
```

**图示来源**
- [statsig.rs:30-56](file://codex-rs/backend-client/src/client/statsig.rs#L30-L56)
- [client.rs:20-55](file://codex-rs/backend-client/src/client.rs#L20-L55)

## 依赖关系分析

`client/statsig.rs` 的依赖集中在四个层面：

| 依赖层次 | 内容 |
|---|---|
| 运行时类型 | 超时、字符串、Option |
| 错误类型 | anyhow Result 与通用错误构造 |
| HTTP 类型 | 请求方法、序列化、反序列化 |
| 模块内依赖 | `super::Client` 与 `super::PathStyle` |

```mermaid
graph LR
    Types["标准库与时间类型"]
    Error["anyhow 错误类型"]
    Http["HTTP 方法与序列化"]
    Service["父模块 Client"]
    Style["父模块 PathStyle"]
    Impl["引导方法实现"]

    Types --> Impl
    Error --> Impl
    Http --> Impl
    Service --> Impl
    Style --> Impl
```

**图示来源**
- [statsig.rs:3-10](file://codex-rs/backend-client/src/client/statsig.rs#L3-L10)
- [statsig.rs:28-56](file://codex-rs/backend-client/src/client/statsig.rs#L28-L56)

**本节来源**
- [statsig.rs:1-10](file://codex-rs/backend-client/src/client/statsig.rs#L1-L10)

## 与后端交互的安全职责划分

| 职责 | 客户端责任 | 服务端责任 |
|---:|---|---:|
| 身份认证 | 沿用已建立的身份状态，不得新增无鉴权通道 | 验证调用者是否具备访问引导接口的权限 |
| 目标构建 | 提供稳定标识、系统信息与产品名称 | 将可信账户与用户信息注入目标字段 |
| 路由安全 | 使用 `validate_destination` 校验目标地址 | 拦截越权访问或非法域名转发 |
| 错误表达 | 对非成功状态直接报错 | 返回明确的状态码及必要的认证原因 |
| 负载格式 | 把字符串转交给 Statsig SDK | 生成符合服务端约定且不可伪造的载荷 |

需要特别注意的是：客户端只负责“发送受保护的请求”，真正的特征决策由服务端完成。因此，即使 `target_app`、`stable_id`、`locale` 等字段可由本地控制，只要后端正确注入账号与用户信息，最终开关仍应由服务端权威结果主导。

**本节来源**
- [statsig.rs:28-56](file://codex-rs/backend-client/src/client/statsig.rs#L28-L56)
- [client.rs:140-170](file://codex-rs/backend-client/src/client.rs#L140-L170)

## 排查指南

如果遇到引导失败，可按以下顺序定位问题：

| 现象 | 优先检查 | 可能原因 |
|---:|---|---|
| 10 秒内直接失败 | 网络路径、代理策略、目标 URL 允许列表 | DNS、出站网络策略或 `validate_destination` 拒绝 |
| 返回非成功状态 | 上游服务的身份状态与路由配置 | 缺少有效 Token、后端未识别目标路径 |
| 解析失败但状态码为成功 | 服务返回的 JSON 字段是否包含驼峰形式的 `statsig_payload` | 后端返回了旧字段名、空对象或其他结构 |
| 多次调用出现不同路径 | 检查 `base_url` 是否含 `/backend-api` | ChatGPT 模式与 Codex 模式选错 |
| 超时频繁 | 网络链路、代理、后端评估延迟 | 10 秒上限较短，应观察服务可用性 |

建议日志记录至少包括：最终 URL、请求方法、状态码、是否存在 `statsig_payload` 字段、是否发生超时。这些字段能区分“服务未就绪”“认证失败”“协议不兼容”等不同根因。

**本节来源**
- [statsig.rs:40-56](file://codex-rs/backend-client/src/client/statsig.rs#L40-L56)
- [client.rs:140-170](file://codex-rs/backend-client/src/client.rs#L140-L170)

## 结论

`statsig_bootstrap` 是一个小而集中的安全相关扩展。它通过复用既有身份、限制可写入目标字段、校验目标地址、强制成功状态码，以及与 `PathStyle` 配合分发包部署路径，完成了“本地提供设备上下文、服务端决定功能目标”的职责分离。

从架构角度看，它避免了在客户端暴露新的全量认证凭据通道，同时将功能开关的最终裁决置于可信服务端。调用方的主要风险来自 URL 出站范围、非成功状态码解释以及 10 秒超时场景，因此应在上层做好差异化错误处理和监控记录。

[本节不直接分析具体源代码文件]