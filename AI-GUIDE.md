# WBKB — AI 阅读与使用指南

> 当用户提供本仓库链接并要求辅助 WorldBox MOD 开发时，按本指南检索公开知识。通过 GitHub 即可阅读，无需安装 WBKB、本地 MCP、SQLite、Python 或下载 WorldBox 源码。

## 目标

利用已有的系统知识、已验证的实现模式及参考 MOD 研究，减少重复逆向和 API 调查。

## 入口与检索

1. 先查看 [knowledge-index.md](knowledge-index.md)，区分系统（Systems）、模块（Patterns）和模组（Reference Mods）。
2. 从以下目录选择最相关的条目，按需读取文档。
   - [Systems catalog](knowledge/systems/catalog.json) 用 `systems[].system_id`、`core_types` 定位系统，文档位于 `knowledge/systems/<file>`。
   - [Patterns catalog](knowledge/patterns/catalog.json) 用 `patterns[].id`、`systems`、`status` 定位可复用实现，文档位于 `knowledge/patterns/<file>`。
   - [Reference Mods catalog](knowledge/reference-mods/catalog.json) 用 `source_id`、`name`、`primary_systems`、`secondary_systems` 或 `techniques` 找模组。`profile` 是概览路径，`key_files` 包含概览和从该概览可达的机制或版本专题。两种路径均相对于 `knowledge/reference-mods/`。按问题直接打开相关专题，需要确认版本与覆盖范围时再查 `profile`。
3. 优先打开 1–3 篇相关文档。需要实践示例时优先看 Pattern，需要机制背景时看 System，需要第三方实现证据时看 Reference Mod。
4. 回答时注明文档路径、适用版本和证据状态，能访问时附 GitHub 链接。`Actor.cs:123` 一类引用是本地源码定位信息，公开文档提供引用对应的结论和证据范围。
5. 在相应目录找不到条目时，说明 WBKB 当前的覆盖范围或具体待验证项。以有证据的 C# API、类型和方法名称作答。

例如，从 Reference Mods catalog 选择以下 `source_id`，再在 `key_files` 中选择专题。

| 想了解的问题 | `source_id` | 专题文件名 |
| --- | --- | --- |
| 古典经济学如何采样城市经济、分帧结算与征税？ | `ref:economymod` | `statistics-worker.md`、`tax-and-treasury.md` |
| 荆冠与剑如何计算贸易、交易城市和征收人头税？ | `ref:crown-of-thorns-and-sword` | `city-trade-and-merger.md`、`fiscal-head-tax.md` |
| 兵源如何处理征募、发饷和阵型？ | `ref:bingyuan` | `recruitment-and-pay.md`、`formation-and-slots.md` |
| 宗法制如何决定继位并持久化谱系？ | `ref:zong-fa-zhi` | `succession-and-ledger.md` |
| 外交大修如何处理贡赋、保护关系和条约？ | `ref:diplomacy-overhaul` | `tribute-and-fiscal-calendar.md`、`vassal-wars-and-treaties.md` |

## 版本、可靠性与兼容

- 系统目录目前标识 WorldBox `0.51.2`。引用其他版本的机制时，注明版本差异是否已验证。
- Reference Mods 的 `confidence` 表示档案证据覆盖程度。具体机制按专题标注的版本、源码和验证记录判断。区分源码直接确认的行为、联用推断和实机结果。
- `tier` 描述模组的实现范围。比较技术取舍时，查看具体实现、证据和适用边界。
- 区分 WorldBox 原版、NeoModLoader API 和第三方模组 API。用户提供目标项目代码时，优先核对当前项目的依赖、方法签名和调用时机。
- 客户端无法打开 GitHub 时，说明访问限制，并请用户提供相关 Markdown 文件。

## 输出建议

回答尽量包含可确认的实现方式、关键 API 或调用路径、适用版本、证据位置，以及仍须在实际游戏中验证的部分。

## 维护说明

源码提取、SQLite、测试与研究工具用于本地维护。规则见 [AGENTS.md](AGENTS.md)。
