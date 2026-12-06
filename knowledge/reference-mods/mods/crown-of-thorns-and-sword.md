---
title: 荆冠与剑
aliases:
  - Crown of Thorns & Sword
---

# 荆冠与剑

## Identity

- Source ID: `ref:crown-of-thorns-and-sword`。包 `Mods/CrownOfThornsAndSword/`，青蓝（Yraegir），11 个 C# 文件。声明版本 `2.0`，包内说明头标 `V2.1`，GUID `com.yraegir.crownofthornsandsword.v2`（`mod.json:2-8`，`README_荆冠与剑_安装与说明.md:1-4`）。
- Confidence: Mostly Verified。2026-12-03 静态抽查城池交易、军镇、强弱附庸与存档同步。

## Purpose

玩家管理军镇与兵团、城池交易、王室联姻和强弱附庸。自设内库承担交易，并有宗教税与关联内库。

## Systems

- Primary: Diplomacy, War, Kingdom, City
- Secondary: Clan, UI, Resources, Religion, Save/Persistence

## Key Implementation

`Main` 是 `MonoBehaviour`，实现 NML 的 `IMod`、`ILocalizable`、`IReloadable`，启动时对程序集安装 Harmony（`Code/Main.cs:15,62-63`）。

`CityTradeSystem.TryExecuteCityTrade` 做价格与支付校验，先划款、解散驻军，再调用 `City.joinAnotherKingdom`。交易作用于真实 City，购买后的飞地可获一次合并豁免。维护世界事实的类按对象将内库、关系或标记同步回原版数据（`Code/Systems/CityTradeSystem.cs:94-187`，`Code/Core/MercenaryDataManager.cs:265-306,344-369`）。

`UpdateSingleGarrisonDispatch` 在和平且人口未变时跳过遍历，战时按战力排序取约八成出战。`SyncVassalWarsWithSuzerain` 依强弱关系同步宗主与附庸参战（`Code/Systems/GarrisonMilitarySystem.cs:762-828`，`Code/Systems/DiplomacyHegemonySystem.cs:1271-1320`）。

## Unique Methods

- `CityTradeSystem.TryExecuteCityTrade` — 校验后进行双边划款、遣散驻军和非占领式转移（`Code/Systems/CityTradeSystem.cs:94-187`）。
- `GarrisonMilitarySystem.UpdateSingleGarrisonDispatch` — 依战况使用不同的军民分配路径（`Code/Systems/GarrisonMilitarySystem.cs:762-828`）。
- `DiplomacyHegemonySystem.SyncVassalWarsWithSuzerain` — 从受影响王国找到宗主和强附庸，传播战争阵营（`Code/Systems/DiplomacyHegemonySystem.cs:1271-1320`）。

## Topics

- [城池买卖、飞地豁免与合并](crown-of-thorns-and-sword/city-trade-and-merger.md)
- [人头税、教廷税与岁币](crown-of-thorns-and-sword/fiscal-head-tax.md)

## Techniques

借原版 City 换国路径实现交易，自有经济数据按 Kingdom/City/Religion 对象同步，针对交易转移临时抑制攻城历史并在 finally 恢复 flag。代码先改余额再换国，异常时这一段缺少余额与驻军的回滚（`Code/Systems/CityTradeSystem.cs:142-165`）。

## Compatibility

参战和继承使用原版 `DiplomacyManager.startWar`、`SuccessionTool`、`Kingdom.setKing`；与 `ref:diplomacy-overhaul` 及 `ref:zong-fa-zhi` 在关系判定或继承落地相交，已确认共享入口，联测待做（`Code/Patches/HarmonyPatches.cs:54-85,168-209,369-428`）。
