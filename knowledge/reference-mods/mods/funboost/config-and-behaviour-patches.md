---
title: 趣玩增益 1.1.6 配置回调、快速入库与殖民重入
---

# 配置回调、快速入库与殖民重入

证据为 `Mods/FunBoost_1.1.6/` 和 WorldBox 0.51.2 snapshot。

## 开关与补丁生命周期

`default_config.json` 为快速入库和殖民分别绑定静态 callback，改变时只更新各自 bool。常规设置检查发生在补丁入口。`Main.Reload` 则按 Harmony ID 拆掉原有补丁再重装。殖民的决策频率和优先层写在 `DecisionsLibrary.init` Postfix，已初始化资产的字段需要另行刷新，单纯 callback 只影响后续 gate（`default_config.json:53-58,81-86`、`Code/config.cs:22,69`、`Code/Main.cs:12-39`、`Patch/KingdomColonizationPatch.cs:36-46`）。

## 两类原版行为接管

- **快速入库**：原版 `BehCheckHasResources.execute` 仅依据是否携带资源，决定后续行为是否继续。启用后，Prefix 遍历随身库存，直接写第一个可用且报告有空间的仓库，凭请求数量发 loot，并清空库存、任务和后续行为。没有可用仓库时，`OpAddResources` 返回 void 且调用者仍会发对应 loot 并清背包。该分支存在资源与奖励脱节的静态路径（WorldBox `BehCheckHasResources.cs:3-12`，`Patch/ResourcePatch.cs:5-35`）。
- **额外殖民**：原版行为结果为 Continue 时，Postfix 用同一 Actor 重入一次，期间跳过原来的空城人口约束。Actor ID set 防止同一 Actor 递归，finally 清理 ID 和临时 flag。flag 为共享静态值，恢复为 false，嵌套时没有保留上一层旧值；入口也在判空前访问 Actor ID（`Patch/KingdomColonizationPatch.cs:8-32`）。

可复用点是用配置短路使不同玩法独立生效。完整替换资源行为需要明确库存实付、奖励和任务退出的先后，再验证满仓和找不到仓库的情况。
