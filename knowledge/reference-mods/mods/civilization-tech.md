---
title: 文明科技
aliases:
  - CivilizationTech
---

# 文明科技

## Identity

- Source ID: `ref:civilization-tech`。包 `Mods/CivilizationTech/`，琉璃，`mod.json` 的原始版本字符串为 `1.0.1.`，GUID `CIVILIZATIONTECH`，8 个 C# 文件（`mod.json:2-8`）。
- Confidence: Mostly Verified。2026-12-03 静态核查研究、数据持久化与建筑消费点。

## Purpose

在 Culture 上实现知识积累、科技研究和解锁，科技结果作用于建筑、武器、材料或属性。

## Systems

- Primary: Culture, Buildings, Items
- Secondary: City, Actor, Assets, Save/Persistence, UI

## Key Implementation

`Main.OnModLoad` 载配置并安装 patch。`TechEngine.Tick` 为文化选择下一科技，按知识产出与模拟时间推进，跨阈值调用 `TechState.Learn`。已掌握科技、研究 ID 与进度写进 `Culture.data`，加载后校验 ID 并重算聚合修正（`Code/Main.cs:12-27`，`Code/TechEngine.cs:49-100`，`Code/TechState.cs:108-165`）。

## Unique Methods

- `TechEngine.Tick` — 把知识生成、研究成本、完成与阶段保存接成同一循环（`Code/TechEngine.cs:49-100`）。
- `TechState.Load / Save / Recompute` — 从事实字段恢复状态、过滤未知科技并重新派生修正（`Code/TechState.cs:108-165`）。
- `TechPatches.CityCanBuildPostfix / BuildingManagerCanBuildPrefix` — 分别拦城市 AI 构建许可与建筑管理执行（`Code/TechPatches.cs:215-243`）。

## Topics

- [文化研究到建筑与工艺门禁](civilization-tech/research-and-consumption.md)

## Techniques

Culture 归属的研究状态、派生修正重算、同一规则覆盖多个消费点。与 `ref:civilization-trait-expansion` 不同项目，二者都可为 Culture 对城市机制的消费入口提供独立证据。

## Evidence Boundaries

`Culture.recalcBaseStats` 的 Postfix 应用修正。当前检查集中在能落到源码行的路径，完整科技数据表、旧档迁移与多模组建筑限制未经实测（`Code/TechPatches.cs:175-189,215-243`）。
