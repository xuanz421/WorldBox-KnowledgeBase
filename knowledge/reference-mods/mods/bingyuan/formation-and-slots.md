---
title: 兵源 Plus+1 军队阵型驱动与站位分配
---

# 军队阵型驱动与站位分配

证据为本机 `Mods/兵源/` Plus+1 源码。阵型由单独的 config 开关控制。

## 驱动与军团状态

`Formation.InstallDriver` 反射选择 `ArmyManager.update(float)`，找不到时尝试单参同名方法，安装失败才进入 fallback。两个入口都走 `Tick` 的时间节流。Brigade 以队长 Actor ID 为键，`StepArmy` 按队长附近地形和战斗状态更新真实或虚拟 anchor。无效队长直接跳过，成员收集排除队长、无效 Actor 与不在同岛者，只查看原列表前 4000 项（`Code/Formation.cs:87,236-300,377-498`）。

## 站位几何与分配

1. `BuildMarch` / `BuildBattle` 产出沿前向、横向偏移的 slot，战斗阵型按近战/远程数量分别生成。必要时放大横向间距。队长固定在 slot 0，其他成员先尝试同角色的旧 slot，再按各自角色的 cursor 找空位（`Code/Formation.cs:574-630,669-704`）。
2. `RefreshReserved` 解除旧预留，再将 slot 投影到 WorldTile 并把坐标键登记给军团。释放时重查所有者，避免删除已被别的军团覆盖的预留。登记对同一个 tile 直接赋值，重叠时记录以最后写入者为准（`Code/Formation.cs:1744-1777`）。
3. `Guide` 根据 Actor 与 slot 的距离选择清理目标并走回、普通拉回或战斗中等待。逃跑中的单位从 `PushOne` 提前退出。额外的 Harmony gate 介入原版选敌与追击入口，减少单位走出编队。主驱动明确从 `Dispatch` 调 `Guide`，同时保留单独的 `BehaviourTaskActor` 注册与行为实现（`Code/Formation.cs:1358-1433`、`Code/FormationGate.cs:11-31`、`Code/FormationTask.cs:10-43`）。

## 缓存失效边界

角色分类优先复用 Actor ID 在 `RoleCache` 中的结果，缺失时根据远程检测和攻击距离计算。当前源码的清理点为整组清理和容量阈值。阵型重建 signature 则只有成员 ID 序列与计数，重建条件另含模式、间距及展开状态。原成员在同一阵型里换装时，缓存可能仍给出旧兵种，即使拿到新兵种，单独改变兵种也不会使成员 signature 变化。这个结论来自当前失效条件，换装后的实机站位仍待观察（`Code/Formation.cs:426-431,449-498,510-528,2058-2075`）。

可复用点是把阵型几何、稳定 slot 分配和原版 AI 的局部约束分开。复用 cache 或重建签名时，应把会改变布局的成员属性纳入失效条件。
