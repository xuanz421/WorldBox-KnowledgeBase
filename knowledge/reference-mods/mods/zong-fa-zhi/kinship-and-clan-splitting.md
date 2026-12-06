---
title: 宗法制 2.4.0 亲缘证明、族谱索引与分宗
---

# 亲缘证明、族谱索引与分宗

证据为本机 `Mods/ZongFaZhi2.4.0/` 2.4.0 源码。本文追踪宗族分支，王位决策和保存流程见 profile 中的继位专题。

## 图、索引与可复核的证明

`GenealogyArchive` 以账本持有的 `KinGraph` 提供共享 `KinIndex`。Graph 写节点时推进 revision、通知 observer；`KinIndex.For` 用图对象及 revision 复用索引，正常更新由 observer 增量处理，版本对不上时重建。节点父母、DNA 或显示关系变化时清过时祖先闭包。子女索引与闭包各有自己的失效范围（`Code/Lineage/GenealogyArchive.cs:18-29`、`Code/Utils/KinshipCore.cs:148-191`、`Code/Lineage/KinIndex.cs:206-221,402-408,460-514,610-614`）。

`GenealogyRepository.Prove` 按指定世系法取两端祖先闭包。直接祖先优先，旁支选择路径距离和最低的共祖，同分按 ID 决定。证明有环、端点缺失、闭包不全且找不到连接时，可返回 `Unknown`。如果合法继承线未连接，但检测到生物亲缘桥接，也保留 `Unknown`。返回 `Unrelated` 需要两侧完整且未发现桥接。候选进入分宗判断前可复核路径段、端点和深度（`Code/Lineage/GenealogyRepository.cs:51-126,169-235`）。

## 从事件到分宗计划

1. 继任宗子的 `Clan.setChief` Postfix 检查资格与摄理标记，只登记脏族。年度阶段挑选有预算的待办，`PumpPendingClanSweep` 每次取一族，重新查当前宗子和王位快照后求证。失败的族可重新标脏并在后续年度重试（`Code/Patches/ClanBranchSplitPatch.cs:22-71`、`Code/Lineage/PatriarchalSystem.cs:1584-1661`、`Code/Patches/LineageYearlyPatch.cs:154`）。
2. `TrySplitBranches` 使用巡检周期与单族配额。每次先找候选，组装 `ClanSplitRequest` 后交 `DecideClanSplit`。判定先查谱系证明、候选性别、宗子线与君统线，再查配额、房祖可证性、世次和承嗣保护。不能证明的情况保留原支系（`Code/Lineage/PatriarchalSystem.cs:2321-2359,2455-2497`、`Code/Lineage/PatriarchalConstitution.cs:191-268`）。
3. 提交先用 `newClan` 建新族，若返回原族则终止。确认新族后才绑定宗支键，按合法后代的广度优先顺序规划迁移。规划器用精确新族人数和容量截取名单，执行时逐一重查存活与原族成员资格，迁移后作废两边的人数缓存并登记编年。没安排进容量的后代留在原族（`Code/Lineage/PatriarchalSystem.cs:2780-2869`、`Code/Lineage/GenealogyRepository.cs:137-166`、`Code/Lineage/ClanBranchPlanner.cs:22-48`）。

## 可复用做法与验证边界

这套实现给亲缘结论保留可复核的路径及未知状态，并将事件标脏、按预算求证、实体迁移分开。候选排序、迁移计划和实际提交承担不同职责。计划阶段计算的 `LeftBehind` 只统计容量阻止的候选，执行阶段因对象失效跳过的成员不会补记到该数。大族的处理成本、旧谱系的缺边和迁移中途异常仍需要验证（`Code/Lineage/ClanBranchPlanner.cs:33-48`、`Code/Lineage/PatriarchalSystem.cs:2841-2869`）。
