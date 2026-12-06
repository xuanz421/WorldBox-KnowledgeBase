---
title: 鬼谷修仙重制版 1.0.6.8 世界切换与读档分帧恢复
---

# 世界切换与读档分帧恢复

证据为 `Mods/Guigu_Cultivation_Reset1.0.6.8/`。

## 三段恢复流程

1. **清理旧世界**：`on_world_loaded` 回调先调用 `ClearDeferredQueuesForWorldReset`。它重置帧预算、取消旧的重数据与 Actor batch、执行清理注册表，并清掉延迟队列和按 Actor ID 收集的待重算项（`Code/ModEntry.cs:493-506`、`Code/Core/ModOptimization.cs:199-217`）。
2. **同步铺好临界状态**：重读配置，重置月结与宗门调度缓存，并显式失效受限检测的世界引用。这个显式失效覆盖同一 `MapBox` 对象加载另一个存档、引用仍相同的情况。正常的受限检测后续可通过 `ModWorldReferenceStabilizerRegistry.RunAll` 重建自己的缓存和游标（`Code/ModEntry.cs:534-552`、`Code/Patches/ModOptimizationPatch.cs:47-91`）。
3. **延后恢复重数据**：入口在临界处理后启动 `WorldLoadHeavyDataLoader` 与 Actor batch。前者保留当前 `MapBox`，从下一渲染帧按步处理宗门、功法、轮回与其他系统。发现世界引用改变时取消。批处理结束尝试提交延迟签到（`Code/ModEntry.cs:638-645`、`Code/Patches/ModOptimizationPatch.cs:184`、`Code/Core/WorldLoadHeavyDataLoader.cs:22-74,140-159`）。

## 分帧与故障边界

清理表与引用稳定化表使子系统各自登记，逐项 catch 允许后续步骤继续；较重 loader 的异常路径也递增 step，因此失败步骤在这一轮会被跳过。Actor batch 的重启入口会避开已活跃的 loader 或 batch。最后一个 step 包含多项全局恢复，单帧成本仍取决于这些子调用（`Code/Core/ModWorldResetRegistry.cs:33-70`、`Code/Core/ModWorldReferenceStabilizerRegistry.cs:29-59,82-91`、`Code/Core/WorldLoadHeavyDataLoader.cs:98-159`）。

可复用点是先失效旧世界状态、再区分启动必需与可延后一帧的恢复，防止旧 Actor ID 和首帧过重工作同时出现。大档耗时、失败后的功能完整性与跨存档恢复仍待实测。
