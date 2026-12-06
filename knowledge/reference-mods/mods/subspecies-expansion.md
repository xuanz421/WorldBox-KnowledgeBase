---
title: 亚种拓展
aliases:
  - Subspecies Expansion
---

# 亚种拓展

## Identity

- Source ID: `ref:subspecies-expansion`。包 `Mods/亚种拓展_2.6.0/`，流浪的旅人，`2.6.0`，GUID `subspecies_expansion`，143 个 C# 文件（`mod.json:2-9`）。
- Confidence: Mostly Verified。2026-12-03 抽查 2.6.0 的社会脑区、肉畜与牧群资产、无国家仪式入口。

## Purpose

扩充亚种特质与机制，涉及繁殖、食性、开智决策、领袖和升灵。2.6.0 把建国/入国决策从前额叶拆出，补充肉畜、牧群和无国家仪式（`CHANGELOG.md:3-33`）。

## Systems

- Primary: Traits, Actor, AI, Religion
- Secondary: Kingdom, City, Assets, UI

## Key Implementation

`SocialBrainTrait.Init` 注册新的高级脑区 trait，搬移四条建国/入国决策，并将字符串 ID 展开成实际 `decisions_assets`。低频维护处理资产库尚未就绪和读档补种。显式添加前额叶后由 `Subspecies.addTrait` Postfix 同步补社会脑区（`Code/Traits/SocialBrainTrait.cs:92-191`，`Code/Traits/SocialBrainAddTraitPatch.cs:10-33`）。

`LivestockHerdTraits.Init` 独立注册肉畜和牧群资产。无国家仪式分两处放行角色/目标检查，在原版检查已经通过时直接保留原结果（`Code/Traits/LivestockHerdTraits.cs:54-101`，`Code/Religious/RitualPatches.cs:5-38`）。

## Unique Methods

- `SocialBrainTrait.Init / Update` — 将 trait 注册、决策拆移、延迟解析和读档补偿串联（`Code/Traits/SocialBrainTrait.cs:92-131`）。
- `SocialBrainTrait.EnsureSubspeciesTrait / SplitKingdomDecisionsFromPrefrontalCortex` — 同步决策 ID 与运行时资产数组（`Code/Traits/SocialBrainTrait.cs:146-205`）。
- `RitualTargetPatch.Postfix` — 对满足条件且没有文明国家的仪式发起者开放目标检查（`Code/Religious/RitualPatches.cs:23-38`）。

## Topics

- [牧群的住房、人口与捕食入口](subspecies-expansion/herd-and-livestock.md)

## Techniques

原版决策从共享 Asset 分拆、自定义 trait 消费点、延迟解析、世界读档回补。直接修改共享前额叶资产会与同样修改决策数组的模组相交。肉畜捕食、职业限制和旧档配置修复的详细结算尚未逐一核查。
