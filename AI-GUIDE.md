# WBKB — AI 阅读与使用指南

> 通过 GitHub 检索即可开始。需要精确核对原版源码时，再用已有的本地索引或目标项目证据。

## 按问题选择入口

| 问题 | 目录和查法 |
| --- | --- |
| 查原版 API、数据归属和调用时机 | 从 [Systems catalog](knowledge/systems/catalog.json) 按 `system_id` 或 `core_types` 找条目，打开 `knowledge/systems/<file>`。需要更精确的签名或调用点且有本地索引时，用 `wbkb symbol`、`refs`、`show` 核对。 |
| 找实现思路、比较同一需求的做法 | 从 [Reference Mods catalog](knowledge/reference-mods/catalog.json) 的 `summary`、`primary_systems`、`secondary_systems` 和 `techniques` 缩小范围。`profile` 是模组概览，`key_files` 包含概览和可达专题。路径都相对于 `knowledge/reference-mods/`。 |
| 找可直接借用的模块 | 从 [Patterns catalog](knowledge/patterns/catalog.json) 按 `title`、`systems` 和 `status` 找条目，打开 `knowledge/patterns/<file>`。先看前置条件、最小实现和失败边界。 |

自然语言入口见 [知识库索引](knowledge-index.md)。每次先读能回答问题的少量条目，再按证据缺口扩展。

## 从需求找到实现思路

1. 先确定需要解决的机制，例如税源选择、按年去重、继位提交、存档恢复或分帧处理。想知道多个模组怎么处理同一机制时，用模组索引的跨模组对照缩小范围。
2. 分别说明**实现方向**和**技术取舍**。方向写它解决什么问题。取舍写从哪触发、怎样组织状态、何时提交、失败后怎么处理，以及有哪些性能或兼容成本。`tier` 只描述实现范围，`confidence` 只描述档案的证据覆盖。
3. 新旧实现都按机制检索。用版本、提交和 `file:line` 交代分析来源。确有新旧差异影响落地时，再明确差异在哪个条件或调用点发生。
4. 给出接入方案前，回到游戏本体证据核对具体 API、调用时机和数据归属。涉及加载器时查对应 NeoModLoader 证据。需要第三方模组接口时查那份目标源码。

例如，设计年度税收可以先比较 `ref:economymod` 的 `loot` 税链与 `ref:crown-of-thorns-and-sword` 的个人 `money` 人头税，再查 `ref:diplomacy-overhaul` 的贡赋和年度账本。选定税源后，回到原版 `BehActorGiveTax`、`CityResources` 和目标项目核对写入位置。模组档案提供设计样本，原版调用事实以对应源码为准。

## 回答与证据

- 写清需求、采用的实现思路、关键取舍和落地前需要核对的 API。列出支撑结论的文档或 stable ID。
- 分开标注代码直接确认的行为、据此推断的联用结果，以及实际运行结果。`Actor.cs:123` 一类引用可用于定位本地源码，公开文档记录的是该证据支持的结论。
- 找不到证据时，指出具体待查的类、调用点或运行场景。客户端无法读取 GitHub 时，请用户提供相关 Markdown 或源码片段。
