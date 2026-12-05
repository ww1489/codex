# 上传音频转录与 Guardian review 集成

<cite>
**本文引用的文件**   
- [audio_transcript_provider.rs](file://codex-rs/core/src/context/audio_transcript_provider.rs)
- [audio_transcript_capture.rs](file://codex-rs/core/src/session/audio_transcript_capture.rs)
- [audio_transcript_capture_tests.rs](file://codex-rs/core/src/session/audio_transcript_capture_tests.rs)
- [session mod.rs](file://codex-rs/core/src/session/mod.rs)
- [history_rejected_audio.rs](file://codex-rs/core/src/context_manager/history_rejected_audio.rs)
- [history.rs](file://codex-rs/core/src/context_manager/history.rs)
- [scenarios_audio_file_tests.rs](file://codex-rs/core/tests/suite/scenarios_audio_file_tests.rs)
</cite>

## 目录
1. [概述](#概述)
2. [端到端调用流程](#端到端调用流程)
3. [核心组件](#核心组件)
4. [转录缺失、拒绝音频与错误边界](#转录缺失拒绝音频与错误边界)
5. [Guardian approval review 集成](#guardian-approval-review-集成)
6. [测试与快照契约](#测试与快照契约)
7. [依赖关系分析](#依赖关系分析)
8. [性能与实现注意事项](#性能与实现注意事项)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 概述

该功能为 Codex Core 提供“线程级上传音频转录”能力：主机在用户提交 typed-user-input 前预加载录音转录，Core 在把用户消息进入历史记录时以 `file_id` 查找转录文本，并将转录附加到响应条目元数据中。

Guardian approval review 从同一历史元数据读取 `file_audio_transcripts`，从而对包含受控录音的请求进行审核。已经由模型提供方明确拒绝的音频不会失败整个输入，而是被跳过；非拒绝音频若缺少转录则立即报错。这样既能保证必需录音信息到达审查上下文，又能避免过期或不可用附件阻塞后续请求。

## 端到端调用流程

用户消息经过会话层准备、转录捕获、历史记录写入，最终在 Guardian 审核阶段生成可见上下文。

```mermaid
sequenceDiagram
    participant Host as "主机"
    participant Session as "会话记录入口"
    participant Capture as "转录捕获函数"
    participant Provider as "AudioTranscriptProvider"
    participant History as "上下文与历史记录"
    participant Guardian as "Guardian 审核"

    Host->>Session: "提交带 input_audio file_id 的用户消息"
    Session->>Capture: "prepare_conversation_items_for_history 之后处理"
    Capture->>Provider: "按 file_id 查询转录"
    Provider-->>Capture: "返回 Arc&lt;str&gt; 或空值"
    Capture->>Capture: "跳过 rejected_file_ids<br/>去重已有转录"
    Capture-->>Session: "写入 envelope.metadata.file_audio_transcripts"
    Session->>History: "record_prepared_items"
    History-->>Guardian: "提交审核上下文"
    Guardian-->>Host: "基于转录和音频引用生成审核结果"
```

**图表来源**   
- [session mod.rs:6524-6550](file://codex-rs/core/src/session/mod.rs#L6524-L6550)
- [audio_transcript_capture.rs:11-39](file://codex-rs/core/src/session/audio_transcript_capture.rs#L11-L39)
- [audio_transcript_provider.rs:10-29](file://codex-rs/core/src/context/audio_transcript_provider.rs#L10-L29)

该流程的关键约束是：只有已准备的 `user_envelope`、仍含有待处理音频、且当前 Core 线程携带 `AudioTranscriptProvider` 扩展时，才会执行转录捕获。随后捕获失败会先尝试撤回实时转交，再向上抛出错误；成功后才继续写入历史记录。

**本节来源**   
- [session mod.rs:6510-6570](file://codex-rs/core/src/session/mod.rs#L6510-L6570)

## 核心组件

### AudioTranscriptProvider

`AudioTranscriptProvider` 代表单个 Core 线程可读取的宿主音频转录缓存。它只暴露一个同步方法 `get_transcript_for_file_id(file_id)`，返回值类型为 `Option<Arc<str>>`。

设计意图如下：

| 关注点 | 当前实现 |
|---|---|
| 职责边界 | 只做键值查找，不解析音频、不授权、不决定大小限制 |
| 宿主责任 | 主机负责预加载、获取、缓存、授权及转录尺寸上限 |
| Core 责任 | 在允许用户输入时按 `file_id` 同步读入转录，并原样持久化到历史元数据 |
| 数据结构 | 使用 `Arc<str>`，减少多线程历史记录中的拷贝成本 |
| 并发 | 闭包类型要求 `Send + Sync + 'static`，可在任务间共享 |

```mermaid
classDiagram
    class AudioTranscriptProvider {
        -get : Box~Fn(&str) -> Option<Arc<str>>~
        +new(get) Self
        +get_transcript_for_file_id(file_id) Option~Arc<str>~
    }
```

**图表来源**   
- [audio_transcript_provider.rs:10-29](file://codex-rs/core/src/context/audio_transcript_provider.rs#L10-L29)

**本节来源**   
- [audio_transcript_provider.rs:1-29](file://codex-rs/core/src/context/audio_transcript_provider.rs#L1-L29)

### 转录捕获函数

`capture_user_audio` 位于 Core 会话模块内部，是转录收集与 Guardian 元数据的衔接点。其逻辑为：

1. 遍历 `envelope.item.file_audio_ids()` 中的文件型音频标识。
2. 跳过 `rejected_file_ids` 中的 ID。
3. 跳过 `envelope.metadata.file_audio_transcripts` 已存在的键。
4. 通过 provider 查找转录，找不到时用错误上下文包装为 `io::Error`。
5. 将成功项合并进 `metadata.file_audio_transcripts`。

```mermaid
flowchart TD
    Start["开始处理 ResponseItemEnvelope"] --> GetIds["获取 item.file_audio_ids()"]
    GetIds --> FilterIds{"需要过滤的文件 ID"}
    FilterIds --> Rejected{"属于 rejected_file_ids？"}
    Rejected -->|是| SkipRejected["跳过该项"]
    Rejected -->|否| AlreadyPresent{"metadata 中已有转录？"}
    AlreadyPresent -->|是| SkipDuplicate["跳过重复转录"]
    AlreadyPresent -->|否| Lookup["调用 get_transcript_for_file_id"]
    Lookup --> Found{"provider 返回文本？"}
    Found -->|否| Fail["返回转录不完整错误"]
    Found -->|是| Collect["保存 file_id 与转录"]
    SkipRejected --> Collect
    SkipDuplicate --> Collect
    Collect --> Merge["合并到 metadata.file_audio_transcripts"]
    Merge --> End["结束"]
```

**图表来源**   
- [audio_transcript_capture.rs:11-39](file://codex-rs/core/src/session/audio_transcript_capture.rs#L11-L39)

**本节来源**   
- [audio_transcript_capture.rs:1-45](file://codex-rs/core/src/session/audio_transcript_capture.rs#L1-L45)

## 转录缺失、拒绝音频与错误边界

### 非拒绝音频缺失行为

单元测试明确断言：当用户消息包含 `input_audio` 且 provider 对所有文件返回 `None` 时，`capture_user_audio` 必须失败，错误消息为转录不完整。该测试覆盖的是“每个非拒绝录音都必须成功解析”的强契约。

因此，对于未被识别为拒绝的录音，Core 不允许静默降级到没有转录的历史记录。

### 拒绝音频的行为

拒绝判定不在 `capture_user_audio` 中重新计算，而是在会话提交环节取得历史记录中的 `rejected_audio_file_ids`，再传给捕获函数。

`history_rejected_audio.rs` 维护以下关键行为：

| 场景 | 行为 |
|---|---|
| 提供方返回无效音频错误 | 从提交的响应项目中提取带 `file_id` 的 `InputAudio` |
| 只有一个文件型音频 | 直接认定为可疑目标 |
| 存在多个候选 | 优先选择尚未被 `AcceptedFileAudio` 接受的新文件 |
| 同时混入内联音频、工具输出音频或文件图片 | 视为歧义源，不轻易单举 |
| 加密压缩检查点无已知明文证明 | 放弃精确归因 |
| 已通过确认机制的 ID | 不再作为新的待定拒绝音频 |

这使后续历史投影能够移除或保留正确的音频引用，而原始 `file_audio_transcripts` 元数据仍然随历史保存，可用于审计与评分。

```mermaid
flowchart TD
    Request["模型提供方错误"] --> Extract["提取所有 InputAudio 来源"]
    Extract --> Categorize{"来源分类"}
    Categorize -->|"文件类型"| FileId["记录 file_id"]
    Categorize -->|"内联音频"| Compete["标记音频冲突"]
    Categorize -->|"工具输出文件音"| CompeteFile["标记音频与文件冲突"]
    Categorize -->|"文件图片"| FileConflict["标记文件冲突"]
    FileId --> Decide["是否存在唯一可归属 file_id"]
    Decide -->|是| RejectCandidate["登记被拒绝 audio file_id"]
    Decide -->|否| Ambiguous["保持为未知或歧义错误"]
    RejectCandidate --> Project["从请求投影中移除该引用"]
    Project --> KeepMetadata["保留其他转录和历史元数据"]
```

**图表来源**   
- [history_rejected_audio.rs:1-180](file://codex-rs/core/src/context_manager/history_rejected_audio.rs#L1-L180)

**本节来源**   
- [audio_transcript_capture_tests.rs:1-29](file://codex-rs/core/src/session/audio_transcript_capture_tests.rs#L1-L29)
- [history_rejected_audio.rs:1-180](file://codex-rs/core/src/context_manager/history_rejected_audio.rs#L1-L180)

## Guardian approval review 集成

转录进入 `ResponseItemEnvelope.metadata.file_audio_transcripts` 后，会在上下文快照和审核相关上下文中成为可用事实。主测试用例演示了这一完整链路：

1. 主机传入 `AudioTranscriptProvider`，使其能根据 `file_audio` 返回转录文本。
2. 首次请求中包含 `file_audio`，Core 在历史记录中追加该转录。
3. Guardian 收到带有转录的第一次审核上下文。
4. 由于上游录音不可用，模型提供方返回 `file_id` 无效错误。
5. `SubmittedFileAudio` 将该音频纳入拒绝集合。
6. 后续第二次请求跳过转录抓取，审核上下文中不再包含该录音内容。
7. 对比两个 `guardian` 子代理请求，第一个包含转录正文，第二个不包含。

```mermaid
sequenceDiagram
    participant Test as "音频场景测试"
    participant Session as "Core 会话"
    participant Review as "Guardian 子代理请求"
    participant Store as "请求历史快照"

    Test->>Session: "提交录音 file_audio"
    Session->>Store: "写入 file_audio_transcripts"
    Session->>Review: "第一次 Guardian 审核请求"
    Note over Review: "请求体包含转录"
    Session->>Store: "记录提供方拒绝的 file_id"
    Test->>Session: "再次提交同一录音"
    Session->>Review: "第二次 Guardian 审核请求"
    Note over Review: "已从历史中跳过已拒绝转录"
```

**图表来源**   
- [scenarios_audio_file_tests.rs:18-146](file://codex-rs/core/tests/suite/scenarios_audio_file_tests.rs#L18-L146)
- [history.rs:1-120](file://codex-rs/core/src/context_manager/history.rs#L1-L120)

审核快照命名为 `all__suite__scenarios__audio_file__recorded_audio_transcript_reaches_guardian`，用于稳定验证：

- 录音转录出现在第一次 Guardian 审核请求中；
- 录音到期或缺失后被正确跳过；
- 后续请求不恢复被拒绝音频的转录内容。

**本节来源**   
- [scenarios_audio_file_tests.rs:18-146](file://codex-rs/core/tests/suite/scenarios_audio_file_tests.rs#L18-L146)

## 测试与快照契约

| 测试与契约 | 验证重点 |
|---|---|
| `requires_every_non_rejected_user_audio_transcript` | 任一非拒绝音频未找到转录时报错，错误消息固定 |
| `recorded_audio_transcript_reaches_guardian` | 主机转录进入第一次 Guardian review，过期后进入第二次审核时被省略 |
| `uploaded_audio_survives_follow_up_and_resume` | 音频 `file_id` 在后续对话和冷重启中持续保留 |
| 转录快照契约 | 稳定核对转录是否到达 Guardian 审核历史 |

测试还显示 provider 可以在构建测试时通过线程扩展注入，无需修改 Core 内部历史结构；转录文本使用 `Arc<str>`，避免重复复制。

**本节来源**   
- [audio_transcript_capture_tests.rs:1-29](file://codex-rs/core/src/session/audio_transcript_capture_tests.rs#L1-L29)
- [scenarios_audio_file_tests.rs:18-146](file://codex-rs/core/tests/suite/scenarios_audio_file_tests.rs#L18-L146)

## 依赖关系分析

Core 中涉及该功能的直接调用链如下。

```mermaid
graph TB
    SessionMod["会话记录入口"] --> Capture["capture_user_audio"]
    Capture --> Provider["AudioTranscriptProvider"]
    Capture --> Envelope["ResponseItemEnvelope.metadata"]
    SessionMod --> HistoryManager["ContextManager.history"]
    HistoryManager --> Rejected["history_rejected_audio"]
    Rejected --> ReviewRequest["Guardian 审核请求"]
    Envelope --> Snapshot["Guardian 历史快照"]
    Snapshot --> ReviewRequest
```

**图表来源**   
- [session mod.rs:6510-6570](file://codex-rs/core/src/session/mod.rs#L6510-L6570)
- [audio_transcript_capture.rs:1-45](file://codex-rs/core/src/session/audio_transcript_capture.rs#L1-L45)
- [history_rejected_audio.rs:1-180](file://codex-rs/core/src/context_manager/history_rejected_audio.rs#L1-L180)
- [history.rs:1-120](file://codex-rs/core/src/context_manager/history.rs#L1-L120)

主要依赖关系说明：

- `session/mod.rs` 是唯一在用户输入准入阶段主动调用 `capture_user_audio` 的位置。
- `audio_transcript_capture` 是内部模块，仅对外部 `AudioTranscriptProvider` 与 `ResponseItemEnvelope` 产生依赖。
- `history_rejected_audio` 不提供转录文本，但维护拒绝音频的身份信息和投影逻辑。
- `history.rs` 管理审核模式、历史版本与审核上下文生成，使转录能够进入 Guardian 审核环境。
- 测试代码依赖快照工具与 mock 服务器，用于比对真实请求体中的转录片段。

**本节来源**   
- [session mod.rs:6510-6570](file://codex-rs/core/src/session/mod.rs#L6510-L6570)
- [history.rs:1-120](file://codex-rs/core/src/context_manager/history.rs#L1-L120)

## 性能与实现注意事项

转录本身是同步查找，因此其代价主要来自宿主缓存访问而非音视频解码。Core 不做转录尺寸限制，所以：

- 主机应在缓存前控制转录体积。
- `Arc<str>` 可降低历史记录写入时的拷贝。
- 重复 ID 和已处理转录会被捕获函数跳过。
- 拒绝音频不参与转录获取，可减少对异常附件的额外等待。
- 录制历史采用追加式设计，被拒绝音频的排除发生在投影层面，不影响已完成条目的历史存储。

此外，`RecordedAudioProvider` 等外部类型可通过会话扩展注入，使测试和运行时都能在不改动历史结构的条件下完成集成。

[本节为通用性能说明，不直接分析新增具体源文件]

## 故障排查指南

| 现象 | 可能原因 | 处理方式 |
|---|---|---|
| 输入进入录制后立即失败，错误提示转录不完整 | 某个非拒绝 `file_id` 对应的转录为空 | 修复主机转录加载，确保所有必填录音在 admission 前就绪 |
| 历史中包含转录，但审核上下文没有转录 | 提供方已拒绝该 `file_id` | 这是预期行为；后续请求应跳过该音频 |
| 多次请求中旧转录仍然存在 | 该 `file_id` 未被判定为拒绝 | 检查 `AcceptedFileAudio` 和提供方错误来源是否正确 |
| Guardian 第一个请求包含转录，第二个请求遗漏 | 录音已过期并被识别为拒绝 | 这是正常降级路径 |
| 无法区分哪个音频导致错误 | 请求中存在多个文件音频、内联音频或文件图片 | 消除混合来源，使系统可归属到单一文件音频 |
| 历史记录无法重建转录 | 历史只保存转录元数据，实际音频或主机缓存可能不可恢复 | 不要假设转录可在完全离线环境中恢复 |

如果问题集中在转录缺失，应优先检查主机 provider 的实现：

1. 是否在提交用户输入前完成预加载。
2. 是否对所有非拒绝 `file_id` 返回一致结果。
3. 是否正确缓存并复用相同 `file_id`。
4. 是否对转录大小做了合理限制。
5. 是否与历史记录中的拒绝音频集合保持一致。

**本节来源**   
- [audio_transcript_capture_tests.rs:1-29](file://codex-rs/core/src/session/audio_transcript_capture_tests.rs#L1-L29)
- [history_rejected_audio.rs:1-180](file://codex-rs/core/src/context_manager/history_rejected_audio.rs#L1-L180)

## 结论

上传音频转录与 Guardian 审核集成的核心结论是：转录采集发生在用户输入准入后的历史记录边界，通过独立的 `AudioTranscriptProvider` 将转录元数据附加到响应信封；非拒绝音频缺失会阻断输入，而已拒绝音频则被安全跳过。拒绝判定由历史层的 `SubmittedFileAudio` 及其投影逻辑承担，确保错误只归属于可信的文件音频引用。

这种分层使三个目标得以平衡：

- 主机拥有转录生命周期与大小策略；
- Core 保持最小职责，只做同步查找和元数据保存；
- Guardian 审核上下文可获得稳定的录音转录事实，同时在附件失效后自动降级。

[本节为总结性内容，不直接分析特定源文件]