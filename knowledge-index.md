---
title: 知识库索引
aliases:
  - WBKB Index
---

# 知识库索引（WBKB Index）

WBKB 的三棵知识树供 AI 按开发问题选用。各入口负责各自的证据和导航。

## Knowledge Trees

| 树 | 入口 | 回答的问题 |
| --- | --- | --- |
| 源代码 | [源代码索引](knowledge/systems/system-index.md) | 原版 API 在哪里，调用链、生命周期和数据归属是什么？ |
| 模组 | [模组索引](knowledge/reference-mods/mod-index.md) | 类似需求有哪些代码实现，技术取舍在哪里？ |
| 模块 | [模块索引](knowledge/patterns/module-index.md) | 哪些做法已经提炼成可复用模块，接入时有哪些前提？ |

先按问题选入口。设计实现时可以先比较模组思路，再查原版 API 和可复用模块。确认原版行为时直接查源代码索引。

## Repo & Tooling

- [knowledge-organization-rules.md](knowledge-organization-rules.md) — Obsidian 知识组织 authoritative 规则（总索引权威 / Recursive Forest / Link Rules / 独立 md 判定）
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — 本地代码索引、公开知识库及数据流
- [docs/REFERENCE_MOD_RESEARCH_R2.md](docs/REFERENCE_MOD_RESEARCH_R2.md) — R2 批次调查记录
- [schemas/wbkb-schema-v1.md](schemas/wbkb-schema-v1.md) / [schemas/wbkb-schema-v2.md](schemas/wbkb-schema-v2.md) — structured data schema
- [AGENTS.md](AGENTS.md) — 仓库协作规则

## 跨树引用约定

- 模块（Pattern）：`pattern_id` 即模块稳定 ID（如 `register-godpower`；机器可读目录 `knowledge/patterns/catalog.json`）
- Mod：`ref:<mod-id>`（机器可读目录 `knowledge/reference-mods/catalog.json`）
- System：system_id + 文件路径（如 `economy/jobs.md`；机器可读目录 `knowledge/systems/catalog.json`）
- 源码证据：`relative_path:line`。原版和加载器可通过本地 `wbkb` 查询，参考模组的行号对应各档案注明的证据来源。
