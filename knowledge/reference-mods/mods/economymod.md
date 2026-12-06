---
title: 古典经济学
aliases:
  - EconomyMod
  - Classical Economics
---

# 古典经济学

## Identity

- Source ID: `ref:economymod`。作者 Jake。当前证据源为本机 `Mods/古典经济学/`，`mod.json:2-8` 声明 `2.3.5`，包内含 128 个 C# 文件。
- 同名旧包 `Mods/EconomyMod/` 的 `mod.json.close:2-6` 声明 `1.2.1fix`。
- Confidence: Mostly Verified。2026-12-03 静态追踪核心机制、持久化和兼容路径，未编译或实机联测。

## Purpose

按王国统计财富、GDP 与基尼系数，模拟经济周期、社会动荡和银行信贷。玩家可认领王国，操作财政与政策并处理抉择事件。原版金币流、模组账本和统计曲线各有入口。

## Systems

- Primary: Resources, Kingdom, City, Save/Persistence
- Secondary: Actor, UI, Events, Diplomacy, War

## Key Implementation

| 环节 | 实现 |
| --- | --- |
| 启动 | `EconomyModMain.OnModLoad` 安装服务和运行组件，后续由 `EconomyTickRunner` 推进（`Source/EconomyModMain.cs:14-31`）。 |
| 主线程 / worker 边界 | `DataCollector` 在主线程一次遍历采集数值，实时路径可设预算上限。`TradeSimulationWorker` 交换 buffer、后台计算并在主线程发布，切世界时通过 generation 作废在途结果（`Source/Core/DataCollector.cs:89-164`、`Source/Core/TradeSimulationWorker.cs:158-181,231-277`）。 |
| 年度结算 | 统计结果消费完成后启动 `AnnualPipeline`。阶段光标跨帧推进，第一个阶段无条件推进以保证活性，窗口超时后按开关削减部分阶段。预算在阶段边界检查，单阶段耗时仍可能越过预算（`Source/Core/AnnualPipeline.cs:70-144,184-229`）。 |
| 税与财政 | 自有税链把市民税拆成城主分成与城库入账，使用 `tax - leaderCut` 保持拆账合计。年度 `TreasuryEngine.Settle` 处理城库到国库的结算（`Source/Core/Patches/PatchTaxFlow.cs:142-165`，`Source/Core/Treasury/TreasuryEngine.cs:32-94`）。 |
| 存读档 | `NationSave` 在保存入口先同步王国状态，保存成功后以世界 ID 写历史与事件流，`MapBox.finishingUpLoading` 恢复，保留对旧的王国数据键的回退路径。抉择事件单独序列化待办、冷却和连锁状态（`Source/Core/NationSave.cs:26-58,194-243,351-385`，`Source/Core/DecisionEvents.Save.cs:17-71`）。 |

## Topics

- [2.3.5 税链与国库结算](economymod/tax-and-treasury.md) — 市民税、城库实收、双入口年结及外交兼容时的实际分支。
- [2.3.5 统计采样、异步发布与切图](economymod/statistics-worker.md) — 主线程开销、buffer 归属、实时报表和同步兜底的完整性。
- [1.2.1fix 贸易与年度结算](economymod/legacy-1.2.1fix.md) — 旧 DLL 的反编译证据和版本对照。

## Unique Methods

- `AnnualPipeline.Tick` — 在主线程按时间预算推进年度阶段，保证每帧至少推进一段（`Source/Core/AnnualPipeline.cs:94-144`）。
- `TradeSimulationWorker.ClearWorldReferences` — 清理在途收集与发布状态，用 generation 隔离切图前的后台结果（`Source/Core/TradeSimulationWorker.cs:262-305`）。
- `TreasuryEngine.Settle` — 城库按进贡规则扣款，国库按实付入账（`Source/Core/Treasury/TreasuryEngine.cs:32-94`）。
- `DujMetrics.TryPolicies / TryEnact / TrySetLocked` — 读取政策清单，调用外交大修的议案与政策锁接口（`Source/Core/Compat/DujMetrics.cs:245-344`）。

## Techniques

主线程采样、纯数据 worker、generation 失效守卫、分帧阶段机、补数拆账、世界就绪 hook、反射兼容与版本化持久化。适合参考「每年结算一次但渲染不能长时间阻塞」及「两个模组共享原版税链」的场景。

## Compatibility

- 对 `ref:diplomacy-overhaul`，`DujActive` 分支位于城主判断之前。通过前置检查的城主和普通市民都回到原版 `BehActorGiveTax.execute`。常规市民税随之绕开古典经济学的城库入账与税基累计。年度写钱阶段使用独立的 `CompatMode.Active`，因此兼容开启时仍可能运行（`Source/Core/Patches/PatchTaxFlow.cs:94-164`、`Source/Core/Compat/CompatMode.cs:148-193`）。
- 本机外交大修 `0.14.0` 仍有 `Policies.All`、`Treasury.Get`、`Parliament.Enact/SetLocked`。这说明部分反射接口静态匹配，运行时检测、财政写入顺序及所有窗口接口尚待联测（`Source/Core/Compat/DujMetrics.cs:147-215`，外交大修 `Code/Government/Policies.cs:149`、`Code/Economy/Treasury.cs:46`、`Code/Government/Parliament.cs:398,523`）。
