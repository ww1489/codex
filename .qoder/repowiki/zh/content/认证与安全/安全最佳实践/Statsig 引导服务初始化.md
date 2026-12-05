# Statsig 引导服务初始化

<cite>
**本文引用的文件**
- [statsig.rs](file://codex-rs/backend-client/src/client/statsig.rs)
- [lib.rs](file://codex-rs/backend-client/src/lib.rs)
- [client.rs](file://codex-rs/backend-client/src/client.rs)
- [lib.rs](file://codex-rs/statsig/src/lib.rs)
- [telemetry.rs](file://codex-rs/statsig/src/telemetry.rs)
- [evaluations.rs](file://codex-rs/statsig/src/evaluations.rs)
- [evaluations_tests.rs](file://codex-rs/statsig/src/evaluations_tests.rs)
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
9. [监控指标与失败分类](#监控指标与失败分类)
10. [依赖关系分析](#依赖关系分析)
11. [与后端交互的安全职责划分](#与后端交互的安全职责划分)
12. [排查指南](#排查指南)
13. [结论](#结论)

## 引言

Statsig 引导是 Codex 后端客户端的一个安全相关扩展。它的目标是：利用已建立的 Codex 后端身份，向服务端发起一次非交互式引导请求，由服务端将本地上报的设备与环境目标值，与已认证的账户、用户身份信息合并后计算 Statsig 载荷。调用方并不持有账号或用户的完整隐私字段，因此该能力适合归类为“基于已有认证身份的有限服务器端扩展”。

本节不直接分析具体实现源码；详细行为见后续章节。

[本节不引用具体源代码文件]

## 代码位置与公开范围

Statsig 引导逻辑位于 `codex-rs/backend-client` 子模块中；其监控与运行时集成位于 `codex-rs/statsig`。

| 层级 | 作用 |
|---:|---|
| `backend-client/client/statsig.rs` | 定义引导上下文结构、引导响应结构，以及 `Client::statsig_bootstrap` |
| `backend-client/client.rs` | 定义 `PathStyle` 分发枚举，供引导接口按基础地址选择端点前缀 |
| `backend-client/lib.rs` | 向上层重新导出 `StatsigBootstrapContext` |
| `statsig/lib.rs` | 将 `StatsigBootstrapContext` 作为公共别名重新导出，并封装 `StatsigHttpClient` |
| `statsig/telemetry.rs` | 对各类更新失败的类别化标签与状态码抽取逻辑 |
| `statsig/evaluations.rs` | 使用 bootstrap 和 refresh 结果调用 `telemetry::update` |
| `statsig/evaluations_tests.rs` | 断言 429/503/bootstrap 拒绝等场景的指标 tag |

```mermaid
graph TB
    Caller["上层业务调用方"]
    Lib["backend-client 对外 API<br/>lib.rs"]
    Client["后端 HTTP 客户端"]
    PathStyle["路径风格枚举"]
    Endpoint["Statsig 服务端引导接口"]
    Payload["Statsig 决策负载"]
    Runtime["runtime statsig 包装器"]
    Eval["StatsigEvaluations 刷新循环"]
    Telemetry["telemetry::classify_failure / update"]

    Caller --> Lib
    Lib --> Client
    Client --> PathStyle
    PathStyle --> Endpoint
    Endpoint --> Payload
    Runtime --> Eval
    Eval --> Telemetry
```

**图示来源**
- [lib.rs:1-62](file://codex-rs/backend-client/src/lib.rs#L1-L62)
- [client.rs:120-175](file://codex-rs/backend-client/src/client.rs#L120-L175)
- [statsig.rs:1-58](file://codex-rs/backend-client/src/client/statsig.rs#L1-L58)
- [lib.rs:24-41](file://codex-rs/statsig/src/lib.rs#L24-L41)
- [evaluations.rs:180-200](file://codex-rs/statsig/src/evaluations.rs#L180-L200)
- [telemetry.rs:30-62](file://codex-rs/statsig/src/telemetry.rs#L30-L62)

**本节来源**
- [statsig.rs:1-58](file://codex-rs/backend-client/src/client/statsig.rs#L1-L58)
- [client.rs:1-60](file://codex-rs/backend-client/src/client.rs#L1-L60)
- [lib.rs:1-62](file://codex-rs/backend-client/src/lib.rs#L1-L62)
- [lib.rs:1-41](file://codex-rs/statsig/src/lib.rs#L1-L41)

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

`StatsigBootstrapContext` 通过 `serde` 的 `Serialize` 序列化为 JSON，并由 `codex_backend_client` 以 `POST` 形式发送。`codex-rs/statsig` 通过 `pub use codex_backend_client::StatsigBootstrapContext;` 复用同一类型，使 runtime 层无需维护自己的上下文副本。

**本节来源**
- [statsig.rs:12-26](file://codex-rs/backend-client/src/client/statsig.rs#L12-L26)
- [lib.rs:13-15](file://codex-rs/statsig/src/lib.rs#L13-L15)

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
|---:|---|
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

## 监控指标与失败分类

### 为什么需要失败分类标签

引导、SDK 初始化和后续的刷新都可能失败。仅仅记录“失败”不足以区分 429 限流和 503 服务宕机。新增的 `http_status` 标签把可观测的 HTTP 状态码追加到更新指标上，从而让监控系统可以按真实原因分流告警和处理策略。

### 分类函数负责提取类别与状态码

`telemetry::classify_failure` 对任意 `anyhow::Error` 链做逐级匹配，返回 `(failure_category, Option<StatusCode>)`：

| 识别顺序 | 触发类型 | `failure_category` | `status` |
|---:|---|---|---|
| 1 | `NetworkPolicyDenied` 或 `AuthError::Policy` | `policy` | `None` |
| 2 | `HttpError::timeout()` | `timeout` | 由 `HttpError::status()` 提供 |
| 3 | `HttpError::Policy(_)` | `policy` | 同上 |
| 4 | 其他 `HttpError` | `network` | 同上 |
| 5 | `StatsigError::Http { status, .. }` | `http` | 来自 `StatusCode::from_u16(*status).ok()` |
| 6 | `StatsigError::NoValues` | `no_values` | `None` |
| 7 | `Json`、`InvalidBootstrap`、`Utf8` | `invalid_response` | `None` |
| 8 | `StatsigError::NetworkTimeout` 或 `OperationTimeout` | `timeout` | `None` |
| 9 | `RuntimeAuthError::Registration(Rejected { status, .. })` | `auth` | `Some(status)` |
| 10 | 未命中以上规则 | `other` | `None` |

其中 `http` 分支是此次更新引入的主要新分支：它从 `StatsigError::Http` 中取出实际 HTTP 状态码，再转为可选的状态码对象。对于 bootstrap 直接响应、SDK refresh 网络错误、以及运行时注册被拒等场景，这条路径都能捕获可用 `status`。

### 何时写入 `http_status` 标签

`telemetry::update` 的行为是：

| 条件 | 产出结果 | `http_status` |
|---:|---|---|
| `failure == None` | `result = "success"` | 不添加该标签 |
| `failure == Some("timeout")` | `result = "timeout"` | 不添加该标签（超时本身不代表一个 HTTP 状态） |
| `failure` 为非空的其它分类 | `result = "error"` | 若 `status.is_some()`，添加 `http_status`; 否则添加 `none` |

当失败存在且没有可用状态码时，tag 值为字面量 `"none"`，而不是省略。这保证了监控查询不需要先判空就可以稳定过滤 `http_status`。

### 监控指标

`telemetry::update` 会写两类指标：

| 指标名 | 维度 |
|---:|---|
| `codex.statsig.update.count` | `operation`、`result`、`failure_category`、可选 `http_status` |
| `codex.statsig.update.duration` | 同上 duration histogram |
| `codex.statsig.snapshot.gates` | 成功时写入 gate 数量直方图 |
| `codex.statsig.snapshot.configs` | 成功时写入动态配置数量直方图 |

`operation` 取值为 `bootstrap` 或 `refresh`，由调用处根据刷新类型决定。

### 评估类指标

评估类事件通过 `evaluation(name, kind, reason)` 上报，键为 `codex.statsig.evaluation.count`。失败路径中还会把 `bootstrap_in_progress`、`evaluated` 等标记作为 `reason`，供测试与看板区分评估结果与引导状态。

```mermaid
flowchart LR
    Err["任意 anyhow::Error 链"] --> Classify["classify_failure"]
    Classify --> Policy["policy<br/>status=None"]
    Classify --> Timeout["timeout<br/>可能携带 http.status()"]
    Classify --> Network["network<br/>可能携带 http.status()"]
    Classify --> HttpStat["http<br/>来自 StatsigError::Http"]
    Classify --> InvalidResp["invalid_response"]
    Classify --> AuthReject["auth<br/>来自 RegistrationError::Rejected"]
    Classify --> Other["other"]
    Policy --> Update["update(operation, duration, failure, status, sdk)"]
    Timeout --> Update
    Network --> Update
    HttpStat --> Update
    InvalidResp --> Update
    AuthReject --> Update
    Other --> Update
    Update --> Counter["codex.statsig.update.count"]
    Update --> Duration["codex.statsig.update.duration"]
```

**图示来源**
- [telemetry.rs:30-62](file://codex-rs/statsig/src/telemetry.rs#L30-L62)
- [telemetry.rs:85-120](file://codex-rs/statsig/src/telemetry.rs#L85-L120)

### 测试覆盖的关键断言

`evaluations_tests.rs` 包含两个互补的用例：

- `wrapped_errors_keep_their_category_and_status` 验证：`NetworkPolicyDenied` 和 `AuthError::Policy` 归入 `policy`；`RuntimeAuthError::Registration(Rejected { status: TOO_MANY_REQUESTS })` 归入 `auth` 并携带 `StatusCode::TOO_MANY_REQUESTS`。
- 长生命周期测试断言：首次 bootstrap 返回 429 后会得到 `failure_category = "http"` 且 `http_status = "429"`；随后 503 与最终 200 的组合也会出现在指标快照中。

**本节来源**
- [telemetry.rs:1-125](file://codex-rs/statsig/src/telemetry.rs#L1-L125)
- [evaluations.rs:180-200](file://codex-rs/statsig/src/evaluations.rs#L180-L200)
- [evaluations_tests.rs:30-50](file://codex-rs/statsig/src/evaluations_tests.rs#L30-L50)
- [evaluations_tests.rs:80-160](file://codex-rs/statsig/src/evaluations_tests.rs#L80-L160)

## 依赖关系分析

`client/statsig.rs` 的依赖集中在四个层面：

| 依赖层次 | 内容 |
|---|---|
| 运行时类型 | 超时、字符串、Option |
| 错误类型 | anyhow Result 与通用错误构造 |
| HTTP 类型 | 请求方法、序列化、反序列化 |
| 模块内依赖 | `super::Client` 与 `super::PathStyle` |

`statsig/lib.rs` 则额外依赖 `RouteAwareClientPool`、`bytes`、`http` header 类型与 `statsig_client` 的错误枚举，负责把上层 HTTP 请求翻译为 Statsig SDK 接受的字节响应。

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
- [lib.rs:16-41](file://codex-rs/statsig/src/lib.rs#L16-L41)

**本节来源**
- [statsig.rs:1-10](file://codex-rs/backend-client/src/client/statsig.rs#L1-L10)
- [lib.rs:1-41](file://codex-rs/statsig/src/lib.rs#L1-L41)

## 与后端交互的安全职责划分

| 职责 | 客户端责任 | 服务端责任 |
|---:|---:|---:|
| 身份认证 | 沿用已建立的身份状态，不得新增无鉴权通道 | 验证调用者是否具备访问引导接口的权限 |
| 目标构建 | 提供稳定标识、系统信息与产品名称 | 将可信账户与用户信息注入目标字段 |
| 路由安全 | 使用 `validate_destination` 校验目标地址 | 拦截越权访问或非法域名转发 |
| 错误表达 | 对非成功状态直接报错 | 返回明确的状态码及必要的认证原因 |
| 负载格式 | 把字符串转交给 Statsig SDK | 生成符合服务端约定且不可伪造的载荷 |
| 可观测性 | 通过失败分类把可用 HTTP 状态码写入 `http_status` 标签 | 使用 429、503、其它语义清晰的状态码以便下游区分限流与宕机 |

需要特别注意的是：客户端只负责“发送受保护的请求”，真正的特征决策由服务端完成。因此，即使 `target_app`、`stable_id`、`locale` 等字段可由本地控制，只要后端正确注入账号与用户信息，最终开关仍应由服务端权威结果主导。

**本节来源**
- [statsig.rs:28-56](file://codex-rs/backend-client/src/client/statsig.rs#L28-L56)
- [client.rs:140-170](file://codex-rs/backend-client/src/client.rs#L140-L170)
- [telemetry.rs:30-62](file://codex-rs/statsig/src/telemetry.rs#L30-L62)

## 排查指南

如果遇到引导失败，可按以下顺序定位问题：

| 现象 | 优先检查 | 可能原因 |
|---:|---:|---|
| 10 秒内直接失败 | 网络路径、代理策略、目标 URL 允许列表 | DNS、出站网络策略或 `validate_destination` 拒绝 |
| 返回非成功状态 | 上游服务的身份状态与路由配置 | 缺少有效 Token、后端未识别目标路径 |
| 解析失败但状态码为成功 | 服务返回的 JSON 字段是否包含驼峰形式的 `statsig_payload` | 后端返回了旧字段名、空对象或其他结构 |
| 多次调用出现不同路径 | 检查 `base_url` 是否含 `/backend-api` | ChatGPT 模式与 Codex 模式选错 |
| 超时频繁 | 网络链路、代理、后端评估延迟 | 10 秒上限较短，应观察服务可用性 |
| 指标中 `failure_category=network` 且无 `http_status` | 确认错误是否落在 `StatsigError::Http { status }` | 网络错误未携带可解析的 HTTP 状态码，此时标签为 `none` |
| 监控区分不出限流与宕机 | 检查 `http_status` 是否为 `429` 或 `503` | 若状态码无法下钻到具体 HTTP 状态，需确认上游是否返回合法 `Status-Code` 或 `Http` 错误 |
| 首次启动长时间不收敛 | 关注 `bootstrap` 操作对应 `result` | 第一次失败会用 `FAILURE_CATEGORY` + `http_status` 描述根因，成功时用 snapshot gate/config 计数辅助判断 |

建议日志记录至少包括：最终 URL、请求方法、状态码、是否存在 `statsig_payload` 字段、是否发生超时、`failure_category` 与 `http_status`。这些字段能区分“服务未就绪”“认证失败”“协议不兼容”“限流”“注册被拒”等不同根因。

**本节来源**
- [statsig.rs:40-56](file://codex-rs/backend-client/src/client/statsig.rs#L40-L56)
- [client.rs:140-170](file://codex-rs/backend-client/src/client.rs#L140-L170)
- [telemetry.rs:30-120](file://codex-rs/statsig/src/telemetry.rs#L30-L120)

## 结论

`statsig_bootstrap` 是一个小而集中的安全相关扩展。它通过复用既有身份、限制可写入目标字段、校验目标地址、强制成功状态码，以及与 `PathStyle` 配合分发包部署路径，完成了“本地提供设备上下文、服务端决定功能目标”的职责分离。

本次更新主要增强了失败可观测性：新增的 `http_status` 标签在 bootstrap 响应失败、SDK refresh 错误和运行时 agent registration rejection 等场景中尽可能记录可用 HTTP 状态码；当无法确定状态时使用字面量 `none`，保证监控查询稳定。这使 429 限流与 503 服务宕机可以在同一指标族中被可靠区分，而不必退回模糊的 `network` 总称。

调用方的主要风险来自 URL 出站范围、非成功状态码解释以及 10 秒超时场景，因此应在上层做好差异化错误处理和监控记录。