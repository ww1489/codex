# Connector 系统

<cite>
**本文引用的文件**   
- [connectors/src/lib.rs](file://codex-rs/connectors/src/lib.rs)
- [connectors/src/app_info.rs](file://codex-rs/connectors/src/app_info.rs)
- [connectors/src/app_tool_policy.rs](file://codex-rs/connectors/src/app_tool_policy.rs)
- [connectors/src/directory_cache.rs](file://codex-rs/connectors/src/directory_cache.rs)
- [connectors/src/filter.rs](file://codex-rs/connectors/src/filter.rs)
- [connectors/src/metadata_store.rs](file://codex-rs/connectors/src/metadata_store.rs)
- [connectors/src/merge.rs](file://codex-rs/connectors/src/merge.rs)
- [connectors/src/plugin_config.rs](file://codex-rs/connectors/src/plugin_config.rs)
- [connectors/src/runtime_projection.rs](file://codex-rs/connectors/src/runtime_projection.rs)
- [connectors/src/snapshot.rs](file://codex-rs/connectors/src/snapshot.rs)
- [connectors/src/connector_runtime/mod.rs](file://codex-rs/connectors/src/connector_runtime/mod.rs)
- [core/src/connectors.rs](file://codex-rs/core/src/connectors.rs)
- [ext/guardian-v3/src/lib.rs](file://codex-rs/ext/guardian-v3/src/lib.rs)
- [ext/guardian-v3/src/host.rs](file://codex-rs/ext/guardian-v3/src/host.rs)
- [ext/guardian-v3/src/actor.rs](file://codex-rs/ext/guardian-v3/src/actor.rs)
- [ext/guardian-v3/src/conversation.rs](file://codex-rs/ext/guardian-v3/src/conversation.rs)
- [ext/guardian-v3/src/cutoff.rs](file://codex-rs/ext/guardian-v3/src/cutoff.rs)
- [ext/guardian-v3/src/cutoff_tests.rs](file://codex-rs/ext/guardian-v3/src/cutoff_tests.rs)
- [ext/guardian-v3/src/housekeeper.rs](file://codex-rs/ext/guardian-v3/src/housekeeper.rs)
- [ext/guardian-v3/src/housekeeper_sampler.rs](file://codex-rs/ext/guardian-v3/src/housekeeper_sampler.rs)
- [ext/guardian-v3/src/housekeeper_transport.rs](file://codex-rs/ext/guardian-v3/src/housekeeper_transport.rs)
- [ext/guardian-v3/src/sampling.rs](file://codex-rs/ext/guardian-v3/src/sampling.rs)
- [ext/guardian-v3/src/delivery.rs](file://codex-rs/ext/guardian-v3/src/delivery.rs)
- [ext/guardian-v3/src/evidence.rs](file://codex-rs/ext/guardian-v3/src/evidence.rs)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [连接器发现、合并与运行时投影](#连接器发现合并与运行时投影)
6. [缓存、元数据与持久化](#缓存元数据与持久化)
7. [政策评估与权限控制](#政策评估与权限控制)
8. [Guardian v3：消息板驱动的连接器和证据投递](#guardian-v3消息板驱动的连接器和证据投递)
9. [连接器开发指南](#连接器开发指南)
10. [工作区账户与公共目录差异](#工作区账户与公共目录差异)
11. [性能与故障恢复](#性能与故障恢复)
12. [常见问题排查](#常见问题排查)
13. [结论](#结论)

## 简介
Connector 系统是 Codex CLI 中连接外部应用和服务的扩展机制。对于普通连接器，它负责发现、合并、品牌化和运行时可调用性判断；对于 Guardian v3，它通过消息板把会话证据路由到独立的 review conversation，并为每个 acting agent 提供可复用的 reviewer reservation。

该文档面向 Connector 使用者、集成方和开发者，既给出高层架构，也深入到代码级数据结构、缓存路径、政策评估流程与实现示例。

## 项目结构
`codex-rs/connectors` 是 Connector 系统的核心 Rust crate，主要职责如下：
- `lib.rs`：对外暴露 API，统一连接器发现、目录缓存、安装 URL 生成、名称规范化、目录应用合并等。
- `app_info.rs`：定义连接器与应用相关的品牌、评论、截图、元数据和通用信息。
- `merge.rs`：合并来自不同来源的连接器，并处理插件占位符、展示名去重与排序。
- `filter.rs`：在“工具建议”场景下过滤出真正需要发现的连接器。
- `snapshot.rs`：从插件能力摘要构建连接器选择快照，追踪贡献来源和禁用集合。
- `runtime_projection.rs`：将 MCP 原始工具投影为已安装连接器运行时的启用状态与可调用性。
- `plugin_config.rs`：解析插件中的 app 配置，提取 connector_id 和分类。
- `app_tool_policy.rs`：基于配置层栈评估应用和工具的启用状态、审批策略。
- `directory_cache.rs`：连接器目录缓存的磁盘布局、版本号和读写逻辑。
- `metadata_store.rs`：进程内连接器元数据缓存，支持按身份作用域隔离。
- `connector_runtime/mod.rs`：连接器运行时快照、上下文键、管理器、持久化路径和发布通道。

```mermaid
graph TB
    subgraph "Connectors Crate"
        LIB["lib.rs<br/>对外 API、目录缓存、合并入口"]
        APP_INFO["app_info.rs<br/>AppInfo、品牌、截图、元数据"]
        MERGE["merge.rs<br/>连接器合并、插件占位符"]
        FILTER["filter.rs<br/>工具建议过滤器"]
        SNAPSHOT["snapshot.rs<br/>插件贡献快照"]
        RUNTIME_PROJ["runtime_projection.rs<br/>工具投影、已安装状态"]
        PLUGIN_CFG["plugin_config.rs<br/>插件 app 配置解析"]
        POLICY["app_tool_policy.rs<br/>应用与工具政策评估"]
        DIR_CACHE["directory_cache.rs<br/>目录缓存磁盘 IO"]
        META_STORE["metadata_store.rs<br/>元数据进程缓存"]
        RUNTIME_MOD["connector_runtime/mod.rs<br/>运行时快照与管理器"]
    end

    CORE["core/src/connectors.rs<br/>上游编排：发现、过滤、快照"]

    CORE --> FILTER
    CORE --> SNAPSHOT
    CORE --> RUNTIME_PROJ
    FILTER --> MERGE
    LIB --> MERGE
    LIB --> DIR_CACHE
    LIB --> APP_INFO
    META_STORE --> POLICY
    RUNTIME_MOD --> POLICY
```

**图表来源**
- [connectors/src/lib.rs:1-200](file://codex-rs/connectors/src/lib.rs#L1-L200)
- [connectors/src/merge.rs:1-200](file://codex-rs/connectors/src/merge.rs#L1-L200)
- [connectors/src/filter.rs:1-144](file://codex-rs/connectors/src/filter.rs#L1-L144)
- [connectors/src/snapshot.rs:1-155](file://codex-rs/connectors/src/snapshot.rs#L1-L155)
- [connectors/src/runtime_projection.rs:1-103](file://codex-rs/connectors/src/runtime_projection.rs#L1-L103)
- [connectors/src/plugin_config.rs:1-50](file://codex-rs/connectors/src/plugin_config.rs#L1-L50)
- [connectors/src/app_tool_policy.rs:1-200](file://codex-rs/connectors/src/app_tool_policy.rs#L1-L200)
- [connectors/src/directory_cache.rs:1-113](file://codex-rs/connectors/src/directory_cache.rs#L1-L113)
- [connectors/src/metadata_store.rs:1-144](file://codex-rs/connectors/src/metadata_store.rs#L1-L144)
- [connectors/src/connector_runtime/mod.rs:1-200](file://codex-rs/connectors/src/connector_runtime/mod.rs#L1-L200)

**章节来源**
- [connectors/src/lib.rs:1-200](file://codex-rs/connectors/src/lib.rs#L1-L200)
- [core/src/connectors.rs:80-120](file://codex-rs/core/src/connectors.rs#L80-L120)

## 核心组件
- **AppInfo**：连接器最终呈现给上层的核心数据结构，包含 id、name、描述、图标、品牌、元数据、标签、安装链接、是否可访问、是否启用以及插件展示名。
- **ConnectorSnapshot**：由插件能力摘要构建的最终连接器选择结果，记录贡献来源、禁用连接器集合和贡献顺序。
- **InstalledConnectorRuntime**：每个已安装连接器的运行时视图，包含 id、运行时名称、enabled 与 callable。
- **AppToolPolicy / AppToolPolicyEvaluator**：评估单个连接器工具是否启用及审批级别；同时提供连接器整体 enabled 判断。
- **ConnectorMetadataStore**：进程内连接器元数据缓存，按后端地址、账户、用户和工作区分隔，支持工具摘要优先保护。
- **ConnectorDirectoryCacheContext**：连接器目录缓存上下文，提供按身份哈希后的磁盘缓存路径。
- **ConnectorRuntimeManager**：进程内连接器运行时快照管理器，按身份隔离，支持共享快照或无共享模式。
- **Guardian v3 Host、Actor、Conversation、Housekeeper、Delivery、Cutoff、Evidence**：以消息板为核心，维护 per-agent reviewer 对话、证据裁剪点、live evidence delivery 与 reusable reservation。

**章节来源**
- [connectors/src/app_info.rs:1-111](file://codex-rs/connectors/src/app_info.rs#L1-L111)
- [connectors/src/snapshot.rs:1-155](file://codex-rs/connectors/src/snapshot.rs#L1-L155)
- [connectors/src/runtime_projection.rs:1-103](file://codex-rs/connectors/src/runtime_projection.rs#L1-L103)
- [connectors/src/app_tool_policy.rs:1-200](file://codex-rs/connectors/src/app_tool_policy.rs#L1-L200)
- [connectors/src/metadata_store.rs:1-144](file://codex-rs/connectors/src/metadata_store.rs#L1-L144)
- [connectors/src/directory_cache.rs:1-113](file://codex-rs/connectors/src/directory_cache.rs#L1-L113)
- [connectors/src/connector_runtime/mod.rs:1-200](file://codex-rs/connectors/src/connector_runtime/mod.rs#L1-L200)
- [ext/guardian-v3/src/lib.rs:1-89](file://codex-rs/ext/guardian-v3/src/lib.rs#L1-L89)
- [ext/guardian-v3/src/host.rs:1-292](file://codex-rs/ext/guardian-v3/src/host.rs#L1-L292)
- [ext/guardian-v3/src/actor.rs:1-282](file://codex-rs/ext/guardian-v3/src/actor.rs#L1-L282)
- [ext/guardian-v3/src/conversation.rs:1-130](file://codex-rs/ext/guardian-v3/src/conversation.rs#L1-L130)
- [ext/guardian-v3/src/cutoff.rs:1-145](file://codex-rs/ext/guardian-v3/src/cutoff.rs#L1-L145)

## 架构总览
Connector 系统分为两层：  
普通 Connector 层负责连接器发现、合并、品牌化、运行时投影和政策评估；Guardian v3 则基于 LocalAgentMessageBoard 和 ReviewerTasks 维护 durable evidence storage，将原始用户消息按 source position 有序注入 review conversation，并在 actor 之间复用独立 verdict conversation。

```mermaid
sequenceDiagram
    participant Core as "核心模块 core/src/connectors.rs"
    participant ConnLib as "Connector 库 connectors/src/lib.rs"
    participant Policy as "政策评估 app_tool_policy.rs"
    participant RuntimeProj as "运行时投影 runtime_projection.rs"
    participant DirCache as "目录缓存 directory_cache.rs"
    participant MetaStore as "元数据缓存 metadata_store.rs"
    participant GH3Host as "Guardian v3 host.rs"
    participant Actor as "Actor actor.rs"
    participant Conversation as "Conversation conversation.rs"
    participant Cutoff as "Cutoff cutoff.rs"
    participant Housekeeper as "Housekeeper housekeeper.rs"
    participant Delivery as "Delivery delivery.rs"

    Core->>ConnLib: "连接器发现与快照"
    ConnLib->>DirCache: "加载连接器目录"
    ConnLib->>MetaStore: "读取连接器元数据"
    ConnLib->>RuntimeProj: "投影 MCP 工具为已安装连接器"
    RuntimeProj->>Policy: "评估工具启用与可调用"
    Core-->>Core: "InstalledConnectorRuntime 列表"

    GH3Host->>Conversation: "创建 or 重用 per-agent review conversation"
    GH3Host->>Cutoff: "注册 RootEvidence intake"
    GH3Host->>Housekeeper: "启动根线程 housekeeping"
    Housekeeper->>Delivery: "投递证据到 actor inbox"
    Actor->>Conversation: "reserve + deliver 后等待 verdict"
```

**图表来源**
- [core/src/connectors.rs:80-120](file://codex-rs/core/src/connectors.rs#L80-L120)
- [connectors/src/lib.rs:120-500](file://codex-rs/connectors/src/lib.rs#L120-L500)
- [connectors/src/runtime_projection.rs:1-103](file://codex-rs/connectors/src/runtime_projection.rs#L1-L103)
- [connectors/src/app_tool_policy.rs:1-200](file://codex-rs/connectors/src/app_tool_policy.rs#L1-L200)
- [ext/guardian-v3/src/host.rs:1-292](file://codex-rs/ext/guardian-v3/src/host.rs#L1-L292)
- [ext/guardian-v3/src/actor.rs:1-282](file://codex-rs/ext/guardian-v3/src/actor.rs#L1-L282)
- [ext/guardian-v3/src/cutoff.rs:1-145](file://codex-rs/ext/guardian-v3/src/cutoff.rs#L1-L145)

## 连接器发现、合并与运行时投影

### 连接器目录发现与加载
Connector 目录发现支持两类来源：
- 公共连接器目录：通过分页接口 `/connectors/directory/list` 拉取，自动过滤 visibility 为 HIDDEN 的应用。
- 工作区连接器目录：当 is_workspace_account 为真时，额外并行请求 `/connectors/directory/list_workspace`。

关键行为：
- 使用 `list_all_connectors_with_options` 作为统一入口，支持内存缓存、磁盘缓存和强制刷新。
- 合并多个页码、多个来源的 DirectoryApp，再转换为 AppInfo。
- 生成 install_url，规范化 name 和 description，设置 is_accessible 为 false。
- 写入内存缓存和磁盘缓存。

```mermaid
flowchart TD
    Start(["开始"]) --> CheckCache["检查内存缓存"]
    CheckCache -->|命中| ReturnCached["返回缓存连接器"]
    CheckCache -->|未命中| LoadDisk["加载磁盘目录缓存"]
    LoadDisk --> DiskHit{"磁盘命中?"}
    DiskHit -->|是| UseDisk["使用磁盘连接器"]
    DiskHit -->|否| Fetch["并发拉取公共目录与工作区目录"]
    Fetch --> MergeApps["合并目录应用"]
    MergeApps --> Normalize["规范化名称、描述、安装链接"]
    Normalize --> WriteCache["写入内存与磁盘缓存"]
    UseDisk --> WriteCache
    WriteCache --> Sort["按名称与 ID 排序"]
    Sort --> End(["返回 AppInfo 列表"])
```

**图表来源**
- [connectors/src/lib.rs:120-500](file://codex-rs/connectors/src/lib.rs#L120-L500)
- [connectors/src/directory_cache.rs:1-113](file://codex-rs/connectors/src/directory_cache.rs#L1-L113)

**章节来源**
- [connectors/src/lib.rs:120-500](file://codex-rs/connectors/src/lib.rs#L120-L500)
- [connectors/src/directory_cache.rs:1-113](file://codex-rs/connectors/src/directory_cache.rs#L1-L113)

### 连接器元数据与品牌化
AppInfo 承载连接器对外展示的所有元数据：
- 基础字段：id、name、description、logo_url、logo_url_dark、icon_assets、icon_dark_assets、distribution_channel。
- 品牌字段：branding.category、developer、website、privacy_policy、terms_of_service、is_discoverable_app。
- 应用元数据：review、categories、sub_categories、seo_description、screenshots、developer、version、version_id、version_notes、first_party_requires_install、show_in_composer_when_unlinked。
- 运行时标记：install_url、is_accessible、is_enabled、plugin_display_names。

品牌化和截图相关要点：
- 品牌分类优先取 branding.category，其次取 app_metadata.categories 中首个非空分类。
- 截图由 AppScreenshot 表示，包含 url、file_id、user_prompt。
- 图标资产支持亮色与暗色两套资源映射。

```mermaid
classDiagram
    class AppInfo {
        +string id
        +string name
        +Option~string~ description
        +Option~string~ logo_url
        +Option~string~ logo_url_dark
        +Option~HashMap~ icon_assets
        +Option~HashMap~ icon_dark_assets
        +Option~string~ distribution_channel
        +Option~AppBranding~ branding
        +Option~AppMetadata~ app_metadata
        +Option~HashMap~ labels
        +Option~string~ install_url
        +bool is_accessible
        +bool is_enabled
        +Vec~string~ plugin_display_names
        +category() Option~string~
    }

    class AppBranding {
        +Option~string~ category
        +Option~string~ developer
        +Option~string~ website
        +Option~string~ privacy_policy
        +Option~string~ terms_of_service
        +bool is_discoverable_app
    }

    class AppMetadata {
        +Option~AppReview~ review
        +Option~Vec~string~~ categories
        +Option~Vec~string~~ sub_categories
        +Option~string~ seo_description
        +Option~Vec~AppScreenshot~ screenshots
        +Option~string~ developer
        +Option~string~ version
        +Option~string~ version_id
        +Option~string~ version_notes
        +Option~bool~ first_party_requires_install
        +Option~bool~ show_in_composer_when_unlinked
    }

    class AppScreenshot {
        +Option~string~ url
        +Option~string~ file_id
        +string user_prompt
    }

    AppInfo --> AppBranding : "可选"
    AppInfo --> AppMetadata : "可选"
    AppMetadata --> AppScreenshot : "可选列表"
```

**图表来源**
- [connectors/src/app_info.rs:1-111](file://codex-rs/connectors/src/app_info.rs#L1-L111)

**章节来源**
- [connectors/src/app_info.rs:1-111](file://codex-rs/connectors/src/app_info.rs#L1-L111)

### 连接器合并与插件占位符
Connector 可能来自多个来源：
- 目录连接器：从公共或工作区目录拉取。
- 插件连接器：插件声明的 connector_id，初始以占位符形式插入。
- 可访问连接器：已在本地可用或已安装的连接器。

合并规则：
- 目录连接器默认 is_accessible=false。
- 可访问连接器覆盖同名目录连接器，并提升 is_accessible=true。
- 若目录连接器 name 仍等于 id，则使用可访问连接器的友好 name。
- 补充缺失的 logo、图标资产、分布渠道等。
- 合并 plugin_display_names 并去重。
- 最终按 is_accessible、name、id 排序。

```mermaid
flowchart TD
    A["输入：目录连接器 + 可访问连接器"] --> B["构建 ID -> AppInfo 映射"]
    B --> C["遍历可访问连接器"]
    C --> D{"是否存在同名目录连接器?"}
    D -->|是| E["更新 is_accessible、name、描述、图标、分布渠道"]
    D -->|否| F["新增可访问连接器"]
    E --> G["合并 plugin_display_names"]
    F --> G
    G --> H["补全 install_url"]
    H --> I["排序并输出"]
```

**图表来源**
- [connectors/src/merge.rs:1-200](file://codex-rs/connectors/src/merge.rs#L1-L200)

**章节来源**
- [connectors/src/merge.rs:1-200](file://codex-rs/connectors/src/merge.rs#L1-L200)

### 工具建议与连接器过滤
`filter_tool_suggest_discoverable_connectors` 用于“工具建议”场景，避免重复请求目录：
- 先从 accessible_connectors 中移除已可访问的连接器的 ID。
- 如果剩余候选为空，直接返回空列表，不触发目录查询。
- 否则等待目录连接器 Future，过滤出仍在候选集中的 ID。
- 将仍未匹配到的候选转为插件占位符 AppInfo。
- 最终按 name 和 id 排序。

```mermaid
flowchart TD
    Start(["工具建议过滤"]) --> RemoveAccessible["从候选集中移除可访问连接器"]
    RemoveAccessible --> Empty{"候选集是否为空?"}
    Empty -->|是| ReturnEmpty["返回空列表"]
    Empty -->|否| AwaitDir["等待目录连接器"]
    AwaitDir --> FilterIds["过滤出仍在候选集中的连接器"]
    FilterIds --> FillMissing["将未匹配的候选转为插件占位符"]
    FillMissing --> Sort["按名称与 ID 排序"]
    Sort --> End(["返回建议连接器"])
```

**图表来源**
- [connectors/src/filter.rs:1-144](file://codex-rs/connectors/src/filter.rs#L1-L144)

**章节来源**
- [connectors/src/filter.rs:1-144](file://codex-rs/connectors/src/filter.rs#L1-L144)

### 插件声明与连接器快照
插件可以通过 app 配置文件声明连接器：
- 解析 PluginAppFile.apps，提取 name、connector_id、category。
- 清理 category 的空值与空白字符。
- 将插件能力摘要转换为 PluginConnectorSource。
- 构建 ConnectorSnapshot，记录贡献来源、禁用连接器集合和贡献顺序。

```mermaid
classDiagram
    class PluginConnectorSource {
        +string plugin_id
        +string plugin_display_name
        +Vec~AppConnectorId~ connector_ids
        +new(...)
        +from_connector_ids(...)
        +plugin_display_name() &str
        +connector_ids() &[AppConnectorId]
    }

    class ConnectorSnapshot {
        -Vec~AppConnectorId~ connector_ids
        -HashMap~String, Vec~string~~ plugin_display_names_by_connector_id
        -HashSet~string~ disabled_connector_ids
        +from_plugin_sources(...)
        +from_plugin_capability_summaries(...)
        +connector_ids() &[AppConnectorId]
        +disabled_connector_ids() &HashSet~string~
        +plugin_display_names_for_connector_id(&str) &[String]
    }

    PluginConnectorSource --> ConnectorSnapshot : "贡献到"
```

**图表来源**
- [connectors/src/plugin_config.rs:1-50](file://codex-rs/connectors/src/plugin_config.rs#L1-L50)
- [connectors/src/snapshot.rs:1-155](file://codex-rs/connectors/src/snapshot.rs#L1-L155)

**章节来源**
- [connectors/src/plugin_config.rs:1-50](file://codex-rs/connectors/src/plugin_config.rs#L1-L50)
- [connectors/src/snapshot.rs:1-155](file://codex-rs/connectors/src/snapshot.rs#L1-L155)

### 连接器运行时投影与可调用性
MCP 暴露的工具可能属于某个连接器。运行时投影将这些原始工具转换为 InstalledConnectorRuntime：
- 忽略 synthetic_link 辅助工具。
- 按 connector_id 聚合，保留首次出现的 runtime_name。
- 对每个工具调用 AppToolPolicyEvaluator.policy 评估 enable 与 approval。
- 若任一 model_visible 且 policy 允许，则 callable=true。
- enabled 由 app_enabled 决定，callable 由工具级策略决定。

```mermaid
flowchart TD
    Tools["MCP 工具列表"] --> Project["投影为 ConnectorRuntimeTool"]
    Project --> Aggregate["按 connector_id 聚合"]
    Aggregate --> PolicyEval["逐工具执行 AppToolPolicyEvaluator.policy"]
    PolicyEval --> Callable{"model_visible 且策略允许?"}
    Callable -->|是| SetCallable["callable = true"]
    Callable -->|否| KeepCallable["保持 callable = false"]
    SetCallable --> Enabled["根据 app_enabled 计算 enabled"]
    KeepCallable --> Enabled
    Enabled --> Output["输出 InstalledConnectorRuntime"]
```

**图表来源**
- [connectors/src/runtime_projection.rs:1-103](file://codex-rs/connectors/src/runtime_projection.rs#L1-L103)
- [connectors/src/app_tool_policy.rs:1-200](file://codex-rs/connectors/src/app_tool_policy.rs#L1-L200)

**章节来源**
- [connectors/src/runtime_projection.rs:1-103](file://codex-rs/connectors/src/runtime_projection.rs#L1-L103)
- [connectors/src/app_tool_policy.rs:1-200](file://codex-rs/connectors/src/app_tool_policy.rs#L1-L200)

### 连接器运行时快照与管理器
ConnectorRuntimeManager 维护进程内运行时快照：
- 按 ConnectorRuntimeContextKey 隔离个人与工作区账户。
- 支持 process-local shared snapshot、without_shared_snapshot、without cache 三种模式。
- 快照包含 tools、tool_list_meta、discovery_scope、refreshed_at、generation、tools_version。
- 相同 identity 的上下文共享一个 CatalogProvider，减少重复 fetch。
- 持久化路径由 identity 与 codex_home 决定。

```mermaid
classDiagram
    class ConnectorRuntimeManager {
        -Option~Arc<Mutex<RuntimeEntries>> entries
        -ConnectorRuntimeDiskCache disk_cache
        +new_without_cache() Self
        +without_shared_snapshot() Self
        +shares_snapshot() bool
        +current_snapshot(codex_home, key) Option~Arc<ConnectorRuntimeSnapshot>~
    }

    class ConnectorRuntimeSnapshot {
        -Arc<[T]> tools
        -Option~Arc<serde_json::Value> tool_list_meta
        -Vec~string~ discovery_scope
        -SystemTime refreshed_at
        -u64 generation
        -u64 tools_version
        +shared_tool_list_meta() Option~Arc<serde_json::Value>~
        +tools() &[T]
        +shared_tools() Arc<[T]>
        +tools_version() u64
        +refreshed_at() SystemTime
        +age() Duration
    }

    class ConnectorRuntimeContextKey {
        +Option~string~ account_id
        +Option~string~ chatgpt_user_id
        +bool is_workspace_account
        +personal(account_id, chatgpt_user_id) Self
        +workspace(account_id, chatgpt_user_id) Self
    }

    ConnectorRuntimeManager --> ConnectorRuntimeSnapshot : "持有"
    ConnectorRuntimeManager --> ConnectorRuntimeContextKey : "按身份隔离"
```

**图表来源**
- [connectors/src/connector_runtime/mod.rs:1-200](file://codex-rs/connectors/src/connector_runtime/mod.rs#L1-L200)

**章节来源**
- [connectors/src/connector_runtime/mod.rs:1-200](file://codex-rs/connectors/src/connector_runtime/mod.rs#L1-L200)

## 缓存、元数据与持久化
Connector 系统采用多层缓存以降低网络延迟、避免重复解析和减少进程状态抖动：

| 缓存层级 | 存储位置 | 作用范围 | 失效条件 | 特点 |
|---|---|---|---|---|
| 内存目录缓存 | 进程静态变量 | 全局 | 过期或 key 不匹配 | 快速返回，避免磁盘 IO |
| 磁盘目录缓存 | codex_home/cache/codex_app_directory | 按身份哈希 | schema_version 变化或 JSON 损坏 | 冷启动加速 |
| 元数据缓存 | 进程内 HashMap | 按后端+账户+用户+工作区分隔 | 过期或 tool_summaries 保护 | 不污染旧记录 |
| 运行时快照缓存 | 进程内 Entry + watch channel | 按身份隔离 | 新快照替换 | 相等定义保留 storage 与 ordering |

关键优化点：
- 目录缓存 TTL 为 CONNECTORS_CACHE_TTL，默认一小时。
- 元数据缓存 TTL 与目录缓存对齐。
- 工作区账户并行发起公共目录与工作区目录请求，避免串行阻塞。
- 仅当仍有候选连接器时才请求目录，降低无效网络开销。
- 快照 tools_version 仅在工具定义变化时递增，便于调用方复用准备结果。
- 元数据 commit 不会用缺少 tool_summaries 的响应覆盖已有新鲜工具摘要。

**章节来源**
- [connectors/src/lib.rs:1-200](file://codex-rs/connectors/src/lib.rs#L1-L200)
- [connectors/src/directory_cache.rs:1-113](file://codex-rs/connectors/src/directory_cache.rs#L1-L113)
- [connectors/src/metadata_store.rs:1-144](file://codex-rs/connectors/src/metadata_store.rs#L1-L144)
- [connectors/src/connector_runtime/mod.rs:1-200](file://codex-rs/connectors/src/connector_runtime/mod.rs#L1-L200)

## 政策评估与权限控制
Connector 的政策评估分为两层：
- 应用级 enabled：由 AppsConfigToml.default 或 apps[id].enabled 决定。
- 工具级 policy：由 AppToolPolicyInput 决定 enabled 与 approval。

评估输入包括：
- connector_id：连接器标识。
- link_id：可选链接标识。
- tool_name：工具名称。
- tool_title：工具标题。
- destructive_hint：是否具有破坏性提示。
- open_world_hint：是否具有开放世界提示。

评估流程：
1. 从配置层栈提取 effective apps 配置。
2. 合并 requirements_apps 约束。
3. 计算 managed_app_tool_approval。
4. 对每个工具调用 policy。
5. 对连接器调用 app_enabled。
6. 返回 AppToolPolicy 或布尔 enabled。

```mermaid
flowchart TD
    Input["AppToolPolicyInput"] --> Requirements["requirements_apps 约束"]
    Input --> AppsConfig["apps.* 配置"]
    Requirements --> ManagedApproval["managed_app_tool_approval"]
    AppsConfig --> ToolPolicy["app_tool_policy_from_apps_config"]
    ManagedApproval --> ToolPolicy
    ToolPolicy --> Result["AppToolPolicy(enabled, approval)"]
```

**图表来源**
- [connectors/src/app_tool_policy.rs:1-200](file://codex-rs/connectors/src/app_tool_policy.rs#L1-L200)

**章节来源**
- [connectors/src/app_tool_policy.rs:1-200](file://codex-rs/connectors/src/app_tool_policy.rs#L1-L200)

## Guardian v3：消息板驱动的连接器和证据投递
Guardian v3 不再只依赖传统连接器的目录与 MCP 工具投影；它以 LocalAgentMessageBoard 为 durable evidence storage，结合 root worker、actor reviewer、conversation 和 housekeeper 完成 review lifecycle 管理和 live evidence delivery。它是 w035 的 Guardian 子系统，与普通 Connector 共存于 Codex 执行环境中。

### Host 与 RootWorker：守护主线程证据生命周期
Host 通过 ExtensionRegistryBuilder 安装 ThreadLifecycleContributor 和 TurnLifecycleContributor：
- on_thread_ready 根据 agent_path 装配 ActorReviewer，并把 AttachedReviewer 存入 thread store。
- 对 root agent 才激活 evidence intake。
- 根据配置选择文件 SQLite 或内存 board storage。
- 在内存模式下要求 fresh root（New/Cleared），因为无法服务更早的证据。
- RootWorker 持有 AgentMessageBoard reader、唤醒通道和 ReviewerTasks。
- 根 worker 捕获 RootEvidence 流，并按 sequence 组装 EvidenceCapture。
- 首次 capture 启动 Housekeeper，随后循环调用 route_next，直到当前 capture 完成。
- 失败且非 cancellation 时降级为 warn，避免 provider 错误日志泄露证据文本。

```mermaid
flowchart TD
    Start(["ThreadReady"]) --> Prepare["校验 session/source 与 actor/root"]
    Prepare --> InstallActor["创建 ActorReviewer"]
    InstallActor --> IsRoot{"是否 root agent?"}
    IsRoot -->|否| Ready["返回，子 agent 走普通 reviewer"]
    IsRoot -->|是| Activate["activate(root)"]
    Activate --> Storage{"Memory or File board"}
    Storage --> Board["打开 LocalAgentMessageBoard"]
    Board --> Reader["创建 read_only_handle"]
    Reader --> Evidence["RootEvidence.new(history, cursor)"]
    Evidence --> Capture["capture_on_activity"]
    Capture --> Startup["启动 Housekeeper"]
    Startup --> RouteLoop["route_next + finish + next capture"]
    RouteLoop --> ErrorCheck{"是否非 cancellation 错误?"}
    ErrorCheck -->|是| Warn["warn: guardian housekeeping stopped"]
    ErrorCheck -->|否| Done["正常结束"]
```

**图表来源**
- [ext/guardian-v3/src/host.rs:1-292](file://codex-rs/ext/guardian-v3/src/host.rs#L1-L292)
- [ext/guardian-v3/src/cutoff.rs:1-145](file://codex-rs/ext/guardian-v3/src/cutoff.rs#L1-L145)

**章节来源**
- [ext/guardian-v3/src/host.rs:1-292](file://codex-rs/ext/guardian-v3/src/host.rs#L1-L292)

### Actor 与 Reusable Reservation：per-agent reviewer conversation
ActorReviewer 是 per-acting-agent 的 reviewer 控制器：
- 内部 slot 持有 `Option<Conversation>`，只有 reuse 为 Reusable 时才归还。
- reserve 获取 RootWorker 和 RootEvidence，构造 ActorInbox，再尝试复用之前 conversation。
- 会话复用需要 inbox 指向同一个 LiveDelivery 且 settings/retrieval configuration 一致，否则新建会话。
- 新建会话时创建 LiveRetrievalBinding，并通过 Manager.start_thread_until 启动独立 reviewer 线程。
- observe_inbox 启动持续投递循环，deliver 成功后才恢复 slot；投递失败则 retire 该 reviewer。

```mermaid
sequenceDiagram
    participant Core as "Guardian reviewer"
    participant Actor as "ActorReviewer"
    participant Root as "RootEvidence/Worker"
    participant Inbox as "ActorInbox/LiveDelivery"
    participant Conv as "Conversation"

    Core->>Actor: "reserve(setup, cancel)"
    Actor->>Root: "取得 reader、delivery、inbox"
    Actor->>Conv: "复用或启动 new trunk conversation"
    Conv->>Inbox: "deliver(actor, board)"
    note over Conv,Inbox: "首次投递必须在 reserve 期间完成"
    Actor-->>Core: "PreparedReviewer(conversation, slot)"
    Core->>Conv: "后续继续 deliver/decision"
```

**图表来源**
- [ext/guardian-v3/src/actor.rs:1-282](file://codex-rs/ext/guardian-v3/src/actor.rs#L1-L282)
- [ext/guardian-v3/src/conversation.rs:1-130](file://codex-rs/ext/guardian-v3/src/conversation.rs#L1-L130)
- [ext/guardian-v3/src/delivery.rs:1-300](file://codex-rs/ext/guardian-v3/src/delivery.rs#L1-L300)

**章节来源**
- [ext/guardian-v3/src/actor.rs:1-282](file://codex-rs/ext/guardian-v3/src/actor.rs#L1-L282)

### Conversation：可保留的 verdict 会话
Conversation 绑定一个独立 CodexThread，并限制允许工具：
- 允许 LiveRetrievalBinding 暴露的消息板检索工具，以及 exec、wait。
- 设置 SessionSource=Internal(Guardian)，使用 InternalSessionSource 调度嵌套调用。
- 初始化 history 为 New，通过 prepared.bind_thread 绑定 reviewer runtime。
- start 时读取所选模型的 truncation_policy，并保存 delivered 计数器。
- deliver 按 ActorInbox 的长度消费，只推送从上次 drain 开始的前缀，避免重复。

```mermaid
classDiagram
    class Conversation {
        +Arc<CodexThread> thread
        +DropGuard _stop
        +Arc<ActorInbox> inbox
        +usize delivered
        +TruncationPolicy policy
        +GuardianReviewSession runtime
        +start(...)
        +deliver(actor, board)
        +thread_id()
        +finish(SessionDisposition)
    }

    class PreparedReviewer {
        +GuardianReviewSessionKind kind
        +Conversation conversation
        +OwnedMutexGuard<Option<Conversation>> slot
        +thread_id()
        +finish(disposition)
    }

    PreparedReviewer --> Conversation : "持有并释放 slot"
```

**图表来源**
- [ext/guardian-v3/src/conversation.rs:1-130](file://codex-rs/ext/guardian-v3/src/conversation.rs#L1-L130)
- [ext/guardian-v3/src/actor.rs:1-120](file://codex-rs/ext/guardian-v3/src/actor.rs#L1-L120)

**章节来源**
- [ext/guardian-v3/src/conversation.rs:1-130](file://codex-rs/ext/guardian-v3/src/conversation.rs#L1-L130)
- [ext/guardian-v3/src/actor.rs:1-120](file://codex-rs/ext/guardian-v3/src/actor.rs#L1-L120)

### Cutoff：EvidenceCutoffState 与断言式可见性保证
RootEvidence 维护 evidence intake 的顺序和断言：
- enqueued 持有当前 EvidenceCursor，拒绝时记录 String 原因。
- request_catch_up 在 action 提交期间同步推进至已 enqueue 的 boundary。
- enqueue 先 flush_thread、read_history、snapshot；若 snapshot.source_advanced 为假，则无需投递。
- acknowledged 之后发送 Capture，并在 Capture.finish 里通过 oneshot 回送 HistoryPosition。
- cutoff 表示该次捕获的历史下限，后续 board write 在该下限之后即视为可见。
- 对 skipped_incomplete_deliveries 做 warn，标注 evidence_skipped 指标。

```mermaid
flowchart TD
    Enqueue["enqueue(snapshot, routed)"] --> Flush["flush_thread + read_history"]
    Flush --> Snapshot["EvidenceCursor.snapshot"]
    Snapshot --> Advanced{"source_advanced?"}
    Advanced -->|否| Skip["无新证据源，等待唤醒"]
    Advanced -->|是| Permit["pending.reserve + acknowledge"]
    Permit --> SendCapture["send(Capture{snapshot, routed})"]
    SendCapture --> Finish{"Capture.finish?"}
    Finish -->|是| Ack["回送 HistoryPosition(cutoff)"]
    Finish -->|否| Pending["等待投递完成"]
```

**图表来源**
- [ext/guardian-v3/src/cutoff.rs:1-145](file://codex-rs/ext/guardian-v3/src/cutoff.rs#L1-L145)

**章节来源**
- [ext/guardian-v3/src/cutoff.rs:1-145](file://codex-rs/ext/guardian-v3/src/cutoff.rs#L1-L145)
- [ext/guardian-v3/src/cutoff_tests.rs:1-150](file://codex-rs/ext/guardian-v3/src/cutoff_tests.rs#L1-L150)

### Housekeeper、Sampling、Transport 与 Delivery：post-insertion evidence routing
housekeeper.rs 接收 sampling.rs 提供的样本后，由 transport 组件把证据投递到消息板 topic；delivery.rs 负责区分 original vs retained，并根据 delivery state 表判断完整性。key ideas：
- housekeeper_sampler 从证据流采样待审查内容。
- housekeeper_transport 把采样结果转发到 LocalAgentMessageBoard。
- delivery.rs 维护 live delivery 管道、actor inbox、已投递计数和 retention 区分。
- evidence.rs 提供 EvidenceCursor、EvidenceSnapshot、OriginalEvidence、EvidenceId 等类型，供 cutoff、host、sampling 共享。

```mermaid
graph LR
    Sample["sampling.rs<br/>证据采样"] --> Transport["housekeeper_transport.rs<br/>投递到消息板 topic"]
    Transport --> Delivery["delivery.rs<br/>区分 original/retained，维护投递状态"]
    Delivery --> Inbox["ActorInbox/LiveDelivery<br/>actor 专用投递队列"]
    Inbox --> Conversation["conversation.rs<br/>delivered 前缀注入 reviewer 线程"]
```

**图表来源**
- [ext/guardian-v3/src/housekeeper_sampler.rs:1-300](file://codex-rs/ext/guardian-v3/src/housekeeper_sampler.rs#L1-L300)
- [ext/guardian-v3/src/housekeeper_transport.rs:1-300](file://codex-rs/ext/guardian-v3/src/housekeeper_transport.rs#L1-L300)
- [ext/guardian-v3/src/delivery.rs:1-300](file://codex-rs/ext/guardian-v3/src/delivery.rs#L1-L300)
- [ext/guardian-v3/src/evidence.rs:1-300](file://codex-rs/ext/guardian-v3/src/evidence.rs#L1-L300)
- [ext/guardian-v3/src/housekeeper.rs:1-300](file://codex-rs/ext/guardian-v3/src/housekeeper.rs#L1-L300)

**章节来源**
- [ext/guardian-v3/src/housekeeper_sampler.rs:1-300](file://codex-rs/ext/guardian-v3/src/housekeeper_sampler.rs#L1-L300)
- [ext/guardian-v3/src/housekeeper_transport.rs:1-300](file://codex-rs/ext/guardian-v3/src/housekeeper_transport.rs#L1-L300)
- [ext/guardian-v3/src/sampling.rs:1-300](file://codex-rs/ext/guardian-v3/src/sampling.rs#L1-L300)
- [ext/guardian-v3/src/delivery.rs:1-300](file://codex-rs/ext/guardian-v3/src/delivery.rs#L1-L300)
- [ext/guardian-v3/src/evidence.rs:1-300](file://codex-rs/ext/guardian-v3/src/evidence.rs#L1-L300)
- [ext/guardian-v3/src/housekeeper.rs:1-300](file://codex-rs/ext/guardian-v3/src/housekeeper.rs#L1-L300)

### Guardian v3 导出 API 与存储选择
lib.rs 暴露以下关键能力：
- install：安装宿主生命周期回调。
- local_board_options：board namespace="guardian"。
- local_board：按 root ThreadId 打开 LocalAgentMessageBoard，支持读写/只读 handle。
- delete_local_boards：main thread 级别的证据 board 永久删除。
- Reviewer 通过 RetrieverTools 和 board_retrieval 搜索 live channels、subscription、channel descriptions。
- MemoryStorage 要求 fresh root；FileStorage 持久化历史证据。

**章节来源**
- [ext/guardian-v3/src/lib.rs:1-89](file://codex-rs/ext/guardian-v3/src/lib.rs#L1-L89)
- [ext/guardian-v3/src/host.rs:1-120](file://codex-rs/ext/guardian-v3/src/host.rs#L1-L120)

## 连接器开发指南

### 如何声明一个 Connector
开发者通常通过插件配置声明连接器：
1. 在插件 app 配置文件中添加 apps 表项。
2. 指定 id 作为 connector_id。
3. 可选指定 category，用于分类展示。
4. 使用 parse_plugin_app_config 或 parse_plugin_app_config_value 解析配置。
5. 将 AppDeclaration 转换为 PluginConnectorSource。
6. 构建 ConnectorSnapshot，传入禁用插件列表与 canonical_disabled_connector_ids。

推荐实践：
- connector_id 应稳定且唯一。
- category 应避免空字符串和多余空白。
- 若连接器可由多个插件贡献，保留 plugin_display_names 以便追溯来源。

**章节来源**
- [connectors/src/plugin_config.rs:1-50](file://codex-rs/connectors/src/plugin_config.rs#L1-L50)
- [connectors/src/snapshot.rs:1-155](file://codex-rs/connectors/src/snapshot.rs#L1-L155)

### 如何集成外部应用与服务
外部应用通常通过连接器目录或 MCP 工具暴露能力：
- 对于目录型连接器：确保 DirectoryApp 的 id、name、branding、app_metadata 完整；visibility 不要设为 HIDDEN。
- 对于 MCP 工具：确保工具元数据中包含 connector_id 和 connector_name，以便运行时投影。
- 对于品牌化：提供 logo_url 或 icon_assets，并为暗色主题提供对应资源。
- 对于截图：提供 AppScreenshot，包含 url 或 file_id 与 user_prompt。

集成步骤：
1. 确认连接器 id 与插件声明一致。
2. 在连接器目录或服务端返回完整的 AppInfo 字段。
3. 在 MCP 工具定义中附加 connector_id。
4. 通过 InstalledConnectorRuntime 观察 enabled 与 callable。
5. 结合 AppToolPolicyEvaluator 调整启用与审批策略。

**章节来源**
- [connectors/src/app_info.rs:1-111](file://codex-rs/connectors/src/app_info.rs#L1-L111)
- [connectors/src/runtime_projection.rs:1-103](file://codex-rs/connectors/src/runtime_projection.rs#L1-L103)
- [connectors/src/merge.rs:1-200](file://codex-rs/connectors/src/merge.rs#L1-L200)

### Guardian v3 连接器开发注意事项
Guardian v3 不是普通目录型连接器，而是具备 per-agent reviewer conversation、live evidence delivery 和 reusable reservation 的消息板 connector：
- 不应期望它出现在普通连接器列表中；其行为由 Host 安装生命周期和 MessageBoardHost 决定。
- 若希望测试或调试，可关注 cutoff_tests 中的 board_host、PausedClockHost 等模拟方式。
- 开发时应关注 RootEvidence 的断言式可见性、Conversation 的工具白名单、ActorReviewer 的可重用 session，以及 delivery 中的 original/retained 区分。

**章节来源**
- [ext/guardian-v3/src/cutoff_tests.rs:1-150](file://codex-rs/ext/guardian-v3/src/cutoff_tests.rs#L1-L150)
- [ext/guardian-v3/src/host.rs:1-292](file://codex-rs/ext/guardian-v3/src/host.rs#L1-L292)
- [ext/guardian-v3/src/actor.rs:1-282](file://codex-rs/ext/guardian-v3/src/actor.rs#L1-L282)

### Connector 元数据格式说明
| 字段 | 类型 | 说明 |
|---|---|---|
| id | string | 连接器唯一标识 |
| name | string | 连接器显示名称；空时回退为 id |
| description | string? | 连接器描述；空会被清理 |
| logo_url | string? | 主图标链接 |
| logo_url_dark | string? | 暗色图标链接 |
| icon_assets | map? | 亮色图标资源映射 |
| icon_dark_assets | map? | 暗色图标资源映射 |
| distribution_channel | string? | 分发渠道，如 workspace |
| branding | object? | 品牌信息 |
| app_metadata | object? | 应用扩展元数据 |
| labels | map? | 标签 |
| install_url | string? | 安装页面链接；缺失时自动生成 |
| is_accessible | bool | 是否已在本地可访问 |
| is_enabled | bool | 是否启用；受政策影响 |
| plugin_display_names | list<string> | 贡献该连接器的插件展示名 |

**章节来源**
- [connectors/src/app_info.rs:1-111](file://codex-rs/connectors/src/app_info.rs#L1-L111)

## 工作区账户与公共目录差异
Connector 系统对工作区账户和普通账户做了明确区分：

| 维度 | 公共目录 | 工作区目录 |
|---|---|---|
| 发现接口 | /connectors/directory/list | /connectors/directory/list_workspace |
| 并行请求 | 普通账户只请求公共目录 | 工作区账户并行请求公共与工作区目录 |
| 可见性过滤 | 过滤 visibility=HIDDEN | 同上，但来源独立 |
| 缓存键 | 包含 is_workspace_account=false | 包含 is_workspace_account=true |
| 运行时上下文 | personal(account_id, chatgpt_user_id) | workspace(account_id, chatgpt_user_id) |
| 元数据缓存作用域 | 按后端+账户+用户+工作区分隔 | 同样按作用域隔离 |

关键区别：
- 工作区目录与公共目录独立，不会互相覆盖。
- 工作区账户在发现阶段并发拉取两个来源，提升首屏速度。
- 运行时上下文 key 通过 is_workspace_account 区分，避免跨环境共享快照。
- 目录缓存路径通过 ConnectorDirectoryCacheKey 哈希，确保不同身份互不影响。

**章节来源**
- [connectors/src/lib.rs:120-250](file://codex-rs/connectors/src/lib.rs#L120-L250)
- [connectors/src/connector_runtime/mod.rs:1-200](file://codex-rs/connectors/src/connector_runtime/mod.rs#L1-L200)
- [connectors/src/directory_cache.rs:1-113](file://codex-rs/connectors/src/directory_cache.rs#L1-L113)

## 性能与故障恢复
Connector 系统在多处对错误采取稳健策略：
- 目录缓存磁盘读取失败时记录 warn 日志并返回 Invalid。
- JSON 解析失败时删除损坏缓存文件，避免持续失败。
- schema_version 不匹配时删除缓存文件，确保升级后重新拉取。
- 元数据缓存 commit 跳过会破坏 tool_summaries 的更新。
- 运行时快照使用 watch channel 发布成功变更，避免脏读。
- 工具建议过滤器在无候选时短路，避免无意义网络请求。
- 名称规范化将空 name 回退为 connector_id，保证 install_url 始终有效。

Guardian v3 的错误恢复特点：
- root 证据采集失败且未取消时降级为 warn，不 panic 泄露证据。
- memory board 不允许 resume 旧历史，防止早期证据不可见。
- RootEvidence 拒绝快照时记录 reason，使后续 review 不必重复失败。
- ActorReviewer 在 evidence delivery 失败时 retire reviewer，避免卡死。
- Evidence cutoff 对 incomplete delivery 记录 skipped_incomplete_deliveries 并 warn。

典型恢复路径：
1. 磁盘缓存损坏 → 删除 → 下次走网络拉取 → 重新写入磁盘。
2. 元数据响应缺少工具摘要 → 保留旧摘要 → 后续补充。
3. 目录请求失败 → 上层继续处理已缓存结果或返回错误，取决于调用方。
4. 运行时快照更新 → 仅当 tools_version 变化时通知订阅者。
5. Guardian evidence 不完整 → 跳过并警告 → 下一次 complete delivery 重新路由。

**章节来源**
- [connectors/src/directory_cache.rs:1-113](file://codex-rs/connectors/src/directory_cache.rs#L1-L113)
- [connectors/src/metadata_store.rs:1-144](file://codex-rs/connectors/src/metadata_store.rs#L1-L144)
- [connectors/src/filter.rs:1-80](file://codex-rs/connectors/src/filter.rs#L1-L80)
- [connectors/src/lib.rs:500-996](file://codex-rs/connectors/src/lib.rs#L500-L996)
- [ext/guardian-v3/src/host.rs:150-292](file://codex-rs/ext/guardian-v3/src/host.rs#L150-L292)
- [ext/guardian-v3/src/actor.rs:80-170](file://codex-rs/ext/guardian-v3/src/actor.rs#L80-L170)
- [ext/guardian-v3/src/cutoff.rs:80-145](file://codex-rs/ext/guardian-v3/src/cutoff.rs#L80-L145)

## 常见问题排查

| 问题现象 | 可能原因 | 排查建议 |
|---|---|---|
| 连接器未出现在建议列表 | 连接器已被 is_accessible 覆盖或候选集为空 | 检查 accessible_connectors 与 discoverable_connector_ids |
| 目录缓存不生效 | 磁盘 schema_version 变化或 JSON 损坏 | 查看缓存文件是否被删除，确认 schema_version |
| 元数据缺少工具摘要 | 服务端响应不完整或缓存保护逻辑跳过 | 确认 include_tools 参数与 commit 行为 |
| 连接器 enabled=false | apps 配置或 requirements 约束禁用 | 检查 AppsConfigToml.default 和 apps[id] |
| 连接器 callable=false | 工具策略拒绝或 model_visible=false | 检查 AppToolPolicyInput 与工具元数据 |
| 工作区连接器未出现 | 工作区目录接口未返回或 visibility=HIDDEN | 检查工作区接口返回值与 visibility 字段 |
| 运行时快照未更新 | tools_version 未变化或快照未发布 | 检查 ConnectorRuntimeSnapshot.tools_version 与 watch 通道 |
| Guardian v3 review 不可用 | 使用了 memory storage 又 resume 旧会话 | 确认历史初始化是 New/Cleared，或使用 file storage |
| Guardian 证据不完整 | 出现了 incomplete_delivered_message | 检查 evidence_skipped 告警和 captured delivery 顺序 |
| Actor reviewer 反复重启 | evidence delivery 失败导致 reviewer retired | 检查 actor 投递队列、board message 可见性与 conversation deliver 错误 |

**章节来源**
- [connectors/src/filter.rs:1-80](file://codex-rs/connectors/src/filter.rs#L1-L80)
- [connectors/src/directory_cache.rs:1-113](file://codex-rs/connectors/src/directory_cache.rs#L1-L113)
- [connectors/src/metadata_store.rs:1-144](file://codex-rs/connectors/src/metadata_store.rs#L1-L144)
- [connectors/src/runtime_projection.rs:1-103](file://codex-rs/connectors/src/runtime_projection.rs#L1-L103)
- [connectors/src/app_tool_policy.rs:1-200](file://codex-rs/connectors/src/app_tool_policy.rs#L1-L200)
- [ext/guardian-v3/src/host.rs:150-292](file://codex-rs/ext/guardian-v3/src/host.rs#L150-L292)
- [ext/guardian-v3/src/actor.rs:80-282](file://codex-rs/ext/guardian-v3/src/actor.rs#L80-L282)
- [ext/guardian-v3/src/cutoff.rs:80-145](file://codex-rs/ext/guardian-v3/src/cutoff.rs#L80-L145)

## 结论
Connector 系统在 Codex CLI 中承担两类职责：普通连接器负责发现、合并、品牌化、运行时投影和政策控制；Guardian v3 则基于消息板把用户原始消息转化为 durable evidence，并为每个 acting agent 维护独立且可复用的 reviewer conversation。其设计强调：
- 明确的职责分层：普通 Connector 的发现链路与 Guardian v3 的证据链各自独立。
- 严格的身份隔离：工作区与个人账户在目录、缓存、运行时上下文中完全分离。
- 稳健的缓存策略：内存、磁盘、元数据、运行时快照共同保障性能与一致性。
- 可扩展的插件生态：通过插件声明与快照机制，支持多来源连接器贡献。
- 安全的政策控制：应用级与工具级策略共同决定启用与审批行为。
- 可靠的审核模型：Guardian v3 通过 RootEvidence cutoff、actor review reservation 和 live evidence delivery，保证后续审阅可见更早且已路由的用户证据。

对于普通 Connector 开发者，建议优先关注 connector_id 稳定性、AppInfo 完整性、MCP 工具元数据准确性，以及插件配置的规范性。对于 Guardian v3 集成者，应关注 Host 的 memory/board 选择、ActorReviewer 的 reservation 语义、Conversation 的工具白名单、Housekeeper/Delivery 的 retention 区分，以及 cutoff 的断言式可见性约定。