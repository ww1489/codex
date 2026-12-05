# Turn 元数据提取与缓存

<cite>
**本文档引用的文件**
- [mod.rs](file://codex-rs/app-server/src/turn_metadata.rs)
- [worker.rs](file://codex-rs/app-server/src/turn_metadata/worker.rs)
- [schema.rs](file://codex-rs/app-server/src/turn_metadata/schema.rs)
- [cache_tests.rs](file://codex-rs/app-server/src/turn_metadata/cache_tests.rs)
- [extractors/mod.rs](file://codex-rs/app-server/src/turn_metadata_extractors/mod.rs)
- [web_search.rs](file://codex-rs/app-server/src/turn_metadata_extractors/web_search.rs)
- [v2/turn_metadata.rs](file://codex-rs/app-server-protocol/src/protocol/v2/turn_metadata.rs)
- [lib.rs](file://codex-rs/app-server/src/lib.rs)
- [thread_state.rs](file://codex-rs/app-server/src/thread_state.rs)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言

Turn 元数据提取与缓存子系统是 app-server 端新增的独立模块，用于从已存储的 Turn（回合）项顺序中提取 **v2 格式**的搜索结果：搜索查询、已访问 URL、结果链接（含可选标题）。其核心设计目标有三点：

- **一次性事务持久化**：将提取得到的“事实”（facts）记录与已消费的 history position 写入同一个 SQLite 事务，保证提取结果和消费位置一致。
- **重启恢复**：通过 `rollout + turn_id` 的唯一键与 `position` 字段实现幂等推进，进程重启后可以从断点继续，不会重复提取或混入不同快照的结果。
- **客户端可导出**：以协议类型向外暴露，供客户端按需拉取该 Turn 的元数据页面。

此外，子系统提供了 **unsupported 标记**机制：当某个输入条目无法被当前 extractor 支持时，会记录一条 payload 为 `NULL` 的事实，使该 Turn 在读取侧表现为“不可用”，同时保留索引以便后续支持新格式后能平滑过渡。

本文档面向具有一定技术背景的读者，但不强制要求熟悉 Rust 实现细节；读者可通过文中给出的源路径快速定位源码。

## 项目结构

Turn 元数据子系统由 `app-server` crate 中的 `turn_metadata` 模块与其配套的 `turn_metadata_extractors` 子模块共同组成，并以独立的 v2 协议定义对外暴露。文件组织方式如下：

- `turn_metadata.rs`：缓存门面、SQLite 初始化、事务型批处理入口。
- `turn_metadata/schema.rs`：表结构与用户版本常量。
- `turn_metadata/worker.rs`：在后台阻塞任务上解码、提取、序列化事实。
- `turn_metadata/cache_tests.rs`：端到端的缓存恢复与冲突测试。
- `turn_metadata_extractors/mod.rs`：按条目类型分发的提取器入口，定义格式版本号。
- `turn_metadata_extractors/web_search.rs`：WebSearch 条目的具体事实收集逻辑。
- `app-server-protocol/.../protocol/v2/turn_metadata.rs`：客户端可见的协议结构。

```mermaid
graph TB
    subgraph "app-server"
        TM["turn_metadata.rs<br/>TurnCache / CacheWriter"]
        SCHEMA["schema.rs<br/>SCHEMA 常量"]
        WORKER["worker.rs<br/>extract_item_metadata"]
        EXTRACTORS["extractors/mod.rs<br/>FORMAT 常量 + extract()"]
        WS["extractors/web_search.rs<br/>collect()"]
    end
    subgraph "app-server-protocol"
        PROTO["v2/turn_metadata.rs<br/>ThreadTurnMetadataRecord"]
    end
    subgraph "外部依赖"
        THREAD_STORE["codex_thread_store<br/>TurnItem / TurnItemBatch"]
        STATE["codex_state<br/>SqliteConfig / SqlitePoolWriteExt"]
    end
    TM --> SCHEMA
    TM --> WORKER
    TM --> THREAD_STORE
    TM --> STATE
    WORKER --> EXTRACTORS
    EXTRACTORS --> WS
    EXTRACTORS --> PROTO
    PROTO --> WS
```

**图表来源**
- [mod.rs:1-157](file://codex-rs/app-server/src/turn_metadata.rs#L1-L157)
- [schema.rs:1-19](file://codex-rs/app-server/src/turn_metadata/schema.rs#L1-L19)
- [worker.rs:1-34](file://codex-rs/app-server/src/turn_metadata/worker.rs#L1-L34)
- [extractors/mod.rs:1-35](file://codex-rs/app-server/src/turn_metadata_extractors/mod.rs#L1-L35)
- [web_search.rs:1-44](file://codex-rs/app-server/src/turn_metadata_extractors/web_search.rs#L1-L44)
- [v2/turn_metadata.rs:1-33](file://codex-rs/app-server-protocol/src/protocol/v2/turn_metadata.rs#L1-L33)

**章节来源**
- [lib.rs:156-158](file://codex-rs/app-server/src/lib.rs#L156-L158)

## 核心组件

本小节介绍参与 Turn 元数据提取与缓存的关键类型及其职责。

| 组件 | 所属文件 | 职责 |
| --- | --- | --- |
| `TurnCache` | `turn_metadata.rs` | 缓存门面，持有 `SqliteConfig` 与惰性初始化的 `OnceCell<CacheWriter>`，提供 `writer()` 获取写入句柄。 |
| `CacheWriter` | `turn_metadata.rs` | 封装 `SqlitePool`，提供 `delete`、`position`、`extract_batch` 三个对外方法。 |
| `Contribution` | `turn_metadata.rs` | 单条 Turn Item 的提取贡献：`ordinal`、`item_id`、JSON 字符串形式的 `records`（可为 `null`）。 |
| `extract_item_metadata` | `worker.rs` | 在阻塞线程池中解码 JSON、调用提取器、过滤并返回 `Contribution` 列表。 |
| `extract` / `FORMAT` | `extractors/mod.rs` | 按条目类型分发到具体 extractor，维护向后兼容的格式位标志。 |
| `collect` | `extractors/web_search.rs` | 把 WebSearch 动作与结果扁平化为若干 `ThreadTurnMetadataRecord::WebSearch`。 |
| `ThreadTurnMetadataRecord` / `ThreadTurnMetadataWebSearch` / `ThreadTurnSearchLink` | `v2/turn_metadata.rs` | 客户端可见的元数据结构。 |
| `SCHEMA` | `schema.rs` | 建表语句，包含 `turns` 与 `facts` 两张表以及 `unsupported` 索引。 |

**章节来源**
- [mod.rs:14-20](file://codex-rs/app-server/src/turn_metadata.rs#L14-L20)
- [worker.rs:10-33](file://codex-rs/app-server/src/turn_metadata/worker.rs#L10-L33)
- [extractors/mod.rs:14-31](file://codex-rs/app-server/src/turn_metadata_extractors/mod.rs#L14-L31)
- [web_search.rs:12-43](file://codex-rs/app-server/src/turn_metadata_extractors/web_search.rs#L12-L43)
- [v2/turn_metadata.rs:7-32](file://codex-rs/app-server-protocol/src/protocol/v2/turn_metadata.rs#L7-L32)
- [schema.rs:1-19](file://codex-rs/app-server/src/turn_metadata/schema.rs#L1-L19)

## 架构总览

整体数据流分为三个阶段：**解析 → 提取 → 落库**。

1. 上游传入 `Vec<TurnItem>`（来自 `codex_thread_store::TurnItem`），由 `extract_item_metadata` 在 `spawn_blocking` 中执行。
2. 每条 item 被反序列化为 `ThreadItemPayload`，再交给 `extract` 分发；目前仅 `WebSearch` 支持，其余不支持的类型会返回 `None`，从而成为 unsupported。
3. 提取结果经 `serde_json` 编码为 JSON 字符串，连同 `ordinal`、`item_id` 一起作为 `Contribution` 返回。
4. `CacheWriter::extract_batch` 在 `begin_immediate` 事务里：先通过带条件的 `INSERT ... ON CONFLICT ... DO UPDATE` 幂等更新 `turns.position`；若冲突则直接返回 `None` 拒绝本批次；否则逐条执行 `Contribution::replace` 删除旧 ordinal 记录并把 `records` 展开成多行 `facts`；最后提交事务。

```mermaid
sequenceDiagram
    participant Up as "上游调用方"
    participant TW as "CacheWriter"
    participant WT as "worker::extract_item_metadata"
    participant EX as "extractors::extract"
    participant DB as "SQLite 事务"

    Up->>TW: "extract_batch(rollout, turn_id, expected, batch)"
    TW->>WT: "spawn_blocking(items)"
    WT->>WT: "serde_json::from_str(ThreadItemPayload)"
    WT->>EX: "extract(payload, in_summary)"
    EX-->>WT: "Option<Records>"
    WT-->>TW: "Vec<Contribution>"
    TW->>DB: "BEGIN IMMEDIATE"
    TW->>DB: "INSERT turns ... WHERE ?5 IS (SELECT position ...)"
    alt "位置冲突"
        DB-->>TW: "None"
        TW-->>Up: "Ok(None) 拒绝本批次"
    else "位置合法"
        DB-->>TW: "turn.id"
        loop "每个 contribution"
            TW->>DB: "DELETE facts WHERE turn=? AND ordinal=?"
            TW->>DB: "INSERT facts ... json_each(records)"
        end
        TW->>DB: "COMMIT"
        TW-->>Up: "Ok(Some(position))"
    end
```

**图表来源**
- [mod.rs:97-157](file://codex-rs/app-server/src/turn_metadata.rs#L97-L157)
- [worker.rs:12-33](file://codex-rs/app-server/src/turn_metadata/worker.rs#L12-L33)
- [extractors/mod.rs:19-31](file://codex-rs/app-server/src/turn_metadata_extractors/mod.rs#L19-L31)
- [web_search.rs:12-43](file://codex-rs/app-server/src/turn_metadata_extractors/web_search.rs#L12-L43)

## 详细组件分析

### 缓存门面与事务管理（`TurnCache` / `CacheWriter`）

`TurnCache` 是一个轻量包装器，内部通过 `OnceCell<CacheWriter>` 惰性创建唯一写入者。`writer()` 会：

- 基于 `sqlite.home()` 拼接文件名 `turn_metadata_1.sqlite`；
- 以读写模式打开 `SqlitePool`；
- 开启 `begin_immediate` 事务检查是否已初始化（比较 `PRAGMA user_version` 与 `FORMAT`）；
- 未初始化时执行 `schema::SCHEMA` + `PRAGMA user_version=FORMAT` 完成建表与版本登记，然后提交。

`CacheWriter` 对外暴露三个方法：

| 方法 | 行为 |
| --- | --- |
| `delete(rollout)` | 仅删除指定 rollout 下所有 `turns` 行（级联删除对应 `facts`）。 |
| `position(rollout, turn_id)` | 查询并返回当前记录的 `position`，不存在返回 `None`。 |
| `extract_batch(rollout, turn_id, expected, batch)` | 核心入口：位置预判 → 异步提取 → 事务原子落库。 |

`expected` 参数是关键保护：若 `previous >= batch.position`，说明本批次不是最新的，直接返回 `None`，避免竞争 Worker 混入过时快照。

**章节来源**
- [mod.rs:24-96](file://codex-rs/app-server/src/turn_metadata.rs#L24-L96)

#### 批处理位置判定流程图

```mermaid
flowchart TD
    Start(["extract_batch 入口"]) --> CheckExpected{"expected >= batch.position?"}
    CheckExpected -->|是| ReturnNone["返回 None 拒绝本批次"]
    CheckExpected -->|否| Spawn["spawn_blocking 提取贡献"]
    Spawn --> BeginTx["BEGIN IMMEDIATE"]
    BeginTx --> UpsertTurns["INSERT/UPDATE turns<br/>WHERE position 匹配"]
    UpsertTurns --> GotTurn{"是否插入成功?"}
    GotTurn -->|否| CommitNoop["无需提交"]
    CommitNoop --> ReturnNone
    GotTurn -->|是| LoopContrib["遍历每个 Contribution"]
    LoopContrib --> DelOld["DELETE facts WHERE turn+ordinal"]
    DelOld --> InsertFacts["json_each(records) 展开为多行"]
    InsertFacts --> More{"还有贡献?"}
    More -->|是| LoopContrib
    More -->|否| Commit["COMMIT 事务"]
    Commit --> ReturnPos["返回 Some(batch.position)"]
```

**图表来源**
- [mod.rs:97-157](file://codex-rs/app-server/src/turn_metadata.rs#L97-L157)

### 异步提取工作器（`worker`）

`worker::extract_item_metadata` 负责把 `Vec<TurnItem>` 的提取工作搬到阻塞线程池，避免占用 async runtime。对每条 item：

1. `serde_json::from_str::<ThreadItemPayload>` 解码 JSON，失败则静默忽略；
2. 取得 `id()`，空 ID 会被上游提取器丢弃；
3. 调用 `extract(p, item.in_summary)`，并对结果做大小约束：要么只有一条事实，要么 `item_id.len() <= 256`；
4. 构造 `Contribution { ordinal, item_id, records }`，其中 `records` 为 `serde_json::to_string(&records)?`，失败即返回错误。

这种“限制单次 ID 体积”的设计保证了即使某条 item 产生大量事实，也不会让单个 `item_id` 的键值膨胀。

**章节来源**
- [worker.rs:1-34](file://codex-rs/app-server/src/turn_metadata/worker.rs#L1-L34)

### 提取器分发（`extractors::mod`）

`extractors/mod.rs` 定义了：

- `FORMAT: i64 = 2048`：每个可扩展的 extractor 贡献一个位，用于向前兼容的格式判断；
- `extract(item, in_summary)`：空 id 直接返回 `None`；`UserMessage` 仅在 `in_summary` 且全为纯文本时被跳过；`Reasoning` 仅在 summary 全部为空时被跳过；`Sleep` 被跳过；其他未知条目返回 `None`（即 unsupported）。

**章节来源**
- [extractors/mod.rs:1-35](file://codex-rs/app-server/src/turn_metadata_extractors/mod.rs#L1-L35)

### WebSearch 提取器（`extractors/web_search.rs`）

`collect(search, records)` 根据 `search.action` 分支产出多条 `ThreadTurnMetadataRecord::WebSearch`：

| action 变体 | 产出行为 |
| --- | --- |
| `Search { query, queries }` | 先用主 `query` 产出一条（携带首个查询作为 `queries[0]`），随后逐一为其余 `queries` 各产出一条，`query` 置 `None`。 |
| `OpenPage { url }` / `FindInPage { url, .. }` | 产出一条 `viewed_url` 为 `url` 的记录。 |
| `Other` 或 `None` | 退化为使用 `search.query` 作为唯一查询。 |
| `results` | 每个含 `url` 的结果都产出一条单独记录，携带 `url` 与可选 `title`。 |

注意 `queries.unwrap_or_default().into_iter()` 会消费迭代器，因此第一个元素已被取出，后续 for 循环从第二个开始；这解释了为何首条记录的 `queries` 只有一个元素。

**章节来源**
- [web_search.rs:1-44](file://codex-rs/app-server/src/turn_metadata_extractors/web_search.rs#L1-L44)

### 协议定义（`v2/turn_metadata.rs`）

协议层定义了客户端可见的结构：

- `ThreadTurnMetadataWebSearch`：含 `query`（仅在 item 第一条记录存在）、`queries` 数组、`viewed_url`、`links`；
- `ThreadTurnMetadataRecord`：`#[serde(tag = "type")]` 枚举，当前仅有 `WebSearch`；
- `ThreadTurnSearchLink`：`url` + 可选 `title`。

所有结构都实现了 `JsonSchema` 并使用 `TS` 宏向 `v2/` 导出 TypeScript 声明。

**章节来源**
- [v2/turn_metadata.rs:1-33](file://codex-rs/app-server-protocol/src/protocol/v2/turn_metadata.rs#L1-L33)

### 存储 Schema（`schema.rs`）

`SCHEMA` 常量包含两条表的 DDL 与一个条件索引：

| 表/索引 | 字段 | 说明 |
| --- | --- | --- |
| `turns` | `id` INTEGER PRIMARY KEY | 自增主键。 |
| | `rollout` TEXT NOT NULL | 回滚/会话前缀。 |
| | `turn_id` TEXT NOT NULL | 回合标识。 |
| | `position` INTEGER NOT NULL | 已消费的 history position。 |
| | `final_agent_ordinal` INTEGER | 最后 agent 序号。 |
| | `UNIQUE(rollout, turn_id)` | 唯一约束。 |
| `facts` | `turn` INTEGER NOT NULL REFERENCES turns(id) ON DELETE CASCADE | 外键级联。 |
| | `ordinal` INTEGER NOT NULL | 原始 item 序号。 |
| | `fact_index` INTEGER NOT NULL | 同一 item 内事实编号。 |
| | `item_id` TEXT | 来源 item 的 id。 |
| | `payload` BLOB | JSON 事实串，`NULL` 表示 unsupported。 |
| | `PRIMARY KEY(turn, ordinal, fact_index)` | 组合主键。 |
| `unsupported` | `CREATE INDEX ... WHERE payload IS NULL` | 仅对 unsupported 事实建立索引。 |

`turns` 表的 `unique(rollout,turn_id)` 保证了相同 `(rollout, turn_id)` 只会更新 `position` 而不会产生重复行。

**章节来源**
- [schema.rs:1-19](file://codex-rs/app-server/src/turn_metadata/schema.rs#L1-L19)

### 单元测试（`cache_tests`）

`cache_tests.rs` 覆盖两个关键场景：

1. **restarted_worker_replaces_search_facts_and_rejects_a_stale_batch**：构建临时 `TempDir`，用 `SqliteConfig::new_for_testing` 指向它；创建 `TurnCache`，写入 position=1 的第一个批次；随后重建 `TurnCache`（模拟重启）并通过 `position(rollout, "turn")` 验证得到 `Some(1)`；再以 `after` 为 `expected` 写入 position=2 的新批次，验证查询结果为 `"updated"`；最后用**旧 writer** `first` 再次尝试 position=2 的批次，断言返回 `None`（被拒绝）。末尾通过 `delete(rollout)` 校验 `position` 变为 `None`。

测试还借助 raw SQL `SELECT json_extract(CAST(payload AS TEXT),'$.queries[0]') FROM facts` 验证事实内容，体现 `payload` 确实是可解析的 JSON 串。

**章节来源**
- [cache_tests.rs:1-55](file://codex-rs/app-server/src/turn_metadata/cache_tests.rs#L1-L55)

### 与其他模块的协作

- `turn_metadata` 通过 `lib.rs` 注册为 `mod turn_metadata;` 和 `mod turn_metadata_extractors;`。
- `thread_state.rs` 暴露 `active_turn_metadata_snapshot()`，上层请求处理器据此构建活跃 Turn 的元数据快照。
- `config_processor.rs` 中涉及 `web_search` 能力与 `allowed_web_search_modes`，属于配置层面的开关，与提取逻辑解耦。

**章节来源**
- [lib.rs:156-158](file://codex-rs/app-server/src/lib.rs#L156-L158)
- [thread_state.rs:245-247](file://codex-rs/app-server/src/thread_state.rs#L245-L247)

## 依赖关系分析

下图展示了 `turn_metadata` 各模块之间的依赖方向。注意依赖是自顶向下的单向图，未发现循环依赖。

```mermaid
graph LR
    TURN["turn_metadata.rs"]
    WRK["worker.rs"]
    SCH["schema.rs"]
    EXT["extractors/mod.rs"]
    WS["extractors/web_search.rs"]
    PRO["v2/turn_metadata.rs"]
    TS["thread_state.rs"]
    LIB["lib.rs"]
    STORE["codex_thread_store"]
    STATE["codex_state"]
    PROTO["codex_app_server_protocol"]

    TURN --> SCH
    TURN --> WRK
    TURN --> STORE
    TURN --> STATE
    WRK --> EXT
    WRK --> TURN
    EXT --> WS
    EXT --> PRO
    WS --> PRO
    TURN -.->|"导出"| LIB
    TS -.->|"调用 snapshot"| TURN
```

**图表来源**
- [mod.rs:1-157](file://codex-rs/app-server/src/turn_metadata.rs#L1-L157)
- [worker.rs:1-34](file://codex-rs/app-server/src/turn_metadata/worker.rs#L1-L34)
- [schema.rs:1-19](file://codex-rs/app-server/src/turn_metadata/schema.rs#L1-L19)
- [extractors/mod.rs:1-35](file://codex-rs/app-server/src/turn_metadata_extractors/mod.rs#L1-L35)
- [web_search.rs:1-44](file://codex-rs/app-server/src/turn_metadata_extractors/web_search.rs#L1-L44)
- [v2/turn_metadata.rs:1-33](file://codex-rs/app-server-protocol/src/protocol/v2/turn_metadata.rs#L1-L33)

**章节来源**
- [lib.rs:156-158](file://codex-rs/app-server/src/lib.rs#L156-L158)

## 性能考量

- **阻塞式提取**：所有 JSON 解码、反序列化和 `extract` 都在 `spawn_blocking` 中执行，不阻塞事件循环，适合频繁小批量的提取任务。
- **一次事务写入**：`extract_batch` 内所有 `DELETE` + `INSERT` 处于同一个 `BEGIN IMMEDIATE` 事务，减少 I/O 往返与锁竞争。
- **位置预判提前短路**：`expected.is_some_and(|p| p >= batch.position)` 判断在开事务前就返回 `None`，避免无谓的事务开销。
- **ID 体积上限**：`filter(|facts| facts.len() <= 1 || item_id.len() <= 256)` 限制了单条 item 产生的额外键空间。
- **幂等更新**：`ON CONFLICT ... DO UPDATE SET` 配合 `WHERE ?5 IS (SELECT position ...)` 确保只有位置完全匹配的批次才会生效，避免并发写入导致的乱序覆盖。
- **只读查询走 `retry_on_sqlite_busy`**：`position` 等读取路径统一重试 busy 状态，提高高并发下的可用性。

上述特性均见诸源码，可结合 [mod.rs:70-157](file://codex-rs/app-server/src/turn_metadata.rs#L70-L157) 与 [worker.rs:12-33](file://codex-rs/app-server/src/turn_metadata/worker.rs#L12-L33) 进一步阅读。

## 故障排查指南

| 现象 | 可能原因 | 排查建议 |
| --- | --- | --- |
| 调用 `position` 始终返回 `None` | 尚未写入过任何批次，或调用 `delete(rollout)` 清除了记录 | 确认是否先成功调用过 `extract_batch` 并返回了 `Some(position)`。 |
| `extract_batch` 返回 `None` | `expected >= batch.position` 位置冲突，或冲突检测导致插入失败 | 检查传入的 `expected` 是否与数据库中该 `(rollout, turn_id)` 的行一致；确认没有多个 worker 使用同一个 `expected`。 |
| 读取到的 `payload` 为 `NULL` | 该条 input 的 type 不被当前 extractor 支持，进入 unsupported 分支 | 查看 `extract` 的分发分支，确认条目类型是否已被支持；可通过 `unsupported` 索引统计。 |
| 重启后提取位置未恢复 | `format` 不匹配或未迁移 | 检查 `PRAGMA user_version` 是否等于 `FORMAT`（2048），未匹配时会重新建表。 |
| 测试断言失败 | 使用了旧 writer 与新 writer 交叉操作 | 遵循缓存测试中“先 restart + 读取 position，再用 after 写新批次”的顺序；不要用旧 writer 写同 position。 |

相关代码位置：

- 位置冲突与拒绝逻辑：[mod.rs:105-115](file://codex-rs/app-server/src/turn_metadata.rs#L105-L115)
- unsupported 插入：[mod.rs:140-152](file://codex-rs/app-server/src/turn_metadata.rs#L140-L152)
- 数据库 schema 与索引：[schema.rs:5-18](file://codex-rs/app-server/src/turn_metadata/schema.rs#L5-L18)
- 缓存恢复与冲突测试：[cache_tests.rs:10-55](file://codex-rs/app-server/src/turn_metadata/cache_tests.rs#L10-L55)

**章节来源**
- [mod.rs:70-152](file://codex-rs/app-server/src/turn_metadata.rs#L70-L152)
- [schema.rs:5-18](file://codex-rs/app-server/src/turn_metadata/schema.rs#L5-L18)
- [cache_tests.rs:10-55](file://codex-rs/app-server/src/turn_metadata/cache_tests.rs#L10-L55)

## 结论

Turn 元数据提取与缓存子系统围绕“幂等、事务性、可恢复”三条主线设计：

- 通过 `position` + `(rollout, turn_id)` 唯一约束实现幂等推进；
- 通过 `BEGIN IMMEDIATE` 单一事务把 position 与 facts 的写入绑定在一起；
- 通过 `expected` 参数阻断并发快照混合；
- 通过 unsupported payload 与 `user_version`/`FORMAT` 保障向后兼容与平滑演进。

其对外暴露的 v2 协议结构简洁明确，适合客户端按 Turn 粒度拉取搜索查询、已访问 URL 与结果链接。对于新增 extractor，只需在 `extractors/mod.rs` 的 `extract` 中添加匹配分支并更新 `FORMAT`，即可在保持现有事务与索引语义不变的前提下扩展能力。

**章节来源**
- [mod.rs:1-157](file://codex-rs/app-server/src/turn_metadata.rs#L1-L157)
- [extractors/mod.rs:1-35](file://codex-rs/app-server/src/turn_metadata_extractors/mod.rs#L1-L35)
- [v2/turn_metadata.rs:1-33](file://codex-rs/app-server-protocol/src/protocol/v2/turn_metadata.rs#L1-L33)