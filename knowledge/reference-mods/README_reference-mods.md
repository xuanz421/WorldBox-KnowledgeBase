---
title: 参考模组知识目录
aliases:
  - Reference Mod Knowledge Catalogue
---

# Reference Mod Knowledge Catalogue

供 AI 按开发问题查找代码思路。档案说明模组解决什么问题、怎样实现、有哪些技术取舍，并用 `file:line` 回溯证据。参考模组的源码保存在只读的外部来源中。

## 结构

```text
mod-index.md              导航根（按系统与做法定位）
catalog.json             机器可读目录（主入口）
catalog.csv              供表格筛选的档案摘要
system-matrix.csv        mod × system 矩阵（role: primary/secondary）
pattern-candidates.jsonl Z7 候选 pattern（未去重，多 mod 可同名）
unresolved.jsonl         采掘中发现的 WBKB 缺口/未解问题
mods/<mod-id>.md         每个 mod 的证据化 profile，均含 Unique Methods 段
mods/<mod-id>/           从 profile 进入的实现专题，catalog.json 的 key_files 提供相同入口
CROSS_MOD_SUMMARY.md     跨 mod 对比与覆盖总结
```

## Evidence Status

- **Verified** — 结论直接来自代码（带 file:line 证据）
- **Mostly Verified** — 主体 Verified，部分段落采样阅读或 NML API 来源待确认
- **Partial** — profile 只覆盖部分机制或来源，证据边界随条目给出

以上状态描述代码证据覆盖，实机测试单独记载。实现方向由功能目标和系统归属说明。技术取舍由更新时机、复杂度、状态与资源归属、提交顺序、恢复和兼容条件说明。Tier A/B/C 只描述实现范围。

新旧代码都可以提供有价值的实现思路。把版本、提交或包标识留在证据出处，沿用原 `ref:<mod-id>`。同一模组的两种实现值得对照时，说明各自的设计条件和成本。

## Unique Methods 筛选口径

每个 profile 的 Unique Methods 段收录「模组自有的、承载核心机制的方法」：

- **排除**：Harmony patch 管线接线（Patch Targets 表已覆盖）、配置/序列化样板、纯 getter/setter、Unity/NML 生命周期（OnModLoad 等）、UI 纯接线
- **纳入**：自定义系统 tick、状态机、算法核心、数据驱动初始化、独特存储/持久化方案
- 补丁方法体内承载完整算法时，方法本体计为独特方法（管线接线除外）；纯补丁微型模组可为 1-2 条或标注无
- 每条 = 方法签名 + 一句机制说明 + `file:line` 证据；跨树关联用 stable ID（`pattern_id` / system 路径），不建叶子互链

## 如何找实现思路

1. 用 `catalog.json` 的 `summary`、`primary_systems`、`secondary_systems` 或 `techniques` 找候选。`worldbox_api_areas` 可提示原版接入点，具体 Harmony 目标查 profile 的 `Patch Targets`。用 `system-matrix.csv` 查系统覆盖和 `primary` / `secondary` 角色。
2. 从 `profile` 看全局实现，从 `key_files` 直达相关专题。需要比较时，按模组索引里的跨模组对照找同一问题的不同做法。
3. `pattern-candidates.jsonl` 记录待提炼的候选。需要可直接复用的做法时查模块索引，通过 stable ID 回溯证据。

## Catalogue Regeneration

在 repo root 运行 `python tools/gen_reference_mod_catalog.py` 重建 `catalog.json`、`catalog.csv`、`system-matrix.csv` 和 `pattern-candidates.jsonl`。手工收录的证据随相应条目保留，修改 inline 元数据时同步 generator。新增专题在所属 profile 或上一级机制文档给出下行链接。`python tools/validate_reference_mod_catalog.py` 核对目录、系统映射、链接目标和未接入的专题。
