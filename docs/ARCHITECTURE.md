# WBKB Architecture

WBKB 为 AI 开发 WorldBox 模组提供公开知识，并用本地工具核对代码事实。公开文档与本地工具通过 stable ID 和相对源码位置关联。

## 知识与数据流

```text
WorldBox Assembly-CSharp ──→ 本地源码快照 ──→ SQLite 代码索引 ──→ 源代码索引
NeoModLoader assemblies ───→ 本地源码快照 ──→ SQLite 代码索引（加载器证据）
Reference Mods ────────────→ 针对机制阅读源码 ────────────────→ 模组索引
原版行为与模组实现证据 ─────→ 提炼接入条件和可复用做法 ────────→ 模块索引
```

- **源代码索引**（`knowledge/systems/`）整理 WorldBox 本体的系统、类型、调用链、数据归属和生命周期。SQLite 提供更细粒度的原版代码查询，也可以按独立来源查询 NeoModLoader。
- **模组索引**（`knowledge/reference-mods/`）整理模组如何实现某个机制、工程上的取舍和失败边界。`catalog.json` 指向概览和专题。具体证据保留在对应档案，目录可按机制和技术检索。
- **模块索引**（`knowledge/patterns/`）整理可复用的做法和接入条件，通过 `pattern_id` 查找。引用原版和模组证据时使用对应路径或 stable ID。

SQLite 的索引对象是 WorldBox 和已提取的 NeoModLoader 快照。模组目录由档案和人工分析生成。扫描参考模组只用于发现来源，模组源码保持在外部只读目录。

## 本地源码发现与提取

| 步骤 | 输入与输出 |
| --- | --- |
| `wbkb discover` | 根据显式配置、本机配置、`WBKB_WORLDBOX_ROOT`、Steam 探测或交互输入定位来源。`config/wbkb.local.json` 和 `data/cache/source-registry.local.json` 保留本机路径，`manifests/source-registry.json` 记录可移植来源身份。 |
| `wbkb extract worldbox` | 用固定版本的 `ilspycmd` 提取 `Assembly-CSharp`，将通过校验的快照写入 `data/generated/worldbox/snapshots/`。快照 ID 由游戏版本和程序集 hash 决定，提取状态同时核对 extractor 版本。 |
| `wbkb extract neomodloader` | 从 registry 中登记的 NeoModLoader 核心 assemblies 提取独立快照，依赖程序集作为 external 引用处理。 |
| `wbkb doctor` | 检查来源配置、快照和本地索引状态。 |

外部游戏、加载器和参考模组目录保持只读。源码发现只使用配置和发现流程所记录的来源。完整反编译快照可从已登记的程序集重建，保存在本地。

## SQLite 代码索引

`wbkb index all` 构建 `data/generated/index/wbkb.db`。它用 tree-sitter 解析 C#，先建立声明索引，再解析类型引用、符号引用、调用边和继承关系。`sources` 表保留各快照的独立身份。统一重建会纳入可用的已提取来源。

- 声明层保存类型、方法、字段、属性、字符串、源码位置等事实。引用层通过继承、作用域、参数和 overload 信息解析目标。
- 引用状态保留 `resolved`、`ambiguous`、`unresolved` 和 `external`。调用边按编译期目标记录，运行时派发的候选实现经继承查询分析。
- `search`、`symbol`、`string` 查声明和文本。`refs`、`callers`、`callees`、`derived`、`overrides` 查关系。`show` 读取快照内的 `relative_path:line`。多数查询支持 `--json`。
- 无输入变化时可复用提取和索引结果。索引身份考虑源快照、schema、indexer 和 resolver 版本。解析失败保留文件状态，超过阈值会拒绝发布数据库。

## 公开知识检索

GitHub 发布 `knowledge/` 内的 Markdown 和 catalog。AI 按问题选择入口，再打开相关文档。`file:line` 说明本地证据位置，第三方模组档案中的版本或提交标识所读实现。原版 API 按目标游戏的来源核对。

维护者可以用 `wbkb vector build` 构建 `data/generated/vector/`，再用 `wbkb semantic` 检索 `knowledge/` 与 `docs/` 的 Markdown。这个可选的文档索引使用 `BAAI/bge-m3` 和本地 Qdrant。SQLite 查代码事实，语义检索帮助找相关文档。

## 目录职责

| 目录 | 内容 |
| --- | --- |
| `knowledge/` | 源代码、模组和模块三棵知识树 |
| `tools/` | 源发现、提取、结构化查询、语义检索和目录验证 |
| `schemas/` | SQLite schema 和字段语义 |
| `manifests/` | 来源版本、hash 和 stable ID |
| `config/` | 本机配置及可提交的配置模板 |
| `data/raw/`、`data/generated/`、`data/cache/` | 本地原始输入、生成产物和缓存，Git 只保留必要的目录占位 |

维护命令见 [AGENTS.md](../AGENTS.md)。知识的放置和链接规则见 [knowledge-organization-rules.md](../knowledge-organization-rules.md)。
