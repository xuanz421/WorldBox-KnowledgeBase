---
title: 古典经济学 1.2.1fix 贸易与年度结算
---

# 1.2.1fix 贸易与年度结算

## Evidence

旧版声明位于 `Mods/EconomyMod/mod.json.close:2-6`。本机 `EconomyMod.dll` 的 SHA-256 为 `88e4e995756cc913b658eae9003c74a0a466d9394ecadc1bfc55b9642a25c673`。下面的 C# 行号对应 ILSpy `11.0.0.9375` 项目模式输出，位于 git-ignored `data/cache/economymod-1.2.1fix-ilspy/`。可用仓库根目录的 `dotnet tool run ilspycmd -- -p -o <output-directory> <EconomyMod.dll-path>` 重建。

## 实现方向

已有城际贸易、财富与不平等统计、王国财政政策及银行违约传染。贸易包含带距离和路径的城市边，年度阶段会执行 `ApplyTradeFlows` 后再应用财富税与周期阶段（`EconomyMod.Core/TradeSimulationWorker.cs:701-739,883-974`，`EconomyMod.Core/AnnualPipeline.cs:76-103`）。银行模块按开关、平均财富、周期违约率和年度处理上限计算（`EconomyMod.Core/BankingEngine.cs:38-71`）。

## 技术实现

- `TradeSimulationWorker.TryConsume` 在 worker 尚忙时推迟发布，领取结果时清空待发布态，worker 未产出结果时在主线程重算。换世界时递增 generation（`EconomyMod.Core/TradeSimulationWorker.cs:1088-1135`）。
- `AnnualPipeline.Start / Tick` 从 `TradeFlows` 开始按帧推进，并给 `Snapshot` 阶段预算豁免（`EconomyMod.Core/AnnualPipeline.cs:25-74`）。本机 `2.3.5` 的同名 pipeline 从 `WealthTax` 开始，预算检查涵盖所有阶段，并保底推进一段（新版 `Source/Core/AnnualPipeline.cs:70-144`）。这个差异只说明年度阶段入口和调度变化，整套贸易玩法的等价性尚未逐项对照。
- 复用价值在采样、计算、提交拆分与降级路径。反编译可核查发布包结构，未取得与该 DLL 对应的作者源码或实机性能数据。
