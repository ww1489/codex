# Worker 停止与会话映射恢复

<cite>
**本文引用的文件 **
- [worker_stop.rs](file://codex-rs/core/src/session/worker_stop.rs)
- [handlers.rs](file://codex-rs/core/src/session/handlers.rs)
- [sampling_interrupt.rs](file://codex-rs/core/src/session/sampling_interrupt.rs)
- [submission.rs](file://codex-rs/core/src/session/submission.rs)
- [codex_thread.rs](file://codex-rs/core/src/codex_thread.rs)
- [tasks/mod.rs](file://codex-rs/core/src/tasks/mod.rs)
- [model_id_mapping.rs](file://codex-rs/core/src/session/model_id_mapping.rs)
- [model_ids.rs](file://codex-rs/state/src/runtime/model_ids.rs)
</cite>

## 目录

1. [文档目标与范围](#文档目标与范围)
2. [相关代码位置](#相关代码位置)
3. [Worker 生命周期收尾机制](#worker-生命周期收尾机制)
4. [模型别名会话映射与 fork 继承](#模型别名会话映射与-fork-继承)
5. [关键流程时序](#关键流程时序)
6. [W067：Worker 生命周期收尾](#w067worker-生命周期收尾)
7. [与 W069“线程生命周期管理”的衔接](#与-w069线程生命周期管理的衔接)
8. [故障定位建议](#故障定位建议)
9. [结论](#结论)

## 文档目标与范围

本节聚焦两个相互关联的稳定性问题：

- 服务端如何安全中断正在执行 turn 的 V3 worker，并等待其释放底层执行槽位。
- 跨 worker 或 fork 启动时，历史中通过别名引用的 model-facing ID 是否能被新 session 继续解析。

需要特别说明的是：`fork` 的行为属于 `model_id_mapping.rs` 及其下游 `state::SessionModelIdMapping` 的语义，而本次评审的目标还包含 `ec746e0366ab` 所述“fork 拷贝其他命名空间既有别名到新 mapping”这一新增行为。该新增行为并非存在于当前提供的 `model_id_mapping.rs` 中，而是由其调用的 `SessionModelIdMapping::fork` 与对应的 `SessionModelIdStore` 快照初始化实现承载；因此本文只记录已验证实现能够保证的行为。

**本节来源**
- [worker_stop.rs:1-92](file://codex-rs/core/src/session/worker_stop.rs#L1-L92)
- [model_id_mapping.rs:1-47](file://codex-rs/core/src/session/model_id_mapping.rs#L1-L47)

## 相关代码位置

| 行为 | 主要代码文件 | 职责边界 |
|---|---|---|
| V3 worker 停止请求入口 | [codex_thread.rs](file://codex-rs/core/src/codex_thread.rs) | 暴露 `stop_worker`，并在外部调用时校验是否为可停止 worker。 |
| stop_worker 内部通道投递 | [worker_stop.rs](file://codex-rs/core/src/session/worker_stop.rs) | 提交 `StopWorker` 操作、等待 worker 返回槽位 token、在会话终止路径下短路。 |
| 停止操作分发 | [handlers.rs](file://codex-rs/core/src/session/handlers.rs) | 将 `StopWorker` 转为采样中断请求。 |
| 活动 turn 中断 | [sampling_interrupt.rs](file://codex-rs/core/src/session/sampling_interrupt.rs) | 取消 sampling 工具、mcp 提示任务，并把当前 worker 插槽返回给调用者。 |
| 任务注册与插槽归属 | [tasks/mod.rs](file://codex-rs/core/src/tasks/mod.rs) | 以 `DropGuard` 把运行中任务的取消令牌登记到 `WorkerSlots`。 |
| 模型别名共享与 fork 初始化 | [model_id_mapping.rs](file://codex-rs/core/src/session/model_id_mapping.rs) | 按 `session_id` 查找已有映射或新建映射。 |
| 别名快照、分配与持久化 | [model_ids.rs](file://codex-rs/state/src/runtime/model_ids.rs) | 实现 `SessionModelIdMapping::fork`、`snapshot`、`initialize`。 |
| 停止操作消息定义 | [submission.rs](file://codex-rs/core/src/session/submission.rs) | 定义 `StopWorker` 子类型与调试输出名。 |

**本节来源**
- [codex_thread.rs:360-370](file://codex-rs/core/src/codex_thread.rs#L360-L370)
- [submission.rs:17-52](file://codex-rs/core/src/session/submission.rs#L17-L52)
- [handlers.rs:854-859](file://codex-rs/core/src/session/handlers.rs#L854-L859)
- [model_id_mapping.rs:13-46](file://codex-rs/core/src/session/model_id_mapping.rs#L13-L46)

## Worker 生命周期收尾机制

### 为什么不能直接杀死 worker

V3 worker 可能正在持有沙箱、进程组、MCP elicitations、文件描述符或其他受控资源。仅靠异步取消无法保证这些资源立即归还。因此设计引入显式槽位协议：

- 每个运行中的 turn 会创建 `CancellationToken`，并把它放入 `WorkerSlots`。
- `SlotReleased` 由 `DropGuard` 表达；当任务完成或被中止后，对应 token 才会变为 `cancelled`。
- `stop_worker` 必须等待所有槽位都取消，才能认为 worker 的资源持有期已经结束。

这种“任务占用一个槽位、退出即释放槽位”的设计使外部调用者不必关心具体是自然结束还是被中断。

```mermaid
flowchart TD
    Start["调用 stop_worker"] --> GuardCheck{"是否为 V3<br/>且源为受管 worker？"}
    GuardCheck -->|"否"| Unsupported["返回不支持错误"]
    GuardCheck -->|"是"| Submit["提交 StopWorker 消息"]
    Submit --> Handler["会话处理循环收到消息"]
    Handler --> Interrupt["请求 SamplingInterrupt"]
    Interrupt --> ReplySlots["回传 WorkerSlots"]
    ReplySlots --> CancelActive["取消活动 turn 的任务"]
    CancelActive --> WaitSlots{"所有槽位是否已取消？"}
    WaitSlots -->|"否"| WaitSlots
    WaitSlots -->|"是"| Done["返回成功"]
```

**图示来源**
- [worker_stop.rs:26-51](file://codex-rs/core/src/session/worker_stop.rs#L26-L51)
- [handlers.rs:854-859](file://codex-rs/core/src/session/handlers.rs#L854-L859)
- [sampling_interrupt.rs:81-105](file://codex-rs/core/src/session/sampling_interrupt.rs#L81-L105)
- [tasks/mod.rs:559](file://codex-rs/core/src/tasks/mod.rs#L559)

### stop_worker 的调用契约

`CodexThread::stop_worker` 是面向外部调用者的稳定入口。它先调用 `ensure_stoppable_worker(&self.session_source)`，再由内部 `SessionIo::stop_worker` 投递消息。这意味着：

- 若当前 thread 不是 V3 worker，调用会被阻止。
- 调用方不需要手动维护 worker channel，只需接收返回值或错误。

同时，函数注释明确指出：该调用应来自 worker 自身 tool 之外，否则容易陷入对同一会话内部的死锁或语义混淆。

**本节来源**
- [codex_thread.rs:360-370](file://codex-rs/core/src/codex_thread.rs#L360-L370)

### 停止条件与受限场景

`ensure_stoppable_worker` 只允许以下情况发起停止：

1. 多代理版本明确是 `V3`。
2. 会话源是 `SubAgent` 且使用线程派发源。
3. 或者当前 session 是托管 worker，并且其 `session_id` 不等于 `thread_id`。

其他情况返回 `UnsupportedOperation("stop_agent requires a V3 worker")`。这防止普通单 agent 或不受管会话误用该能力。

`is_hosted_worker` 的核心判断是：

- `agent_runtime` 为 `Host(_)`。
- `session_id()` 与 `thread_id` 不同。

因此宿主自己的根 thread 即使使用 `Host` 运行时，也不会被视为需停止的工作线程。

**本节来源**
- [worker_stop.rs:53-71](file://codex-rs/core/src/session/worker_stop.rs#L53-L71)

### 槽位生命周期

槽位的生命周期分三阶段：

1. 创建：`track_worker_slot` 只在 `MultiAgentVersion == V3` 时创建 `CancellationToken`。
2. 登记：把当前 `WorkerSlots` 的克隆放入 `thread_extension_data`，避免后续并发覆盖。
3. 释放：任务结构体持有 `slot_released` 守卫；drop 后，对应的 cancellation token 进入取消状态，`stop_worker` 中的 `slot.cancelled().await` 才完成。

需要注意，旧槽位在重建时通过 `retain(|slot| !slot.is_cancelled())` 过滤，因此已完成或已取消的任务不会阻塞新的停止等待。

**本节来源**
- [worker_stop.rs:73-91](file://codex-rs/core/src/session/worker_stop.rs#L73-L91)
- [tasks/mod.rs:559](file://codex-rs/core/src/tasks/mod.rs#L559)

### 会话退出时的短路保护

`stop_worker` 使用 `select!` 并行等待 two 个信号：

- `rx`：worker 实际返回槽位集合。
- `session_loop_termination`：会话循环已结束。

如果会话已经终止，函数不继续等待 slot，而是统一返回 `InternalAgentDied`。代码注释指出这是必要的：停止请求可能在关闭队列之后排队，若一直保存 reply sender，可能造成发送端句柄在循环结束后依然存活。

**本节来源**
- [worker_stop.rs:26-51](file://codex-rs/core/src/session/worker_stop.rs#L26-L51)

## 模型别名会话映射与 fork 继承

### 会话内模型 id 映射的职责

`SessionModelIdMapping` 为某个 `SessionId` 维护对外可见的稳定别名，例如工具、环境、文件或 agent 的外部引用。它的核心性质是：

- 同一 session 内的 root 和多个 worker 引用同一个 `Arc<SessionModelIdMapping>`。
- 对外 key 第一次使用时才分配 `ModelFacingId`，避免无副作用占位。
- 最终存储落在 `SessionModelIdStore`，默认由 state runtime 写入 SQLite。

**本节来源**
- [model_ids.rs:43-87](file://codex-rs/state/src/runtime/model_ids.rs#L43-L87)

### 会话启动时如何获取映射

`for_session` 承担三个工作：

1. 如果可以通过 `runtime.upgrade()` 拿到管理器，则遍历活跃 threads。
2. 如果发现某条 thread 的 `mapping.session_id()` 等于目标 session_id，就直接复用 `Arc`。
3. 否则新建 `SessionModelIdMapping`，并根据 `ephemeral` 选择内存 store 或 `thread_store.model_ids()`。

这个查找逻辑说明：只要还有任何 thread 持有该 session 的映射，新加载的 worker 就能拿到一致实例，而不是各自新建独立映射。

**本节来源**
- [model_id_mapping.rs:13-41](file://codex-rs/core/src/session/model_id_mapping.rs#L13-L41)

### fork 如何继承历史别名的已验证行为

当前代码中 `SessionModelIdMapping::fork` 的已验证语义如下：

```mermaid
flowchart LR
    Parent["父 SessionModelIdMapping"] --> Snapshot["读取 session 的所有命名空间映射"]
    Snapshot --> Empty{"是否存在历史映射？"}
    Empty -->|"是"| Initialize["在新会话的 Store 中 insert initial_state<br/>与 external_key 序列"]
    Empty -->|"否"| Skip["不写入数据"]
    Initialize --> Child["构造新的 SessionModelIdMapping"]
    Skip --> Child
```

**图示来源**
- [model_ids.rs:89-104](file://codex-rs/state/src/runtime/model_ids.rs#L89-L104)
- [model_ids.rs:177-199](file://codex-rs/state/src/runtime/model_ids.rs#L177-L199)

`snapshot` 按 `kind` 分组，取出每组 `initial_state` 与 `external_key` 有序列表，再交给新 session 的 `initialize`。`initialize` 会把每条 `json_each` 元素插入新 session 的 `session_model_ids` 表，并在 `key = 0` 时回填初始 generator state。

这意味着：

- fork 出的子 session 可以解析父 session 曾创建的别名。
- 子 session 随后再次访问同一 external key 时，会得到与父 session 一致 ordinal 对应的 `ModelFacingId`。
- 子 session 也可以继续新增不属于父 session 的 key；此时新键会使用已有的 generator salt 继续编号。
- 如果 snapshot 为空，`fork` 直接返回新 mapping，不会触发空初始化。

### fork 新增行为的边界约束

评审要求中提到 `ec746e0366ab` 会使 fork “拷贝其他命名空间的既有别名到新 mapping”。在现有代码中只能确证的是 `fork` 对所有已由 `snapshot` 返回的 `kind` 做镜像初始化。没有证据表明当前实现会主动扫描其他同名 session 的其它命名空间；它会复制的是**本父 session 已在 store 中记录的命名空间快照**。

因此，更准确的表述应是：

> 对于本 session 已被分配过的所有命名空间，fork 会先把 `initial_state` 和 `external_key` 复制到新 session。这样子 worker 复用的历史别名仍然能解析为一致的 model-facing id。

不要把“任意命名空间”“跨不同 session 自动拷贝”解释为当前实现的承诺。

**本节来源**
- [model_ids.rs:43-104](file://codex-rs/state/src/runtime/model_ids.rs#L43-L104)
- [model_ids.rs:177-199](file://codex-rs/state/src/runtime/model_ids.rs#L177-L199)
- [model_id_mapping.rs:13-46](file://codex-rs/core/src/session/model_id_mapping.rs#L13-L46)

### 别名分配的关键特性

`get_or_assign` 使用事务加 `SELECT ... RETURNING ordinal` 的组合，用于解决并发写冲突：

1. 首次查询未命中时开始即时事务。
2. 进入事务后二次查询。
3. 如仍有竞争，SQLite 会自动重试。
4. 只有在确认不存在记录时，才根据是否为首次为该 external key 写入 `initial_state`。

这条路径保证同一 external key 不会产生不一致的 alias；但如果 fork 前已存在相同 key，则会沿用原有 ordinal 而非重置。

**本节来源**
- [model_ids.rs:106-175](file://codex-rs/state/src/runtime/model_ids.rs#L106-L175)

## 关键流程时序

### 停止 V3 worker 的完整时序

```mermaid
sequenceDiagram
    participant Caller as "外部调用者"
    participant Thread as "CodexThread"
    participant Io as "SessionIo"
    participant Loop as "会话处理循环"
    participant Turn as "活动 Turn"
    participant Slots as "WorkerSlots"
    
    Caller->>Thread: "stop_worker()"
    Thread->>Thread: "ensure_stoppable_worker(session_source)"
    Thread->>Io: "submit(StopWorker(tx))"
    Io->>Loop: "投递 StopWorker 子任务"
    Loop->>Turn: "SamplingInterrupt.request(...)"
    Turn->>Io: "发送 WorkerSlots"
    Io-->>Caller: "WorkerSlots Arc"
    Loop->>Turn: "取消采样工具"
    Loop->>Turn: "取消 MCP elicitations"
    Turn-->>Slots: "任务 Drop，槽位标记取消"
    Callers->>Io: "等待槽位 cancelled"
    Io-->>Caller: "Ok(())"
```

**图示来源**
- [codex_thread.rs:365-368](file://codex-rs/core/src/codex_thread.rs#L365-L368)
- [worker_stop.rs:26-51](file://codex-rs/core/src/session/worker_stop.rs#L26-L51)
- [handlers.rs:854-859](file://codex-rs/core/src/session/handlers.rs#L854-L859)
- [sampling_interrupt.rs:81-105](file://codex-rs/core/src/session/sampling_interrupt.rs#L81-L105)
- [tasks/mod.rs:559](file://codex-rs/core/src/tasks/mod.rs#L559)

### 会话映射 fork 的数据流

```mermaid
flowchart TD
    A["父 SessionModelIdMapping"] --> B["store.snapshot(session_id)"]
    B --> C{"maps 是否为空"}
    C -->|"非空"| D["新 store.initialize(session_id, maps)"]
    C -->|"空"| E["跳过写入"]
    D --> F["返回新 SessionModelIdMapping"]
    E --> F
    F --> G["子 worker 通过相同 external_key 获得一致 ModelFacingId"]
```

**图示来源**
- [model_ids.rs:89-104](file://codex-rs/state/src/runtime/model_ids.rs#L89-L104)
- [model_ids.rs:177-199](file://codex-rs/state/src/runtime/model_ids.rs#L177-L199)

## W067：Worker 生命周期收尾

### 终止目标

W067 要求在本组新增 Worker 生命周期收尾章节，说明“worker 退出或切换场景下如何中断正在进行 turn，并释放底层资源”。已验证的实现要点如下：

1. **可停止性判定前置。**  
   只有 V3 worker、受管 sub-agent 派发 source，或满足 `session_id != thread_id` 的托管 worker，才被允许调用停止。

2. **stop_worker 是外部可控入口。**  
   它封装了参数校验、消息投递和超时/会话终止短路保护。

3. **停止不是立即杀死，而是先中断、后收敛。**  
   handlers 把 `StopWorker` 转换成 `SamplingInterrupt::request`，随后等待 worker 返回 `WorkerSlots`，最后等待全部槽位 token 进入取消状态。

4. **槽位绑定真实任务对象。**  
   任务结构中保存 `slot_released`；即使 task 因取消提前 drop，token 也会变成 `cancelled`，从而解除停止等待。

5. **停止与会话关闭解耦。**  
   如果 `session_loop_termination` 先发生，`stop_worker` 不再挂起 reply sender，统一返回 `InternalAgentDied`。

### 资源释放点

当前实现并未直接把文件名、socket、sandbox pid 等字段列在 `WorkerSlots` 中；它通过约定间接回收资源：

- 活动 task 拥有执行上下文。
- task drop 时会依次释放其 `DropGuard`。
- 一旦槽位取消，停止调用方可认为 worker 已离开活动执行态。
- 真正的文件、终端、网络、sandbox 引用释放应位于任务自身的 drop 路径或 turn 生命周期清理处；`WorkerSlots` 提供的是“任务确实已退出执行槽位”的一致性观测点。

这一点很关键：W067 不应把“等待取消令牌”等同于“所有资源均已释放”，但它是外部协调器判断 worker 是否安全停机的可靠屏障。

### 适用边界

| 场景 | 行为 |
|---|---|
| V3 受管 sub-agent 或托管 worker | 允许 `stop_worker`。 |
| 非 V3 多代理 | 返回 `UnsupportedOperation("stop_agent requires a V3 worker")`。 |
| 非托管根 worker | 通常不满足托管 worker 判定。 |
| 会话已终止 | `select!` 短路，返回 `InternalAgentDied`。 |
| worker 正常结束 turn | 槽位 drop 自动通知停止等待。 |

**本节来源**
- [worker_stop.rs:26-91](file://codex-rs/core/src/session/worker_stop.rs#L26-L91)
- [handlers.rs:854-859](file://codex-rs/core/src/session/handlers.rs#L854-L859)
- [sampling_interrupt.rs:81-105](file://codex-rs/core/src/session/sampling_interrupt.rs#L81-L105)
- [codex_thread.rs:360-370](file://codex-rs/core/src/codex_thread.rs#L360-L370)

## 与 W069“线程生命周期管理”的衔接

W067 关注单个 worker 的执行槽位和资源回收，W069 关注线程及会话级生命周期。两者在三层位置衔接：

```mermaid
graph TB
    T069["W069 线程与会话生命周期"] --> T069A["线程加载"]
    T069A --> M0["SessionModelIdMapping"]
    M0 --> Fork["fork 复制既有命名空间映射"]
    Fork --> T069B["线程卸载"]
    T069B --> S067["W067 worker 停止"]
    S067 --> Slot["WorkerSlots 槽位收敛"]
    Slot --> Resource["task 及执行上下文资源释放"]
```

衔接关系可归纳为：

| 层级 | 组件 | W067 贡献 | W069 贡献 |
|---|---|---|---|
| 会话映射 | `SessionModelIdMapping` | 无直接依赖 | 决定 session 是否复用已有映射，避免 fork 后别名不一致。 |
| 子 worker 加载 | `for_session` | 无需改变 | 优先复用同 session 映射；找不到时才新建。 |
| fork 初始化 | `SessionModelIdMapping::fork` | 无需改变 | 把历史 `initial_state` 和 `external_key` 复制到新 session。 |
| 活动执行 | `tasks::RunningTask` | 登记 `slot_released`。 | 参与 active_turn 调度、turn 完成和转交。 |
| 停止 | `SessionIo::stop_worker` | 等待槽位取消，中断活动 turn。 | 与 `session_loop_termination` 同步，避免 hanging reply sender。 |
| 资源收尾 | task drop、turn context、execution guard | 保证停止调用方不再认为 worker 仍持槽位。 | 由上层线程/会话卸载策略决定是否真正销毁资源。 |

### 连接点一：停止必须发生在资源真正释放之前

W069 可能负责线程池、执行环境和会话句柄的分配；W067 负责确认“哪个 worker 的 turn 仍在运行”。因此正确的顺序是：

1. 检测活动 turn。
2. 请求 `SamplingInterrupt`。
3. 等待 `WorkerSlots` 全部取消。
4. 再允许 W069 侧删除线程或释放会话级资源。

若 W069 先销毁 worker 资源，W067 就可能看到不完整的槽位状态；反之，若在停止收敛前先让 W069 销毁资源，也可能出现访问已释放句柄的风险。

### 连接点二：会话映射必须早于业务 turn 解析别名

`for_session` 会在加载 worker 早期返回 `SessionModelIdMapping`。它先尝试在当前活跃 threads 中找到相同 `session_id` 的已有 mapping；这说明 session 身份是比 worker 实例更重要的稳定标识。

因此 W069 在加载新 worker 时应确保：

- 同一 session 复用映射 arc。
- fork 分支在发出首个 alias 分配前完成 `fork` 初始化。
- 新 worker 不应重新生成独立 session alias store。

### 连接点三：停止语义与 fork 语义互不破坏

- 停止不影响 `fork` 已写入数据库的历史别名。
- `fork` 也不影响运行中 worker 的 slot 释放顺序。
- 二者通过“外部 session_id + sqlite model_ids + oneshot slot token”三条独立通道协作。

**本节来源**
- [model_id_mapping.rs:13-46](file://codex-rs/core/src/session/model_id_mapping.rs#L13-L46)
- [model_ids.rs:89-104](file://codex-rs/state/src/runtime/model_ids.rs#L89-L104)
- [worker_stop.rs:26-91](file://codex-rs/core/src/session/worker_stop.rs#L26-L91)
- [tasks/mod.rs:559](file://codex-rs/core/src/tasks/mod.rs#L559)

## 故障定位建议

| 现象 | 首要检查位置 | 可能原因 |
|---|---|---|
| `stop_worker` 报不支持 | [worker_stop.rs:58-71](file://codex-rs/core/src/session/worker_stop.rs#L58-L71) | multi_agent_version 不是 `V3`，或 source 不符合受管 worker 条件。 |
| `stop_worker` 长期挂起 | [worker_stop.rs:26-51](file://codex-rs/core/src/session/worker_stop.rs#L26-L51) | 存在未进入 worker slot 的任务，或 task drop 未释放槽位。 |
| `InternalAgentDied` | [worker_stop.rs:44-49](file://codex-rs/core/src/session/worker_stop.rs#L44-L49) | 会话循环先于停止响应退出。 |
| fork 后历史别名解析失败 | [model_ids.rs:89-104](file://codex-rs/state/src/runtime/model_ids.rs#L89-L104) | snapshot 为空；store 初始化失败；或使用了不同于父 session 的 external key。 |
| fork 后新键编号不一致 | [model_ids.rs:106-175](file://codex-rs/state/src/runtime/model_ids.rs#L106-L175) | 新 worker 没有拿到与父 session 相同的 allocator state。 |
| 活动 turn 未被中断 | [sampling_interrupt.rs:81-105](file://codex-rs/core/src/session/sampling_interrupt.rs#L81-L105) | 当前 active turn 不含 sampling interrupt；或 task 引用不存在。 |
| 别名被重复分配 | [model_ids.rs:106-175](file://codex-rs/state/src/runtime/model_ids.rs#L106-L175) | 并发写路径未命中，但 SQLite 事务重复提交可能导致重复 ordinal；日志应指向 `get_or_assign` 事务段。 |

**本节来源**
- [worker_stop.rs:26-91](file://codex-rs/core/src/session/worker_stop.rs#L26-L91)
- [sampling_interrupt.rs:81-105](file://codex-rs/core/src/session/sampling_interrupt.rs#L81-L105)
- [model_ids.rs:89-175](file://codex-rs/state/src/runtime/model_ids.rs#L89-L175)

## 结论

- W067 的 worker 生命周期收尾由 `worker_stop.rs` 主导，核心是“先中断活动 turn，再收敛 WorkerSlots，再认定 worker 可退出”。
- `ensure_stoppable_worker` 明确了可停止 worker 的类型边界，避免对不受管会话暴露停止能力。
- `stop_worker` 既支持正常收敛，也兼容会话终止场景，不会无限持有 oneshort reply sender。
- 模型别名恢复由 `model_id_mapping.rs` 与 `state::SessionModelIdMapping::fork` 共同承载；已验证行为是“对本 session 已有命名空间快照进行 fork 初始化”。
- 与 W069 的衔接重点是：映射必须在 worker 启动早期确定，停止收敛必须先于线程/会话资源销毁，fork 数据与槽位控制应保持两条独立、可观测的路径。