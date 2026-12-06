---
title: 古典经济学 2.3.5 税链与国库结算
---

# 税链与国库结算

证据为本机 `Mods/古典经济学/` 的 2.3.5 源码、`ref:diplomacy-overhaul` 0.14.0 源码和 WorldBox 0.51.2 snapshot。以下结果来自静态控制流。

## 单开时的计税与转账

1. `PatchTaxFlow.Prefix` 在经济重构和城库开关开启时分流。国王和无城主城市的 Actor 直接收回 loot，城主本人的 loot 转回个人钱包，市民的税分给城主与城库。市民路径先清算 loot，再回补个人留存，再记其余收入。异常后仍跳过原方法，避免对已动过的钱再执行原版税链（`Source/Core/Patches/PatchTaxFlow.cs:66-69,94-175`）。
2. `CityTreasury.Deposit` 写原版城市仓库，按写前后余额差记流水，并把实际入库额计入年度市民税基。城库支出同样返回余额差。拆账比例的合计可以守恒，仓库写入失败或未接收的余额没有在调用层退回（`Source/Core/Patches/PatchTaxFlow.cs:139-165`、`Source/Core/Treasury/CityTreasury.cs:46-101,106-144`）。
3. `TreasuryEngine.SettleKingdom` 对累计税基乘贡率和可选控制力，按城库实际扣款向国库入账，然后发城主工资并清税基。国库内帑另按当年的国库流入计算。国库余额存 `SaveSchema.KingTreasury`，即 `rb_king_treasury`。外交大修的国库另用 `vd_treasury`，上述贡赋路径各自记入自己的键（`Source/Core/Treasury/TreasuryEngine.cs:54-145`、`Source/Core/Treasury/KingdomTreasury.cs:25-65`、`Source/Core/SaveSchema.cs:86`，外交大修 `Code/Economy/Treasury.cs:15,46-73`）。

## 年度触发与恢复边界

`MapBox.updateObjectAge` Postfix 与 `AnnualPipeline.EconRework` 都调用 `AnnualEconomy.RunYear`。两条正常入口检查经济重构开关，并在帝盒模式通过各自的 gate 让位。对正数游戏年，`RunYear` 先写 `LastYear` 再结算。迟到的同年调用被抑制，运行到一半失败后该年也不会自动重跑。换世界会清掉年戳、流水及城市扩展数据，跨存读档去重需要另有持久记录（`Source/Core/Patches/PatchAnnualEconomy.cs:51-69`、`Source/Core/AnnualPipeline.cs:153-165,184-193,252-263`、`Source/Core/Treasury/AnnualEconomy.cs:68-92,111-116,203-224`）。

## 外交兼容的实际分支

`DujActive` 的检查在国王和无城主分支之后，位于 `isCityLeader()` 之前。它直接返回 true，原版同时接回两类 Actor。市民经 `payTaxToLeader` 把当笔税交给城主作为 loot，原版有国王时才从城主分支调用外交大修挂接的 `payTributeToKing`。外交大修也有独立的 `CollectAll` 年度入口，可在发饷前收走尚未上缴的城主 loot（`Source/Core/Patches/PatchTaxFlow.cs:94-164`，WorldBox `BehActorGiveTax.cs:5-33,52-62`，外交大修 `Code/Economy/Treasury.cs:266-312`）。

该版本源码中，`AddAnnualTaxInflow` 的调用点是被绕开的市民分支。按这条入账路径，兼容开启后当年办理的市民税不会新计入古典经济学的 F5 基数。已经累计的基数、其他收入与城主工资仍由各自条件决定。包内 `Test-DujYield.ps1` 检查 gate 在城主分支之前且会放行，断言没有覆盖市民是否继续运行古典经济学分账（`Source/tools/Test-DujYield.ps1:131-139`）。

## 可复用做法与验证边界

按实际余额差计量、双入口共用年度去重和明确的版本键可独立复用。共存验证应同时观测市民/城主 loot、城库存量、F5 年度税基和两个国库键，覆盖开关切换前已有税基的情况。实际财政数额、年度触发顺序及共存结果需要游戏内验证。
