# AGENTS.md — WBKB Repository Rules

## Public AI Entry Point

使用仓库链接辅助开发时，先查 `README.md`、`AI-GUIDE.md` 和 `knowledge-index.md`。公开阅读只要求能访问仓库文档。源码提取、SQLite、Python 和游戏安装用于维护者的本地取证流程。

## Language

* 与用户沟通使用中文
* code identifiers / API / class / method / field / compiler errors 保持英文
* 技术性词语保持英文原文，不在术语位置翻译；解释以中文写在正文内容中

## Knowledge Organization (Obsidian)

知识库结构组织的完整规则在根目录 `knowledge-organization-rules.md`（Top-Level Index Authority / Index Responsibilities / Naming Rules / File Name vs Display Name / Recursive Forest / Weak Balance / Link Rules / Independent Markdown Files / Placement Decision / Maintenance Checklist）。md 的创建、管理、归纳、分类、拆分、接入与命名一律先参考该规则；整理 knowledge/、新建或移动知识文档前必读。

不变量速览（细节以上述文档为准）：

* 总索引固定三个：源代码索引（`knowledge/systems/`）/ 模组索引（`knowledge/reference-mods/`）/ 模块索引（`knowledge/patterns/`）；未经用户明确要求不得增删、合并、改名、调层级
* 链接只沿 index / branch → child 方向；跨 system / tree / sibling 引用一律使用 stable ID（`pattern_id` / `ref:<mod-id>` / system 文件路径），不建叶子横向互链
* 连接 ≠ 相关：链接只承载导航需要，内容相关性用 stable ID / 纯文本 provenance 承载；会用扩展测试判定——同类链接若随条目数线性增长即属重复索引，退回 stable ID
* 孤立 md 仅限「无连接性 + 无连接需求」同时成立：有连接需要的必须接入森林，无连接需要的尽可能不连接
* `knowledge/patterns/` 与 `knowledge/reference-mods/` 受 validators 强制结构约束，散落独立 md 不适用（见 Editing knowledge/）

## Core Principle

WBKB 的核心目标是：

> 将昂贵的一次性代码调查转换成可持续复用、可自动重建、可快速查询的结构化知识。

回答 WorldBox modding 问题前，按问题选知识入口。

* 原版 API 和调用链查 `knowledge/systems/catalog.json`，需要精确证据时用本地 `wbkb` 查 WorldBox 或 NeoModLoader 快照。
* 模组实现方向与技术取舍查 `knowledge/reference-mods/catalog.json`。按机制检索，新旧实现的版本和行号用于证据溯源。
* 可复用实现查 `knowledge/patterns/catalog.json`。`pattern_id` 是模块稳定 ID。

## Commands

首次 setup（repo root）：

```powershell
dotnet tool restore                                  # ilspycmd，版本钉在 .config/dotnet-tools.json
pip install -r tools/wbkb/requirements.txt
```

修改代码或 `knowledge/` 后，从 repo root 运行以下验证。RAG 测试使用 fake embedding backend。

```powershell
Push-Location tools/wbkb
python -m pytest tests -q
Pop-Location
python tools/validate_patterns.py
python tools/validate_reference_mod_catalog.py
```

CLI 入口（必须在 `tools/wbkb` 下运行——包未安装，靠 cwd import）：

```powershell
cd tools\wbkb
python -m wbkb discover                              # 写 config/wbkb.local.json + 更新 registry/manifest
python -m wbkb doctor
python -m wbkb extract worldbox|neomodloader|status  # --force 才强制重建
python -m wbkb index all|status                      # complete unified rebuild，~20s
python -m wbkb search|symbol|refs|callers|callees|derived|overrides|string|show|stats
python -m wbkb vector build                          # 语义索引（heavy deps）
python -m wbkb semantic "query"                      # 需先 vector build
```

## Environment Gotchas (Windows)

* 控制台默认 cp1252：`stats` 等命令输出非 ASCII（`→`）会 `UnicodeEncodeError`。先 `$env:PYTHONUTF8='1'`。
* `semantic` 每次进程内加载 bge-m3（sentence-transformers + torch，模型 `BAAI/bge-m3`），单次查询可能数分钟、首次需联网下载模型；索引查询不需要它。
* `WBKB_ROOT` 环境变量可覆盖 repo root（`__main__.py: repo_root()`）。

## Repo Facts

* 查询类命令依赖本地 index `data/generated/index/wbkb.db`（git-ignored；缺失时先 `index all`）。
* vector 索引在 `data/generated/vector/`（local qdrant + `state.json`），语料 = `knowledge/` + `docs/` 全部 markdown。
* 幂等约定：`extract` / `index` / `vector build` 输入未变时返回 `UNCHANGED`，只有 `--force` 才重建。
* `manifests/source-registry.json` 进 Git，只存源身份（hash / 版本 / 稳定 ID `worldbox` / `worldbox-publicized` / `neomodloader` / `ref:<name>`），禁止绝对路径（tests 强制）；本机路径只存在于 `config/wbkb.local.json` 与 `data/cache/source-registry.local.json`（均 git-ignored）。
* 源发现优先级：explicit override → local config → `WBKB_WORLDBOX_ROOT` → Steam library 探测 → 交互输入。
* 查询结果均带 snapshot 相对路径 `relative_path:line`（无机器路径）；`show` 只接受 snapshot 内相对路径（path traversal 防护）；`--source worldbox|neomodloader` 过滤；多数命令支持 `--json`。
* commit 约定：`vX.Y.Z <短描述>`（见 `git log`）。

## Editing knowledge/

validators 硬编码期望条数并校验结构；增删条目必须同步多处：

* patterns：`catalog.json` + `<category>/<id>.md`，文件必须含固定 section 集（`# Pattern:` / `## Status` / `## Goal` / … 完整列表见 `tools/validate_patterns.py`）且正文引用 `.cs:行号` 证据；不在 catalog 的散落 `.md` 会被拒。
* reference-mods：`catalog.json` / `catalog.csv` / `system-matrix.csv` / `mods/<mod-id>.md` 的 ID 与条数必须一致。`primary_systems` 必须等于 matrix 的 role=primary 系统集合。`key_files` 由 profile 的下行链接生成。

## Source Reliability

- 原版行为以 WorldBox 源码或 `Assembly-CSharp` 为准。加载器行为以 NeoModLoader 代码为准。`wbkb search / symbol / refs / show` 用来定位这些代码证据。
- 模组实现以对应模组的实际代码为准，证据版本只定位那份实现。
- 无法取得对应代码时，使用现有证据文档，明确索引解析边界和推断范围。把实机结果与静态结论分开记录。

## Evidence Status

知识必须标注证据状态，实际词汇（validators 强制）：

* patterns: `Strong Verified` / `Verified` / `Mostly Verified` / `Inferred`（Inferred 不得进默认库）
* reference-mods: `Verified` / `Mostly Verified` / `Partial`

## Read Policy

优先：

`search -> targeted read -> broader read only if necessary`

禁止无目的递归读取全部源码。

## Repository Boundaries

WBKB 自身允许修改。

以下均默认 read-only external sources：

* WorldBox
* Assembly-CSharp
* NeoModLoader
* Reference Mods
* Consumer mod projects

WBKB must never inspect or depend on consumer mod projects for source discovery.

## Generated Data

自动生成内容必须尽可能可重建。

不要把大型二进制、缓存和完整外部源码无脑提交到 Git。

## Git

* 不自动 force push
* 不覆盖用户修改
* commit 只包含当前任务
* destructive Git operations 禁止（`reset --hard` / `clean -fd` 等）

## Efficiency

避免：

* 无意义 Review
* 重复总结
* 重复扫描
* 一个 symbol 为了确认 API 扫完整代码库
* 为了"完整"生成大量低价值自然语言摘要

## Stop Condition

任务完成即停止。

不要顺手实现任务外功能。
