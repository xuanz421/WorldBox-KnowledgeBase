---
title: 宗法制
aliases:
  - ZongFaZhi
---

# 宗法制

## Identity

- Source ID: `ref:zong-fa-zhi`。包 `Mods/ZongFaZhi2.4.0/`，`2.4.0`，236 个 C# 文件。声明与说明列 Inmny 原作及宗法扩展维护者（`mod.json:2-7`，`模组简介.txt:3-7`）。
- 与 `ref:chinesename` 同用 GUID `一米_中文名`。这两套实现有各自的 profile，保留来源关系。
- Confidence: Mostly Verified。2026-12-03 静态追踪继位内核、落地、账本和补丁入口。

## Purpose

在中式命名上增加归族、字辈、宗子继承、太守任命、王位与摄政、国史和族谱。宗子与王位分别决策，旧对象命名口径见包内说明。

## Systems

- Primary: Clan, Kingdom, Save/Persistence, Events
- Secondary: Actor, City, Culture, UI

## Key Implementation

`ModClass.OnModLoad` 用程序集扫描发现 `IPatch` 并逐个安装。继位 patch 负责取世界请求，`SuccessionKernel` 使用候选与政权快照作决定，`SuccessionEffects` 再写回游戏，并用 transaction ID 关联传承账本事件。内核可独立研究候选优先级，提交则依赖原版的实体与补丁闸门（`Code/ModClass.cs:51-80`，`Code/Patches/KingdomSuccessionPatch.cs:59-108,135-147`，`Code/Lineage/SuccessionKernel.cs:11-16,43-132`，`Code/Lineage/SuccessionEffects.cs:32-94`）。

## Unique Methods

- `SuccessionKernel.SelectKing / SelectChief` — 通过两套请求分别裁定王位和宗子（`Code/Lineage/SuccessionKernel.cs:43-132,222-286`）。
- `SuccessionEffects.Commit` — 按继承、摄政、裂国等 outcome 分发动作，finally 清除账本事务上下文（`Code/Lineage/SuccessionEffects.cs:50-94`）。
- `GenealogyArchive.RequestFlush / FlushIfPending` — 将分宗/即位后的诊断快照延迟到帧边界，正式保存从单独的 `Save` 入口进入（`Code/Lineage/GenealogyArchive.cs:43-77`）。
- `DurableJsonFile.WriteJson / Commit` — 流式生成临时 JSON，按配置留上一代并换档，避免先生成整份 JSON 字符串（`Code/Debug/DurableJsonFile.cs:29-83`）。

## Topics

- [王位空悬、继位提交与账本保护](zong-fa-zhi/succession-and-ledger.md) — 从空悬候选与继位闸门追到史书入账、存档侧写和版本防护。
- [亲缘证明、族谱索引与分宗](zong-fa-zhi/kinship-and-clan-splitting.md) — 生物与法定亲缘、脏族分帧巡检、建新族和成员迁移。

## Techniques

快照输入、纯决策 core、行为提交、事件关联 ID、延迟落盘与备份。事务上下文关联可追踪事件；世界写操作是否完整回滚需要按各个 outcome 检查。

## Compatibility

无王时接管 `KingdomBehCheckKing.execute`，通过 `Kingdom.setKing` 与 `Kingdom.trySetRoyalClan` 闸门控制写入。与外交大修的绝嗣/共和国路径和荆冠与剑的继承人 Postfix 存在共享入口；静态证据尚不能说明加载后的实际顺序。两个中文名包同时留有正常 `mod.json`，实际选中的包需查看 Loader 日志（`Code/Patches/KingdomSuccessionPatch.cs:59-108,135-147`）。
