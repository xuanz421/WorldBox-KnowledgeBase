---
title: Chronicle
---

# Chronicle

## Identity

- Source ID: `ref:chronicle`。包 `Mods/Chronicle_1.3.0/`，microwaveyy，`1.3.0`，GUID `MICROWAVE805_CHRONICLE`，5 个 C# 文件（`mod.json:2-9`）。
- Confidence: Mostly Verified。2026-12-03 静态核查采样和存读档。

## Purpose

记录世界的疆域、城市、军队和战争，在地图上回放历史，也提供地图导出。

## Systems

- Primary: Map, Save/Persistence, UI
- Secondary: World, City, Kingdom, War

## Key Implementation

`ChronicleRecorder` 通过每月 gate 录制军队活动，年度变化时追加疆域和建筑快照。以 `SaveManager.loadData` 收集加载路径，在 `MapBox.finishMakingWorld` 重绑定世界并检查历史匹配，保存时在档案目录写 `chronicle.dat`（`Code/ChronicleMod.cs:55-113,140-166`，`Code/ChronicleHistory.cs:90,153-213,552-564`）。

## Unique Methods

- `ChronicleHistory.recordYear / recordMonth` — 分别生成年度地图与月度军队记录（`Code/ChronicleHistory.cs:153-213`）。
- `ChronicleHistory.save` — 写 magic/version 和网格、复用连续帧对象，只有变化的领土所有者数组走 run-length encoding（`Code/ChronicleHistory.cs:552-570,617-644,873-900`）。
- `ChronicleRecorder.onWorldReady` — 消费待加载路径，代入世界一致性检查，失败时保留重新开始分支（`Code/ChronicleMod.cs:77-98`）。

## Topics

- [历史采样、地形增量与存档侧写](chronicle/history-sampling-and-encoding.md)

## Techniques

异频采样、共享连续帧、run-length encoding、GZip 二进制 sidecar。适合复用在时序地图，存档格式控制与 FPS/内存表现应单独评估。

## Evidence Boundaries

保存时先写临时文件，再删除旧档并移动临时文件，中途失败可能留下无正式历史文件的间隔（`Code/ChronicleHistory.cs:552-560,676-677`）。暂无读写失败、长局或大型地图测试。
