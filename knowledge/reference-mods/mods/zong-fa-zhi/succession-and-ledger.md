---
title: 宗法制 2.4.0 王位空悬、继位提交与账本保护
---

# 王位空悬、继位提交与账本保护

证据为本机 `Mods/ZongFaZhi2.4.0/` 的 2.4.0 源码和 WorldBox 0.51.2 snapshot。本节追踪 `KernelTakeover` 安装的继位入口。

## 空悬状态与择人

- `takeover_execute` 对存活君主和原版冷却期放行。其余情况交给 `CheckKinglessKingdom`。该服务先检查无城与 Pending 冷却，再记录旧皇家氏族的姓、清理已灭绝氏族、收集候选并调用纯函数 `SuccessionKernel.SelectKing`。只在 Pending 时尝试入继或空悬到期处理，异常时设置本游戏年重试门并维持接管（`Code/Patches/KingdomSuccessionPatch.cs:57-105`、`Code/Lineage/PatriarchalSystem.cs:542-610`）。
- `king_vacant_since` 记录首次裁定空悬年。到期时冻结城池与候选快照，计算分区方案；无法形成分区时尝试摄政，继而尝试并入已有君主的邻国，最后可保持空悬并重置计时。这个计时与本游戏年 Pending gate 分工明确，老存档缺字段时从本次判定年开始计（`Code/Lineage/PatriarchalSystem.cs:620-693`）。

## 世界写入与事件记录

1. `SuccessionEffects.Commit` 分配事务 ID 给账本关联。正常继位从 Actor ID 查真实对象，在立君前冻结前任国名、领主与忠诚等信息，并先写幼主辅政记录（`Code/Lineage/SuccessionEffects.cs:50-94,195-225`）。
2. 提交阶段设置 Kingdom/Actor 范围的事务状态，允许内部 `setKing` 并抑制原版自动设皇家氏族。`InstallKing` 先处理军职、城主和迁入国都，再调用 `setKing`。事务标记在 finally 清理，后续写法统及皇家氏族，清空悬时间、使预览失效并按情况检查反叛（`Code/Lineage/PatriarchalSystem.cs:981-1008`、`Code/Lineage/SuccessionEffects.cs:225-291,337-381`）。
3. `LineageLedgerPatch` 在 `setKing` 前采前任及先祖，Postfix 核对当前君主 ID 和入参相同才记录即位，读档时另清编年状态。事务 ID 能把紧邻的史书事件关联起来，世界写入中的职业、城市和王位动作仍需要单独处理失败恢复（`Code/Patches/LineageLedgerPatch.cs:95-143`、`Code/Lineage/SuccessionEffects.cs:225-265,337-351`）。

外部 `setKing` 没有事务标记时，读档及首任君主有明确放行规则，其余受性别法和同一人在该国是否已即位的限制。外交大修的共和国逻辑也会触发同一入口。哪些 Prefix 先读到已写入的君主，取决于实际安装和执行顺序（`Code/Lineage/PatriarchalSystem.cs:981-1008`，外交大修 `Code/Government/Regime.cs:174-185,238-249,458-485`）。

## 地图与 sidecar 的一致性

- 原版 `SaveManager.saveMapData` 可在捕获写盘异常后返回 `SavedMap` 对象。宗法制在保存前后读取目标地图文件的存在、修改时间和长度，确认本次有写入后才更新槽内谱系。识别成功仍是启发式判断，同时间戳同长度时可能漏判，地图和谱系也可能只有前者写成功（WorldBox `SaveManager.cs:126-174`，宗法制 `Code/Patches/LineageLedgerPatch.cs:183-217`、`Code/Utils/SaveFileStampCore.cs:39-55`）。
- `DurableJsonFile` 流式写 `.tmp` 并 flush 到磁盘，保留上一代备份再换档，替换失败尝试用备份恢复。账本读取可恢复缺失的正档，区分暂时无法读取、检测到较新版本、格式损坏等情况，并对相应存档进入只读态，避免空账本覆盖原文件。主账本和宗子表各自保存，宗子表失败不会使主账本保存返回失败（`Code/Debug/DurableJsonFile.cs:40-45,59-110`、`Code/Debug/LineageLedger.cs:1102-1178,1426-1444`）。

## 可复用做法

确定性的候选决策、世界写入、审计和磁盘恢复各有自己的证据边界。对这种附带 sidecar 的历史系统，可复用版本先验检查、上代备份和临时失败只读。当前源码足以确认这些分支，王位模组联用和故障恢复效果仍待实测。
