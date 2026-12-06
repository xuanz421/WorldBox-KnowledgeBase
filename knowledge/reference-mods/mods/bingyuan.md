---
title: 兵源
aliases:
  - BingYuan
---

# 兵源

## Identity

- Source ID: `ref:bingyuan`。包 `Mods/兵源/`，纯情母蟑螂，`Plus+1`，GUID `bingyuan_recruit`，21 个 C# 文件（`mod.json:2-6`）。
- Confidence: Mostly Verified。2026-12-03 静态核查征兵、军饷与阵型入口。

## Purpose

按人口比例和城镇额度批量征兵，支持战时征募或常备军，补充阵型、军饷、装备供给和阵亡抚恤。

## Systems

- Primary: War, Combat, City
- Secondary: Actor, Resources, AI

## Key Implementation

`Main.OnModLoad` 安装 Harmony 与可独立初始化的子系统（`Code/Main.cs:8-43`）。`Recruit.OnTry` 依次检查城市冷却、战争状态、人口、兵额、预算和每秒速率，随后扫描候选并通过原版 `City.makeWarrior` 写入职业，复查职业后才计入成功征募（`Code/Recruit.cs:249-315,349-381`）。

`Salary.PayCity` 从城市列出活兵，按设置扣金币和食物，成功可入个人账户，失败记欠饷。抚恤挂到 `Actor.die`，阵型从 `Formation.Tick` 推进（`Code/Salary.cs:109-155`，`Code/Pension.cs:112-130`，`Code/Formation.cs:289-328`）。

## Unique Methods

- `Recruit.OnTry / DraftPass` — 把目标批量、可支付人数和吞吐上限合成实际征募人数（`Code/Recruit.cs:249-315,356-381`）。
- `Salary.PayCity` — 逐兵尝试实付，保留成功入账和欠饷两条路径（`Code/Salary.cs:109-155`）。
- `Formation.Tick` — 军团阵型的独立 tick 入口（`Code/Formation.cs:289-328`）。

## Topics

- [征兵、军饷与抚恤支付](bingyuan/recruitment-and-pay.md) — 征兵配额、实付和职业提交顺序，以及与外交大修共同 patch 时的行为。
- [军队阵型驱动与站位分配](bingyuan/formation-and-slots.md) — 阵型重建、角色判定、移动接管及运行时缓存边界。

## Techniques

限速和冷却、配置分流、写入后检查职业、城市支出预算。军饷与征募成本可单独研究，适合对照 `ref:diplomacy-overhaul` 的国库/城市分级军饷。

## Compatibility

`PatchTryToMakeWarrior` 从自有流程直接调用 `City.makeWarrior`。外交大修在上层入口 `tryToMakeWarrior` 有发饷和空额 gate，在下层入口的 Postfix 登记卫戍。本机 NML 与 BepInEx 目录里的两份 `0Harmony` 均汇总 Prefix 返回值后才决定是否执行原方法。外交大修否决时，兵源的 Prefix 仍可独立改职业。实际组合结果待联测（`Code/Recruit.cs:373-396,423-435`，外交大修 `Code/Economy/Treasury.cs:317-330`、`Code/Military/Guard.cs:645-654`）。
