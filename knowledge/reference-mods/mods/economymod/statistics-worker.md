---
title: 古典经济学 2.3.5 统计采样、异步发布与切图
---

# 统计采样、异步发布与切图

证据为本机 `Mods/古典经济学/` 2.3.5 源码。本文追踪的是统计结果，年度财务转账由 profile 中的税链专题承载。

## 同一 worker 服务两种采样

| 入口 | 采样 | 消费 |
| --- | --- | --- |
| 常规经济周期 | `DataCollector.Collect` 在主线程遍历活单位，筛文明 Actor，取财富及 Kingdom/City ID 和职业代码。默认也处理工资副作用，再投递并递增周期号。 | `EconomyTickRunner` 消费后调用 `FinishCycle`。 |
| 实时刷新 | 人口达阈值时仅刷新 UI。在途统计或年结存在时跳过。可按 `maxUnits` 截断，不发采样工资，投递时保持周期号。 | 消费后刷新 UI。 |

上述采样在一次调用内完成。预算限制的是成功采集记录数，筛掉的 Actor 仍有遍历成本。后台计算按 ID 聚合，财富和按模组口径记作 GDP，基尼计算还要对财富列表排序。城市按独立 ID 汇总。证据为 `Source/Core/DataCollector.cs:89-164,198-208`、`Source/EconomyModMain.cs:378-397,529-541`、`Source/Core/TradeSimulationWorker.cs:358-415,478-498`。

## 缓冲、作废与发布

1. `PostCycle` 遇到在途周期或尚未退出的 worker 时拒绝。接收时交换采集与计算列表，捕获列表引用、周期号、generation 与完整性标志，再投递到 ThreadPool。worker 使用纯记录计算，并在生命周期锁内、generation 一致时写入待发布结果。错误文本也经同一条件交给主线程（`Source/Core/TradeSimulationWorker.cs:100-117,158-214,318-327`）。
2. `ClearWorldReferences` 推进 generation、清待发布值及 `LastResult`。计算中的旧 worker 退出时清理其列表，`_activeWorkers` 归零后才允许下一次提交或同步计算。退出主菜单和换世界都有生命周期调用（`Source/Core/TradeSimulationWorker.cs:179-210,231-316`、`Source/EconomyModMain.cs:646-650,676-684`）。
3. 正常发布携带 `CollectionComplete`。`EconomyEngine` 按该标志将城市聚合交给 `CityGdpLedger`，后者拒绝发布部分采集，避免预算截断覆盖完整的城市名牌数字（`Source/Core/TradeSimulationWorker.cs:173-181`、`Source/Core/EconomyEngine.cs:119-122`、`Source/Core/NameplateGdp.cs:398-400,425-440`）。

## 同步兜底的完整性边界

`TryConsume` 在待发布结果为空时用同一批 buffer 同步再算。这个分支只传列表与周期号，`Compute` 新建的 `CycleResult` 默认 `CollectionComplete = true`。因此，若实时采样被截断、后台计算失败而同步重算成功，重算可把部分城市数据按完整批送往发布侧。发布侧也会清掉本批未出现、上一批写过的城市值。常规同步入口 `ComputeAndConsumeSync` 有独立的 `complete` 参数并在发布前写入结果（`Source/Core/TradeSimulationWorker.cs:76-82,231-251,286-306,358-360`、`Source/Core/NameplateGdp.cs:452-485`）。

可复用点是单一发布线程、generation 作废和分开核对 buffer 所有权与数据完整性。失败注入应同时覆盖截断采集、后台异常、同步重算与切图。实际名牌表现与主线程耗时尚未实测。
