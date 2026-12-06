---
title: 外交大修
aliases:
  - Diplomacy Overhaul
---

# 外交大修

## Identity

- Source ID: `ref:diplomacy-overhaul`。包 `Mods/DiplomacyOverhaul/`，Lapis0x0，`0.14.0`，GUID `lapis0x0_diplomacy_overhaul`，109 个 C# 文件（`mod.json:2-9`）。
- Confidence: Mostly Verified。2026-12-03 静态抽查贡赋、年度顺序、继位和故障隔离。

## Purpose

改造宗主与附庸、战争和议和、绝嗣与选举、议会政策以及财政和军队供给。国库、国王私财、城市库存分别参与结算。

## Systems

- Primary: Diplomacy, Kingdom, War, Resources
- Secondary: Clan, Alliance, City, Combat, UI, Save/Persistence

## Key Implementation

`Core` 注册子系统和 Harmony。`Vassals.GetOverlord` 通过写入 `Kingdom.data` 的王国 ID 重建关系，`PeaceTalks.Conclude` 是战后议和的落地入口。年度调度按王国依序运行改制、整合、进贡、国库发饷、账本年结、军械及营建（`Code/Core/Core.cs:20-43`，`Code/Diplomacy/Vassals.cs:40-57`，`Code/Diplomacy/PeaceTalks.cs:268-305`，`Code/Core/Clock.cs:63-95`）。

财政由 `Treasury.PayTribute` 拆分城库、城主、国王和国库，`Treasury.Income` 再按政策给宗主分成，零头按概率取整。`Ledger` 按收支分类记录并提供本年/上年读取接口（`Code/Economy/Treasury.cs:58-75,266-281`，`Code/Economy/Ledger.cs:33-68`）。

## Unique Methods

- `Treasury.Income / PayTribute` — 把个人 loot 落为城市库存、私人收入和国库，并支持附庸贡赋（`Code/Economy/Treasury.cs:58-75,266-281`）。
- `Parliament.Vote / Enact` — 计算氏族席位投票结果并应用政策议案（`Code/Government/Parliament.cs:314-370,523-555`）。
- `Clock.Yearly` — 按王国串行结算多个子系统，最后恢复调度上下文（`Code/Core/Clock.cs:63-95`）。
- `Safety.Fail` — 用每个子系统的滑动错误窗口熔断，把提示排队交给主线程（`Code/Core/Safety.cs:49-80`）。

## Topics

- [贡赋、军饷与分国年结](diplomacy-overhaul/tribute-and-fiscal-calendar.md) — 贡赋实付、禁军与地方军的财政边界和账本周期。
- [附庸参战与和约结算](diplomacy-overhaul/vassal-wars-and-treaties.md) — 参战传播、战果基线、单独议和以及赔款记录的差异。

## Techniques

存储稳定 ID、年度阶段有序提交、分类账本、按子系统熔断。可复用重点是分离「实时状态」与「已结年度指标」，并确保报表读取不会触发第二次财政结算。

## Compatibility

- `ref:economymod` 有税链让位与反射政策接口。让位 gate 同时放行市民与城主，外交大修从城主 loot 收税，年度还会主动收税。进贡 patch 位于 `Code/Economy/Treasury.cs:303-313`。
- `KingdomBehCheckKing.execute` 在空悬期和共和国选举时有 Prefix 否决路径，`checkKingdomChaos` 另有绝嗣分流。这与 `ref:zong-fa-zhi` 的继位接管相交（`Code/Government/Regime.cs:458-511`）。
- 财政征兵 gate 与 `ref:bingyuan` 共用 `City.tryToMakeWarrior`。荆冠与剑也自行维护附庸/参战关系（`Code/Economy/Treasury.cs:317-330`，`ref:crown-of-thorns-and-sword`）。共用入口本身不能确定游戏中的最终行为。
