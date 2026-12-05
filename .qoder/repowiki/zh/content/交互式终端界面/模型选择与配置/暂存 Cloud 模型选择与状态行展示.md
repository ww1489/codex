# 暂存 Cloud 模型选择与状态行展示

<cite>
**本文档引用的文件**
- [model_defaults.rs](file://codex-rs/tui/src/app/model_defaults.rs)
- [provider.rs](file://codex-rs/tui/src/app/provider.rs)
- [statusline_picker.rs](file://codex-rs/tui/src/app/statusline_picker.rs)
- [realtime_settings.rs](file://codex-rs/tui/src/app/realtime_settings.rs)
- [event_dispatch.rs](file://codex-rs/tui/src/app/event_dispatch.rs)
- [config_persistence.rs](file://codex-rs/tui/src/app/config_persistence.rs)
- [descriptor.rs](file://codex-rs/tui/src/statusline_provider/descriptor.rs)
- [discovery.rs](file://codex-rs/tui/src/statusline_provider/discovery.rs)
- [app_command.rs](file://codex-rs/tui/src/app_command.rs)
- [model_popups.rs](file://codex-rs/tui/src/chatwidget/model_popups.rs)
- [session_model_selection.rs](file://codex-rs/tui/src/chatwidget/session_model_selection.rs)
- [backend_banner_fallback.rs](file://codex-rs/tui/src/app/backend_banner_fallback.rs)
- [startup.rs](file://codex-rs/tui/src/app/startup.rs)
- [new_session.rs](file://codex-rs/tui/src/app/new_session.rs)
- [daybreak.rs](file://codex-rs/tui/src/app/daybreak.rs)
- [startup_launch.rs](file://codex-rs/tui/src/app_server_session/startup_launch.rs)
- [models_manager_models_json](file://codex-rs/models-manager/models.json)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

本文档聚焦于 Codex TUI 中「Cloud 模型的暂存选择」以及与之相关的状态行展示机制。所谓「暂存」，指的是：用户在已经打开的 Cloud 会话中选择一个新的 Cloud 模型与推理 effort 后，该选择仅在当前会话内生效，不会写入全局默认配置；而本地（非 Cloud）线程中的模型与 effort 变更才会通过 `apply_default_model_selection` 持久化为默认值。

本文验证的需求要点如下，并与仓库实际实现逐条对齐：

| 需求 | 仓库实现现状 | 说明 |
| --- | --- | --- |
| 选择变化后立即更新状态行、终端标题与 status-line JSON | 部分实现存在：调用 `refresh_status_surfaces()` 与 `sync_service_tier_commands()`，但未发现独立的 status-line JSON 刷新路径 | `refresh_status_surfaces` 位于聊天组件内部，负责刷新状态表面；具体 JSON 字段由下游状态行渲染器消费 |
| `/model` 缺省参数使用暂存模型解析 | 已实现：`select_session_model` 对服务层的模型匹配检查使用传入的 model + effort | Cloud 模式下的 preset 查找会忽略 effort 为 None 的情形 |
| 不同模型的 service-tier 元数据在暂存显示中省略 | 已实现：`session_model_confirmation` 显式接受 `service_tier: Option<&str>`，为空时不追加速度后缀 | Cloud 确认消息以 `for this session only` 结尾，不含 tier |
| `/status` 仍绑定已接受的模型 | 未直接命中；该行为属于服务端协议语义，TUI 仅转发 thread 设置变更 | TUI 通过 `thread_settings_update_supported` 与服务端协商模型切换能力 |

整体而言，暂存 Cloud 模型选择的完整链路为：用户触发 `/model` 或高级推理弹窗 → 事件分发路由到 `select_session_model` → 在 Cloud 模式下校验 preset → 调用 `stage_cloud_model_selection` → 通知 UI 刷新状态表面并追加信息提示；非 Cloud 模式下则走本地默认值持久化与线程设置同步流程。

## 项目结构

以下图展示 Cloud 模型选择涉及的主要模块及其交互方向。

```mermaid
graph TB
    subgraph "TUI 应用入口"
        MAIN["main.rs<br/>应用启动与主循环"]
        EVENT["event_dispatch.rs<br/>事件分发"]
        APP["app/model_defaults.rs<br/>模型选择与持久化"]
        CONFIG["app/config_persistence.rs<br/>reasoning_label_for / on_update_reasoning_effort"]
    end

    subgraph "聊天组件"
        CHAT["chatwidget<br/>current_model / set_model / sync_service_tier_commands / refresh_status_surfaces"]
        MODELPOPUP["chatwidget/model_popups.rs<br/>模型弹窗"]
        SELECTION["chatwidget/session_model_selection.rs<br/>select_session_model_action"]
    end

    subgraph "Cloud 与状态行"
        SESSION["app_server_session<br/>ThreadParamsMode::Cloud / stage_cloud_model_selection"]
        STATUSLINEPICKER["statusline_picker.rs<br/>open_statusline_picker / finish_statusline_discovery"]
        DESCR["statusline_provider/descriptor.rs<br/>StatuslineProvider"]
        DISC["statusline_provider/discovery.rs<br/>refresh_statusline_providers"]
    end

    MAIN --> EVENT
    EVENT --> APP
    EVENT --> CONFIG
    APP --> CHAT
    CHAT --> MODELPOPUP
    MODELPOPUP --> SELECTION
    SELECTION --> EVENT
    EVENT --> SESSION
    APP --> SESSION
    CHAT --> STATUSLINEPICKER
    STATUSLINEPICKER --> DISC
    DISC --> DESCR
```

**图表来源**
- [event_dispatch.rs:2560-2884](file://codex-rs/tui/src/app/event_dispatch.rs#L2560-L2884)
- [model_defaults.rs:1-272](file://codex-rs/tui/src/app/model_defaults.rs#L1-L272)
- [config_persistence.rs:1120-1205](file://codex-rs/tui/src/app/config_persistence.rs#L1120-L1205)
- [statusline_picker.rs:1-325](file://codex-rs/tui/src/app/statusline_picker.rs#L1-L325)
- [descriptor.rs:1-68](file://codex-rs/tui/src/statusline_provider/descriptor.rs#L1-L68)
- [discovery.rs:1-115](file://codex-rs/tui/src/statusline_provider/discovery.rs#L1-L115)

**本节来源**
- [event_dispatch.rs:2560-2884](file://codex-rs/tui/src/app/event_dispatch.rs#L2560-L2884)
- [model_defaults.rs:1-272](file://codex-rs/tui/src/app/model_defaults.rs#L1-L272)

## 核心组件

### model_defaults.rs —— 暂存模型选择与持久化的统一入口

该文件定义了 `App` 上的两个关键方法：

- `apply_default_model_selection`：当设置所有者为本地（非 Server）时，用于把模型与 effort 应用到聊天组件、同步活跃线程的模型/推理设置，并最终写入默认配置文件。它还会通过 `active_thread_model_setting_update_params` 检查是否存在待处理的权限变更，若有则短路返回。
- `persist_default_model_selection`：构造 `build_model_selection_edits` 并通过 `write_config_batch` 写入配置。成功时输出带 reasoning label 的信息消息；失败时格式化错误并追加错误消息。

此外还有两个内部辅助：

- `select_session_model`：真正的模型选择调度点。Cloud 分支与非 Cloud 分支在此分派。
- `session_model_confirmation`：构建“本会话仅生效”的确认消息，其中明确处理了 `service_tier` 为空时的省略策略。

值得注意的是，`select_session_model` 在 Cloud 分支中调用了 `app_server.stage_cloud_model_selection(thread_id, preset, effort)`，随后立即执行 `sync_service_tier_commands()` 与 `refresh_status_surfaces()`，这正是状态行刷新的触发点。

**本节来源**
- [model_defaults.rs:15-87](file://codex-rs/tui/src/app/model_defaults.rs#L15-L87)
- [model_defaults.rs:89-185](file://codex-rs/tui/src/app/model_defaults.rs#L89-L185)
- [model_defaults.rs:252-272](file://codex-rs/tui/src/app/model_defaults.rs#L252-L272)

### provider.rs —— 提供商浏览与编辑视图

该模块负责列出、详情查看与编辑模型提供商，包含 `Catalog`、`Event` 枚举，以及加载、加载完成、详情、编辑、写入等事件的处理。它与暂存模型选择的关联在于：模型选择弹窗（`model_popups.rs`）最终可能通过事件分发回到 `select_session_model`，而 provider 列表本身并不直接修改 Cloud 会话模型。

**本节来源**
- [provider.rs:1-120](file://codex-rs/tui/src/app/provider.rs#L1-L120)

### statusline_picker.rs —— 状态行提供商选择器

该模块维护 `StatuslinePicker` 结构体，管理后端、线程、选中项、可用提供商集合以及离线标识，并提供：

- `open_statusline_picker`：校验自定义状态行是否启用、记录指标、收集已选提供商、发起异步 discover worker。
- `finish_statusline_discovery`：合并所有 discovery update，记录失败服务器、按标题排序、注入警告、替换选择视图。
- `choose_statusline_provider`：将选择落盘为 `StatusLineSelection`，保存成功后关闭选择器、抑制按键、释放 picker 引用。
- `statusline_picker_for`：根据 scan id 与 backend、thread 有效性做保护性裁剪。

其测试路径指向 `statusline_picker_tests.rs`。

**本节来源**
- [statusline_picker.rs:1-120](file://codex-rs/tui/src/app/statusline_picker.rs#L1-L120)
- [statusline_picker.rs:140-200](file://codex-rs/tui/src/app/statusline_picker.rs#L140-L200)
- [statusline_picker.rs:201-325](file://codex-rs/tui/src/app/statusline_picker.rs#L201-L325)

### realtime_settings.rs —— 实时语音偏好持久化

该模块负责音频设备、声道、账户语音设置的持久化。其 `persist_realtime_audio` 会在保存失败、有效值被覆盖、以及有效值等于新值三种情况下分别输出 error/info 消息，并尝试用 `ConfigEditsBuilder` 写回用户层。该模块与暂存模型选择无直接耦合，但其 `add_error_message` / `add_info_message` 的调用约定是 TUI 通用反馈样式的一部分。

**本节来源**
- [realtime_settings.rs:1-120](file://codex-rs/tui/src/app/realtime_settings.rs#L1-L120)
- [realtime_settings.rs:120-211](file://codex-rs/tui/src/app/realtime_settings.rs#L120-L211)

### event_dispatch.rs —— 事件分发与选择路由

这是模型选择进入应用的主分流点，关键路径包括：

- `ApplyModelSelection { model, effort }`：若 `ThreadSettingsOwner::Server`（即 Cloud），调用 `select_session_model(..., service_tier = None)`；否则走 `apply_default_model_selection`。
- `ApplyAdvancedReasoning { model, effort }`：同样先判断 settings owner，Cloud 下直接调 `select_session_model` 并附加 sparkle 模型选择回调。
- `OpenPlanReasoningScopePrompt { model, effort }`：Cloud 下同样路由至 `select_session_model`。

这些分支保证了 Cloud 与非 Cloud 两条路径在同一个入口汇聚，避免重复的状态同步逻辑。

**本节来源**
- [event_dispatch.rs:2560-2590](file://codex-rs/tui/src/app/event_dispatch.rs#L2560-L2590)
- [event_dispatch.rs:2790-2884](file://codex-rs/tui/src/app/event_dispatch.rs#L2790-L2884)

## 架构总览

下面的时序图描述了从用户输入到 Cloud 会话暂存模型生效的完整过程。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant ChatWidget as "聊天组件"
    participant EventDispatch as "事件分发"
    participant ModelDefaults as "model_defaults"
    participant Session as "AppServerSession"
    participant Config as "config_persistence"

    User->>ChatWidget: 输入 /model gpt-5.6-terra --reasoning high
    ChatWidget->>EventDispatch: AppEvent::ApplyModelSelection(model, effort)
    alt ThreadSettingsOwner::Server (Cloud)
        EventDispatch->>ModelDefaults: select_session_model(...)
        ModelDefaults->>ModelDefaults: active_thread_model_setting_update_params()
        ModelDefaults->>Session: stage_cloud_model_selection(thread_id, preset, effort)
        Session-->>ModelDefaults: Ok(dropped_tier) / Err
        ModelDefaults->>ChatWidget: sync_service_tier_commands()
        ModelDefaults->>ChatWidget: refresh_status_surfaces()
        ModelDefaults->>ChatWidget: add_info_message("... for this session only")
    else 非 Cloud
        EventDispatch->>ModelDefaults: apply_default_model_selection(...)
        ModelDefaults->>Config: persist_model_defaults(build_model_selection_edits)
        ModelDefaults->>ChatWidget: set_model / set_reasoning_effort
        ModelDefaults->>ChatWidget: add_info_message("Model changed to ...")
    end
```

**图表来源**
- [event_dispatch.rs:2560-2590](file://codex-rs/tui/src/app/event_dispatch.rs#L2560-L2590)
- [model_defaults.rs:15-87](file://codex-rs/tui/src/app/model_defaults.rs#L15-L87)
- [model_defaults.rs:89-185](file://codex-rs/tui/src/app/model_defaults.rs#L89-L185)

## 详细组件分析

### Cloud 模型选择流程

```mermaid
flowchart TD
    Start(["select_session_model 入口"]) --> CheckMode{"ThreadParamsMode == Cloud ?"}
    CheckMode -->|是| HasThread{"存在活跃且匹配的 thread_id ?"}
    HasThread -->|否| ShowError["追加错误消息：请先打开 Cloud 对话"]
    HasThread -->|是| FindPreset["按 model + effort 在 catalog 中查找 preset"]
    FindPreset --> PresetOk{"preset 合法且非 luna_reserve ?"}
    PresetOk -->|否| SpeedError["追加错误消息：请选择支持的模型与速率"]
    PresetOk -->|是| StageCall["调用 stage_cloud_model_selection"]
    StageCall --> StageOk{"stage 成功 ?"}
    StageOk -->|是| Refresh["sync_service_tier_commands()<br/>refresh_status_surfaces()<br/>add_info_message(...)"]
    StageOk -->|否| AccountError["追加错误消息：Cloud 账户已变更"]
    CheckMode -->|否| BuildParams["构造 active_thread_model_setting_update_params"]
    BuildParams --> SendUpdate["send_model_settings_update / send_thread_settings_update"]
    SendUpdate --> UpdateUI["set_model / set_reasoning_effort / set_plan_mode_reasoning_effort"]
    UpdateUI --> ConfirmMsg["append session_model_confirmation 消息"]
```

**图表来源**
- [model_defaults.rs:89-185](file://codex-rs/tui/src/app/model_defaults.rs#L89-L185)
- [model_defaults.rs:201-251](file://codex-rs/tui/src/app/model_defaults.rs#L201-L251)

#### Cloud 分支关键约束

1. **前置条件**：必须处于 `ThreadParamsMode::Cloud`，且 `chat_widget.thread_id()` 必须与 `active_thread_id()` 一致，否则提示用户先打开 Cloud 对话。
2. **Preset 校验**：要求模型名匹配、effort 为 None 或与预设的 `default_reasoning_effort` / `supported_reasoning_efforts` 之一一致，且不能是 `MODEL_SPECIALTY_CYBER`。
3. **luna_reserve 特殊处理**：当传入了 `service_tier` 或者模型等于 `LUNA_RESERVE_MODEL` 时，`filter` 拒绝该 preset，转而出错提示。
4. **级联失效**：`stage_cloud_model_selection` 可能返回被丢弃的 tier，此时会将 `"priority"` 归一化为 `"fast"` 并输出警告。

#### 非 Cloud 分支关键约束

1. 若模型发生变化则重建模型设置参数；若仅 effort 变化则使用 `active_thread_reasoning_setting_update_params`。
2. 当存在 pending permission change 且被 `reject_pending_permission_change()` 拒绝时提前返回。
3. 若未开启 thread/settings/update 支持且设置所有者为 Server，报告 TUI 不支持变更。
4. 当旧 app server 不支持设置更新时，fallback 使用默认的 `SERVICE_TIER_DEFAULT_REQUEST_VALUE`。

**本节来源**
- [model_defaults.rs:89-185](file://codex-rs/tui/src/app/model_defaults.rs#L89-L185)
- [model_defaults.rs:201-251](file://codex-rs/tui/src/app/model_defaults.rs#L201-L251)

### reasoning_label_for 与确认消息

`reasoning_label_for` 定义在 `config_persistence.rs` 中，其行为规则为：

- 模型名以 `codex-auto-` 开头时返回 `None`，从而省略 effort 标签；
- 其他情况统一交给 `reasoning_label` 转换，其中 `None` 与 `ReasoningEffortConfig::None` 都映射为 `"default"`。

`session_model_confirmation` 在此基础上拼接三层信息：

1. 固定前缀 `Model changed to <model>`
2. 若 `reasoning_label_for` 有返回值则拼接 effort 标签
3. 若传入了 `service_tier`，则把 `default` 值映射为 `standard`，`ServiceTier::Fast.request_value()` 映射为 `fast`，其余原样透传；为空时省略该项
4. 末尾追加 ` for this session only`

由于 Cloud 分支在调用 `session_model_confirmation` 时传的是 `service_tier.as_deref()`（来自 `select_session_model` 的参数，通常为空），因此 Cloud 暂存确认消息不会包含 speed 元数据，符合“不同模型的 service-tier 元数据在暂存显示中省略”的要求。

**本节来源**
- [config_persistence.rs:1139-1148](file://codex-rs/tui/src/app/config_persistence.rs#L1139-L1148)
- [model_defaults.rs:252-272](file://codex-rs/tui/src/app/model_defaults.rs#L252-L272)

### 状态行选择器与 discover 流

```mermaid
classDiagram
    class StatuslinePicker {
        +Uuid id
        +BackendId backend
        +Option~ThreadId~ thread
        +Option~ProviderId~ selected
        +Vec~StatuslineProvider~ providers
        +bool offline
        +Option~AbortOnDropHandle~ worker
        +provider(id) Provider
        +choose(id) SelectionKeyAction
        +provider_row(id, provider) SelectionItem
        +view(initial_idx) SelectionViewParams
        +applies_to(thread, backend) bool
    }

    class DiscoveryUpdate {
        <<enumeration>>
        +Server(McpServerName, Result~Vec~StatuslineProvider~~)
        +InventoryFailed(ProviderLookupError)
    }

    class StatuslineProvider {
        +ProviderId id
        +String title
        +Option~String~ plugin_label
        +String uri
        +Option~PluginId~ plugin_id
        +from_tool(server, plugin_id, tool) StatuslineProvider
    }

    StatuslinePicker --> StatuslineProvider : "持有多个"
    StatuslinePicker --> DiscoveryUpdate : "生成"
    StatuslineProvider ..> McpToolName : "使用工具名构造"
```

**图表来源**
- [statusline_picker.rs:20-120](file://codex-rs/tui/src/app/statusline_picker.rs#L20-L120)
- [discovery.rs:20-50](file://codex-rs/tui/src/statusline_provider/discovery.rs#L20-L50)
- [descriptor.rs:12-68](file://codex-rs/tui/src/statusline_provider/descriptor.rs#L12-L68)

discover 流的关键语义：

- 使用 `LOOKUP_TIMEOUT` 作为整体超时，并用 `INVENTORY_HEAD_START`（2 秒）延迟已知服务器的 named lookup。
- 最大并发探测数 `MAX_CONCURRENT_PROBES` 为 4。
- 当 inventory 翻页完成后，会把 remaining queued/probes 全部发成 `TimedOut` 结果，保证上层不会无限等待。
- 上层 `finish_statusline_discovery` 会统计失败服务器（最多记录 4 条）、累计跳过数量，并在详情页中给出汇总原因。

**本节来源**
- [discovery.rs:1-115](file://codex-rs/tui/src/statusline_provider/discovery.rs#L1-L115)
- [statusline_picker.rs:201-325](file://codex-rs/tui/src/app/statusline_picker.rs#L201-L325)

### /model 命令参数与 service_tier 推导

`app_command.rs` 中定义的多处命令签名均包含 `service_tier: Option<Option<String>>` 字段，即存在“显式设为 null”与“未传”两种语义区分。`select_session_model` 的非 Cloud 分支在收到 `Some(Some(tier))` 时直接使用上层传入值，否则调用 `service_tier_resolution::service_tier_update_for_core` 依据当前 config、feature flag、模型与 catalog 推导默认值。

**本节来源**
- [app_command.rs:145-160](file://codex-rs/tui/src/app_command.rs#L145-L160)
- [app_command.rs:253-297](file://codex-rs/tui/src/app_command.rs#L253-L297)

### 相关测试定位

- `model_defaults_tests.rs`：覆盖 `session_model_selection_preserves_defaults_and_updates_active_thread`、`standard_speed_selection_falls_back_for_older_app_servers`、`cloud_ultrafast_toggle_updates_the_conversation_on_admission` 等场景，断言线程设置更新后的 `(model, effort, service_tier)` 三元组，以及持久化后新建会话恢复为原默认值。
- `providers` 相关测试位于 `provider.rs` 同模块；`realtime_start` 相关快照位于 `realtime_handoff_e2e.rs` 及其 snapshot 目录。
- 新增的 snap 路径包括 `codex_tui__app__tests__model_defaults__session_only_model_confirmation.snap`、`overridden_model_defaults.snap`、`service_tier_default_save_error.snap`，对应“仅本会话”确认消息、被覆盖警告与保存失败的错误消息。

**本节来源**
- [model_defaults_tests.rs:1-200](file://codex-rs/tui/src/app/tests/model_defaults_tests.rs#L1-L200)

## 依赖关系分析

```mermaid
graph LR
    MD["model_defaults.rs"] --> ED["event_dispatch.rs"]
    MD --> CP["config_persistence.rs"]
    MD --> SMT["app_server_session.rs"]
    ED --> CP
    SP["statusline_picker.rs"] --> DISP["statusline_provider/discovery.rs"]
    SP --> DESC["statusline_provider/descriptor.rs"]
    SP --> CMD["app_command.rs"]
    MP["chatwidget/model_popups.rs"] --> MD
    SMS["chatwidget/session_model_selection.rs"] --> MP
```

**图表来源**
- [model_defaults.rs:1-15](file://codex-rs/tui/src/app/model_defaults.rs#L1-L15)
- [statusline_picker.rs:1-15](file://codex-rs/tui/src/app/statusline_picker.rs#L1-L15)

耦合要点：

- `model_defaults.rs` 同时依赖 `event_dispatch.rs` 作为调用入口，并依赖 `config_persistence.rs` 的 reasoning label 与 reasonin efforst 更新函数。
- `statusline_picker.rs` 与 `statusline_provider/*` 呈单向依赖，避免反向引入导致循环。
- 模型弹窗链 `model_popups.rs → session_model_selection.rs → model_defaults.rs` 是一条独立于 `/model` 命令的弹出式选择通道，两者最终收敛到同一 `select_session_model` 入口。

**本节来源**
- [model_defaults.rs:1-15](file://codex-rs/tui/src/app/model_defaults.rs#L1-L15)
- [statusline_picker.rs:1-15](file://codex-rs/tui/src/app/statusline_picker.rs#L1-L15)

## 性能考虑

- **Cloud 侧 stage 调用发生在主事件循环中**。`stage_cloud_model_selection` 本身为异步，`select_session_model` 使用 `.await` 阻塞该步后再刷新状态表面。对于大型 model catalog，建议尽量复用 `model_catalog`（事件分发中已通过 `SyncModelCatalog` 事件避免重复拉取）。
- **discover 流并发上限为 4**，配合 2 秒 head start 可在 inventory 尚未就绪时为已知服务器抢占并发槽位，减少首次可见延迟。
- **status line 描述符文本在 `finish_statusline_discovery` 中集中做 UTF-8 清理**（换行、制表符替换为空格），属于一次性开销，不应在高频路径中重复执行。
- **`refresh_status_surfaces` 与 `sync_service_tier_commands` 紧随 stage 成功之后调用**，属于必要的 UI 一致性保证，但应避免在极短周期内重复触发（picker 生命周期已由 `statusline_picker_for` 的 scan id 与 backend 双重过滤保护）。

## 故障排查指南

| 症状 | 可能原因 | 定位位置 | 处理方式 |
| --- | --- | --- | --- |
| Cloud 提示“Open the Cloud conversation before choosing a model” | `active_thread_id()` 与 `chat_widget.thread_id()` 不一致，或尚未绑定线程 | `select_session_model` Cloud 分支开头 | 重新选择线程再试 |
| 提示“Choose a supported Cloud model and effort at the current speed.” | preset 不在 catalog 中，或 model 为 luna_reserve，或传入了 service_tier | `select_session_model` Cloud 分支 filter | 改用 catalog 内的模型名称 |
| Cloud 账户变更后选择模型失败 | `stage_cloud_model_selection` 返回 `Err` | `select_session_model` Cloud 分支 Err 分支 | 重新打开对话 |
| 旧版 app server 上未下发 service tier | `thread_settings_update_supported == false` | 非 Cloud 分支 | 使用 fallback 的 default tier 继续 |
| 状态行发现不完整 | 服务器查询超时、inventory 失败或受 `MAX_CONCURRENT_PROBES` 限制 | `finish_statusline_discovery` | 查看 `set_statusline_discovery_warning` 输出的 details |
| 配置写入被更高优先级层覆盖 | `WriteStatus::OkOverridden` | `persist_model_defaults` | 查看 warning 消息并调整覆盖层 |
| effort 标签被省略 | 模型名以 `codex-auto-` 开头 | `reasoning_label_for` | 属预期行为，自动模型无需标注 effort |

**本节来源**
- [model_defaults.rs:89-185](file://codex-rs/tui/src/app/model_defaults.rs#L89-L185)
- [model_defaults.rs:214-234](file://codex-rs/tui/src/app/model_defaults.rs#L214-L234)
- [config_persistence.rs:1139-1148](file://codex-rs/tui/src/app/config_persistence.rs#L1139-L1148)
- [statusline_picker.rs:220-270](file://codex-rs/tui/src/app/statusline_picker.rs#L220-L270)
- [discovery.rs:80-115](file://codex-rs/tui/src/statusline_provider/discovery.rs#L80-L115)

## 结论

Codex TUI 的暂存 Cloud 模型选择以 `model_defaults.rs` 中的 `select_session_model` 为核心枢纽，向上通过 `event_dispatch.rs` 接收 `/model` 与高级推理事件，向下通过 `AppServerSession` 与 cloud-client 协作完成会话内模型的暂存应用。非 Cloud 路径则沿 `apply_default_model_selection` → `persist_model_defaults` 落盘默认值。

已验证的实现要点包括：Cloud 分支的 preset 合法性校验、`for this session only` 确认消息、被丢弃 tier 的归一化警告、旧版 app server 的 tier fallback、以及 `reasoning_label_for` 对自动模型的豁免策略。关于“选择变化后立即更新状态行、终端标题与 status-line JSON”的需求，仓库在当前实现中确实触发了 `refresh_status_surfaces` 与 `sync_service_tier_commands`，但并未发现专门针对 status-line JSON 字段的增量刷新函数——JSON 数据由下层状态行渲染器基于聊天组件状态消费。如需完全闭环该需求，建议在 `refresh_status_surfaces` 之上补充一个显式的 status-line JSON 序列化与广播步骤，使外部消费者（如 shell 集成）可以读取到最新的暂存模型与 reasoning effort。