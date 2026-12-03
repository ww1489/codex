# 环境 ID 别名包装 crate

<cite>
**本文引用的文件**
- [codex-rs/environment-id/src/lib.rs](file://codex-rs/environment-id/src/lib.rs)
- [codex-rs/environment-id/Cargo.toml](file://codex-rs/environment-id/Cargo.toml)
- [codex-rs/environment-id/BUILD.bazel](file://codex-rs/environment-id/BUILD.bazel)
- [codex-rs/environment-id/src/environment_id_tests.rs](file://codex-rs/environment-id/src/environment_id_tests.rs)
- [codex-rs/core/src/environment_selection.rs](file://codex-rs/core/src/environment_selection.rs)
- [codex-rs/core/src/context/world_state/environment.rs](file://codex-rs/core/src/context/world_state/environment.rs)
- [codex-rs/core/src/session/model_id_mapping.rs](file://codex-rs/core/src/session/model_id_mapping.rs)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与行为特性](#性能与行为特性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：平台安装与版本定位说明](#附录平台安装与版本定位说明)

## 简介
`codex-environment-id` 是一个位于 `codex-rs/environment-id` 的独立 Rust crate，它把“执行器注册环境 ID”和“会话模型可见的模型环境 ID”解耦为成对实体。其设计目标是：

- 以统一数据模型表示一个环境在运行时使用的注册标识与模型层别名。
- 复用 `codex-utils-model-facing-id` 提供的 `ModelIdKind` 抽象，把持久化、序列化、前后缀校验等通用能力集中到现有工具中。
- 向消费者只暴露精简 API：`EnvironmentIdPair` 以及重新导出的 `ModelEnvironmentId`、`RegisteredEnvironmentId`。
- 通过 `SessionModelIdMapping::get_or_assign` 在 turn 环境中生成并持久化一对 ID，使跨重启和 fork 的同一 executor 获得稳定模型侧别名。

该 crate 不属于 `core`；它是 core 之外的可复用 crate，由 `environment_selection` 和 `context/world_state/environment` 消费。

## 项目结构
`codex-rs/environment-id` 采用标准 Rust crate 布局：

| 路径 | 职责 |
|---|---|
| `src/lib.rs` | 定义 `EnvironmentIdPair`，实现 `ModelIdKind`，重新导出两个 ID 类型，并在测试条件下引入 `environment_id_tests.rs`。 |
| `src/environment_id_tests.rs` | 使用 SQLite、`SessionId`、`SessionModelIdMapping`、`StateRuntime` 验证 pair 在重启后仍可解析出相同实例。 |
| `Cargo.toml` | 声明 crate 名为 `codex-environment-id`，仅依赖 `codex-utils-model-facing-id`；dev-dependencies 覆盖协议、状态、绝对路径、async 测试所需依赖。 |
| `BUILD.bazel` | 通过 workspace 定义的 `codex_rust_crate` 规则暴露 Bazel 目标 `environment-id`。 |

```mermaid
graph TB
    env_id["环境变量 ID 包装 crate<br/>codex-rs/environment-id"]
    core_env_selection["环境选择逻辑<br/>core/src/environment_selection.rs"]
    world_env["世界环境渲染/快照<br/>core/src/context/world_state/environment.rs"]
    mapping["会话模型 ID 映射<br/>core/src/session/model_id_mapping.rs"]

    env_id --> core_env_selection
    env_id --> world_env
    env_id -.-> mapping
```

**图表来源**
- [codex-rs/environment-id/src/lib.rs:1-37](file://codex-rs/environment-id/src/lib.rs#L1-L37)
- [codex-rs/core/src/environment_selection.rs:11-13](file://codex-rs/core/src/environment_selection.rs#L11-L13)
- [codex-rs/core/src/context/world_state/environment.rs:17-18](file://codex-rs/core/src/context/world_state/environment.rs#L17-L18)
- [codex-rs/core/src/session/model_id_mapping.rs:7-22](file://codex-rs/core/src/session/model_id_mapping.rs#L7-L22)

**章节来源**
- [codex-rs/environment-id/src/lib.rs:1-37](file://codex-rs/environment-id/src/lib.rs#L1-L37)
- [codex-rs/environment-id/Cargo.toml:1-23](file://codex-rs/environment-id/Cargo.toml#L1-L23)
- [codex-rs/environment-id/BUILD.bazel:1-6](file://codex-rs/environment-id/BUILD.bazel#L1-L6)
- [codex-rs/environment-id/src/environment_id_tests.rs:1-31](file://codex-rs/environment-id/src/environment_id_tests.rs#L1-L31)

## 核心组件
本节列出 crate 暴露给其他模块的关键数据类型和行为。

| 名称 | 类型 | 作用 | 主要接口或用法 |
|---|---|---|---|
| `RegisteredEnvironmentId` | 重新导出类型 | 表示执行器注册的原始环境 ID。 | 从已选环境的 `environment_id` 构造；也作为 `EnvironmentIdPair` 的 key。 |
| `ModelEnvironmentId` | 重新导出类型 | 表示模型侧可见的环境别名，具备固定前缀和序列化格式。 | 由 `ModelIdKind` 约定前缀；也可直接转换为字符串。 |
| `EnvironmentIdPair` | 自定义结构体 | 把一组 `(RegisteredEnvironmentId, ModelEnvironmentId)` 绑在一起。 | 提供 `registered()` 返回引用，`model()` 返回值；作为 `SessionModelIdMapping` 的类型参数。 |
| `EnvironmentIdPair::MODEL_ID_PREFIX` | 常量 | `ModelEnvironmentId::PREFIX` 的同义常量入口。 | 供 `from_parts` 及外部判断使用前缀使用。 |

关键约束：
- `EnvironmentIdPair` 派生 `Clone`、`Debug`、`PartialEq`、`Eq`、`Hash`，可用于集合键。
- `registered()` 持有对底层注册 ID 的引用，适合快照、排序等只读场景。
- `model()` 直接返回别名，因为别名通常是无额外状态的值类型。
- `ModelIdKind` 实现限定：`Key = RegisteredEnvironmentId`，`Alias = ModelEnvironmentId`，因此别名只由 `key`（注册 ID）推导。

**章节来源**
- [codex-rs/environment-id/src/lib.rs:5-33](file://codex-rs/environment-id/src/lib.rs#L5-L33)

## 架构总览
`EnvironmentIdPair` 不是简单的容器，而是整个“注册 ID → 模型 ID”语义桥接点。下图展示调用链与数据流向：

```mermaid
sequenceDiagram
    participant Selector as "环境选择器"
    participant Snapshot as "回合环境快照"
    participant Mapping as "会话模型 ID 映射"
    participant Persistence as "持久化存储"
    participant World as "世界环境渲染"

    Selector->>Snapshot: 收集 TurnEnvironmentState
    Snapshot->>Mapping: get_or_assign(RegisteredEnvironmentId)
    Mapping->>Persistence: 读取或分配 ModelEnvironmentId
    Persistence-->>Mapping: ModelEnvironmentId
    Mapping-->>Snapshot: EnvironmentIdPair
    Snapshot-->>World: Vec<EnvironmentIdPair>
    World->>World: 按 registered / model 渲染并生成快照
```

**图表来源**
- [codex-rs/core/src/environment_selection.rs:1325-1360](file://codex-rs/core/src/environment_selection.rs#L1325-L1360)
- [codex-rs/core/src/session/model_id_mapping.rs:7-22](file://codex-rs/core/src/session/model_id_mapping.rs#L7-L22)
- [codex-rs/core/src/context/world_state/environment.rs:118-175](file://codex-rs/core/src/context/world_state/environment.rs#L118-L175)

### 运行时职责分工
| 组件 | 职责 |
|---|---|
| `EnvironmentIdPair` | 封装一对 ID，避免上层维护元组或分散字段。 |
| `ModelIdKind` 约束 | 规定 prefix、Key/Alias 类型，并把 `from_parts` 与 ID 解析绑定到一个 crate。 |
| `SessionModelIdMapping` | 在 session 范围内负责生成或复用一个 registered → model 的映射。 |
| `TurnEnvironmentSnapshot` | 捕获本轮 selected environments，并按顺序解析别名。 |
| `EnvironmentsState` / `EnvironmentsSnapshot` | 渲染显示名、序列化和 diff，同时保留 `RegisteredEnvironmentId` 的稳定键。 |

**章节来源**
- [codex-rs/core/src/environment_selection.rs:1325-1360](file://codex-rs/core/src/environment_selection.rs#L1325-L1360)
- [codex-rs/core/src/context/world_state/environment.rs:118-205](file://codex-rs/core/src/context/world_state/environment.rs#L118-L205)

## 详细组件分析

### EnvironmentIdPair 类型设计
`EnvironmentIdPair` 是最小但完整的命名对。它不做网络传输、不处理进程通信，只做概念建模；实际持久化和转换交给 `SessionModelIdMapping` 与 `ModelIdKind`。

```mermaid
classDiagram
    class RegisteredEnvironmentId {
        "从执行器注册的环境 ID 构造"
        "可作为 Key"
    }

    class ModelEnvironmentId {
        "带有前缀的模型可见 ID"
        "可转换为字符串"
    }

    class EnvironmentIdPair {
        +registered() &RegisteredEnvironmentId
        +model() ModelEnvironmentId
    }

    EnvironmentIdPair --> RegisteredEnvironmentId : "包含"
    EnvironmentIdPair --> ModelEnvironmentId : "包含"
```

**图表来源**
- [codex-rs/environment-id/src/lib.rs:7-28](file://codex-rs/environment-id/src/lib.rs#L7-L28)

#### 设计决策
1. **为什么保存 `RegisteredEnvironmentId` 引用而不是拷贝？**  
   快照可能很长且需要维持原始环境选择顺序；`registered()` 避免无意义的重复复制，也保持与输入选择的一致性。
2. **为什么不直接让上层保存元组？**  
   把 pair 放入一个具名类型可以明确表达“这个 tuple 是同一个 environment 的两个视图”，而不是两个无关字符串。
3. **为什么把 `prefix` 放进 `ModelIdKind` 而不是单独常量？**  
   这样别名解析逻辑只需要知道 `ModelIdKind`，不需要了解 `RegisteredEnvironmentId` 的内部表示。

**章节来源**
- [codex-rs/environment-id/src/lib.rs:7-33](file://codex-rs/environment-id/src/lib.rs#L7-L33)

### ModelIdKind 实现与从 parts 构造
```mermaid
flowchart TD
    Start(["从已有注册 ID 和模型别名构造"]) --> ValidatePrefix["确认模型前缀来自 ModelEnvironmentId::PREFIX"]
    ValidatePrefix --> BuildPair["创建 EnvironmentIdPair{registered, model}"]
    BuildPair --> ReturnPair["返回 EnvironmentIdPair"]
```

该流程由 `ModelIdKind` 的 `from_parts` 实现驱动。外部调用方通过 `SessionModelIdMapping` 把 `RegisteredEnvironmentId` 作为 Key，得到对应的 `EnvironmentIdPair`。

**图表来源**
- [codex-rs/environment-id/src/lib.rs:25-33](file://codex-rs/environment-id/src/lib.rs#L25-L33)

**章节来源**
- [codex-rs/environment-id/src/lib.rs:25-33](file://codex-rs/environment-id/src/lib.rs#L25-L33)

### 环境 ID 解析流程
`TurnEnvironmentSnapshot::environment_ids` 是核心触发点。

```mermaid
flowchart TD
    Enter(["进入 environment_ids"]) --> CreateVec["初始化空结果向量"]
    CreateVec --> IterateEnv["按 TurnEnvironmentState 遍历"]
    IterateEnv --> RegisterId["构造 RegisteredEnvironmentId"]
    RegisterId --> GetOrAssign["调用 SessionModelIdMapping.get_or_assign"]
    GetOrAssign --> StoreCheck{"是否已有别名?"}
    StoreCheck -->|是| AddExisting["添加已有 EnvironmentIdPair"]
    StoreCheck -->|否| AssignNew["为新 registration 生成并持久化 Alias"]
    AssignNew --> AddNew["添加新 EnvironmentIdPair"]
    AddExisting --> Next["下一个环境"]
    AddNew --> Next
    Next --> Done(["返回 Vec<EnvironmentIdPair>"])
```

错误路径会转成 `CodexErr::Fatal`，因为环境解析失败会直接影响一轮 agent 执行的上下文可用性。

**图表来源**
- [codex-rs/core/src/environment_selection.rs:1325-1360](file://codex-rs/core/src/environment_selection.rs#L1325-L1360)

**章节来源**
- [codex-rs/core/src/environment_selection.rs:1325-1360](file://codex-rs/core/src/environment_selection.rs#L1325-L1360)

### 渲染与世界状态中的使用方式
在渲染和世界状态快照中，系统需要根据是否处于“每环境上下文”模式来决定显示名称：

- 如果存在 `mapping`，则优先显示模型别名；若没有，则回退到注册 ID。
- 快照仍以保持 `RegisteredEnvironmentId` 为主键，以保证旧版窗口合并补丁和去重行为的稳定性。
- `display_name` 会把可选的 `ModelEnvironmentId` 转为字符串；如果没有模型别名，就显示注册 ID。

```mermaid
flowchart TD
    Begin(["构建 EnvironmentsState"]) --> HasMapping{"是否传入 SessionModelIdMapping?"}
    HasMapping -->|是| CollectIds["收集各环境的 EnvironmentIdPair"]
    HasMapping -->|否| RegisteredIds["仅使用 RegisteredEnvironmentId"]
    CollectIds --> ZipWithState["与渲染状态组合"]
    RegisteredIds --> ZipWithState
    ZipWithState --> Snapshot["生成 EnvironmentsSnapshot"]
    Snapshot --> DisplayName["根据 model_id 决定显示名"]
```

**图表来源**
- [codex-rs/core/src/context/world_state/environment.rs:118-205](file://codex-rs/core/src/context/world_state/environment.rs#L118-L205)
- [codex-rs/core/src/context/world_state/environment.rs:548-555](file://codex-rs/core/src/context/world_state/environment.rs#L548-L555)
- [codex-rs/core/src/context/world_state/environment.rs:557-601](file://codex-rs/core/src/context/world_state/environment.rs#L557-L601)

**章节来源**
- [codex-rs/core/src/context/world_state/environment.rs:118-205](file://codex-rs/core/src/context/world_state/environment.rs#L118-L205)
- [codex-rs/core/src/context/world_state/environment.rs:548-601](file://codex-rs/core/src/context/world_state/environment.rs#L548-L601)

## 依赖关系分析

### Crate 内依赖
crate 只有一个运行期依赖：`codex-utils-model-facing-id`。所有持久化、存储、协议细节都由上层 crate 提供。

```mermaid
graph LR
    codex_environment_id["codex-environment-id"]
    codex_utils_model_facing_id["codex-utils-model-facing-id"]
    codex_protocol["codex-protocol (仅 dev)"]
    codex_state["codex-state (仅 dev)"]
    codex_utils_absolute_path["codex-utils-absolute-path (仅 dev)"]
    tokio["tokio (仅 dev)"]
    pretty_assertions["pretty_assertions (仅 dev)"]

    codex_environment_id --> codex_utils_model_facing_id
    codex_environment_id -.dev.-> codex_protocol
    codex_environment_id -.dev.-> codex_state
    codex_environment_id -.dev.-> codex_utils_absolute_path
    codex_environment_id -.dev.-> tokio
    codex_environment_id -.dev.-> pretty_assertions
```

**图表来源**
- [codex-rs/environment-id/Cargo.toml:1-23](file://codex-rs/environment-id/Cargo.toml#L1-L23)

**章节来源**
- [codex-rs/environment-id/Cargo.toml:1-23](file://codex-rs/environment-id/Cargo.toml#L1-L23)

### 向上依赖
| 消费者 | 如何消费 |
|---|---|
| `environment_selection.rs` | 导入 `EnvironmentIdPair`、`RegisteredEnvironmentId`，并通过 `SessionModelIdMapping::get_or_assign` 解析别名。 |
| `context/world_state/environment.rs` | 导入 `ModelEnvironmentId`、`RegisteredEnvironmentId`，用于渲染环境和生成快照。 |
| `core/src/session/model_id_mapping.rs` | 不直接导入本 crate，但创建和管理 `SessionModelIdMapping`，最终影响 `EnvironmentIdPair` 的持久化行为。 |

```mermaid
graph TB
    Provider["codex-environment-id"]
    ConsumerA["core/environment_selection"]
    ConsumerB["core/context/world_state/environment"]
    ConsumerC["core/session/model_id_mapping"]

    Provider --> ConsumerA
    Provider --> ConsumerB
    ConsumerC --> Provider
```

**图表来源**
- [codex-rs/core/src/environment_selection.rs:11-13](file://codex-rs/core/src/environment_selection.rs#L11-L13)
- [codex-rs/core/src/context/world_state/environment.rs:17-18](file://codex-rs/core/src/context/world_state/environment.rs#L17-L18)
- [codex-rs/core/src/session/model_id_mapping.rs:7-22](file://codex-rs/core/src/session/model_id_mapping.rs#L7-L22)

**章节来源**
- [codex-rs/core/src/environment_selection.rs:11-13](file://codex-rs/core/src/environment_selection.rs#L11-L13)
- [codex-rs/core/src/context/world_state/environment.rs:17-18](file://codex-rs/core/src/context/world_state/environment.rs#L17-L18)
- [codex-rs/core/src/session/model_id_mapping.rs:7-22](file://codex-rs/core/src/session/model_id_mapping.rs#L7-L22)

## 性能与行为特性
- **解析复杂度：** `TurnEnvironmentSnapshot::environment_ids` 是 O(n) 线性扫描，每个环境调用一次 `get_or_assign`。这是合理的，因为环境数量通常较少。
- **顺序稳定性：** `registered_ids` 和后续 `environment_ids` 都保持 `TurnEnvironmentState` 的顺序，从而保证子线程和保存历史不会重排 root 环境。
- **对象大小：** `EnvironmentIdPair` 只是两个 ID 字段的封装；其内存开销接近直接存储两个 ID，而语义清晰性更高。
- **持久化：** 别名本身由 `ModelEnvironmentId` 决定，具体持久化由 `SessionModelIdMapping` 和其内部 store 负责；crate 层不直接访问磁盘。
- **并发安全：** crate 自身不含共享可变状态；并发相关安全性交给上层 runtime 和 `SessionModelIdMapping`。

[本节为一般性分析，不涉及具体代码片段]

## 故障排查指南

### 常见问题
| 现象 | 可能原因 | 处理方法 |
|---|---|---|
| 重启后同一 executor 出现新的模型 ID | `SessionModelIdMapping` 未加载到上次分配的映射，或使用了不同 session/thread store。 | 检查 `StateRuntime::init` 配置、session id 和 thread store 是否正确继承。 |
| 渲染名称突然变长 | 启用了模型 ID 显示，而别名字符串长度超过原注册 ID。 | 检查模型环境别名的命名策略和日志输出格式。 |
| 环境解析抛 Fatal 错误 | `SessionModelIdMapping::get_or_assign` 返回了非恢复性错误。 | 查看上游 store 的错误信息；通常与 session storage 初始化或写入失败有关。 |

### 测试定位参考
测试 `session_resolves_the_same_environment_pair_after_restart` 覆盖了以下关键分支：
1. 新建临时 home。
2. 用 `SqliteConfig::new_for_testing` 建立测试数据库。
3. 用 `SessionId::new()` 创建 session。
4. 用 `RegisteredEnvironmentId::new("remote")` 创建固定注册 ID。
5. 首次调用 `get_or_assign` 获得 `EnvironmentIdPair`。
6. drop 旧 mapping 模拟退出。
7. 重新初始化 `StateRuntime`。
8. 再次创建 `SessionModelIdMapping`，断言获取到相同的 pair。

如果这条测试失败，应重点检查 SQLite 目录、session id、store 初始化逻辑和 `ModelIdKind` 的前缀一致性。

**章节来源**
- [codex-rs/environment-id/src/environment_id_tests.rs:1-31](file://codex-rs/environment-id/src/environment_id_tests.rs#L1-L31)
- [codex-rs/core/src/environment_selection.rs:1345-1355](file://codex-rs/core/src/environment_selection.rs#L1345-L1355)

## 结论
`codex-environment-id` 是一个轻量但关键的解耦层。它没有重复实现环境管理、进程启动或网络能力，而是把“执行器端注册 ID”与“模型端可见别名”的关系显式化。这使得：

- `environment_selection` 可以专注于选择和准备 turn 环境；
- `world_state/environment` 可以专注于渲染、快照和兼容性；
- `SessionModelIdMapping` 与 `codex-state` 专注持久化语义；
- 测试可以稳定验证“同一 executor 在重启后解析出相同 pair”。

这一分离降低了核心模块之间关于 ID 语义的耦合度，也为未来扩展别名策略提供了边界清晰的切入点。

[本节为总结，不涉及具体代码片段]

## 附录：平台安装与版本定位说明

针对系统架构设计文档 W004、W005 和平台安装指南 W039、W042，建议在相关页面增加如下说明：

- `EnvironmentIdPair` 及其别名包装 crate 的位置是 `codex-rs/environment-id`，**不是**任何 `core` 下的旧位置。
- 该 crate 属于 core 之外的可复用 crate，主要被 `core/environment_selection` 与 `core/context/world_state/environment` 使用。
- 它的 Bazel target 为 `//codex-rs/environment-id:environment-id`，Cargo crate 名为 `codex-environment-id`。
- 运行时只依赖 `codex-utils-model-facing-id`；测试阶段才依赖 `codex-protocol`、`codex-state`、`tokio` 等开发依赖。
- 新增或修改 platform/install 脚本时，不要把 `environment-id` crate 错误地当作 core 子 crate 描述；它应作为独立的 Rust workspace member 列出。

[本节为操作指引，不涉及具体代码片段]