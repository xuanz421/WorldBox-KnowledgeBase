---
title: Optime
aliases:
  - optime
---

# Optime

## Workshop 0.5.0 版本档案

专题入口 [边缘图层的脏格重绘](optime/dirty-minimap-rendering.md)。

本机 Workshop item `3387086485` 的 `mod.json:2-5` 声明 ApexLite 的 `0.5.0`，与本地 `Mods/Optime_0.3.2-pre/` 旧包并存。下方历史结论适用于 0.3.2-prerelease。

- **实现方向** — QoL、渲染节流和 Actor 批处理优化。当前源码包含 `ActorJobFlatten`、`FastMinimapRenderer` 和 `QuantumSpriteThrottle`。
- **技术证据** — `ActorJobFlatten` 否决多处独立 BatchActors pass，将部分逐 Actor 运算搬进 `u4_deadCheck` 的合并循环，例如直接调用 `actor.u8_checkUpdateTimers(elapsed)`（`Optimizations/ActorJobFlatten.cs:12-69,72-124`）。与挂同一 batch 方法的 `ref:zhutian-shenzuo` 有需要验证的时序交互。
- **技术证据** — `FastMinimapRenderer` 在地图重建与清理时重置 dirty 位和列表，用 dirty tiles 计算像素，之后仍调用 `SetPixels32` 并上传纹理（`Optimizations/FastMinimapRenderer.cs:16-51`）。
- **技术证据** — `QuantumSpriteThrottle` 根据资产与帧取模跳过部分整段更新，未跳过的路径仍检查低画质分支、debug 选项与 draw call（`Optimizations/QuantumSpriteThrottle.cs:25-55`）。
- **复用判断** — 渲染 dirty list 与模拟 pass 合并应单独衡量。此处确认数据流和 patch 交叠，性能收益和原版顺序等价性暂无实测。Mostly Verified。

## Identity

- Name: Optime v0.3.2-pre
- Source ID: `ref:optime`
- Dir: `Optime_0.3.2-pre`
- Files: 17 total / 10 C#
- Confidence: Verified

## Purpose

QoL+性能优化合集：相机不动时跳过 ZoneCamera 更新、暂停时冻结弹道、屏蔽分析/欢迎窗、高帧率下平滑模拟步长、开发者模式开关。

## Systems

- Primary: Utility（性能）, World
- Secondary: UI（OnGUI FPS 计数）, Config

## Key Implementation

- `Feature.cs` (L20-34) — `Feature<T> : MonoBehaviour` 框架：每功能一个组件、独立 Harmony 实例、OnEnable/OnDisable 时 PatchAll/UnpatchSelf 动态装卸
- `Main.cs` (L26-50) — 入口 + AddComponent 挂载全部功能组件按配置启用
- `QoL/FPS.cs` (L6-28) — calculateCurElapsed 按帧率缩放模拟步长
- `Optimizations/LazyZoneCamera.cs` — 相机静止时跳帧更新

## Unique Methods

筛选口径：剔除补丁接线与配置样板后，承载核心机制且原版无对应物的模组自有方法。

- `Feature<T>.SetLoaded` (Feature.cs:11-17) — 配置 Callback 驱动的运行时开关：实例未建时记 `_enableOnAwake`，否则切 enabled 触发补丁装卸
- `Feature<T>.OnEnable/OnDisable` (Feature.cs:39-53) — enabled 切换即 PatchAll/UnpatchSelf，每功能独立 Harmony 实例（Awake 单例守卫 :27-37）
- `FPS.calculateCurElapsed` (QoL/FPS.cs:8-16) — Prefix 替换模拟步长：fps>60 时按 `fixedDeltaTime*multiplier*(60/fps)` 缩放防高刷加速
- `FPS.SetFrameRate` (QoL/FPS.cs:18-28) — 受 vsync/fps_lock_30 守卫设置 targetFrameRate，OnUnload 时回落 60
- `LazyZoneCamera.update` (Optimizations/LazyZoneCamera.cs:15-25) — 缓存相机位置+正交尺寸，均未变化则 Prefix 返回 false 跳过 ZoneCamera.update
- `DisableMapStats.recalcCounters` (Developer/DisableMapStats.cs:10-14) — `__runOriginal=false` 跳过统计重算（配套 SetLoaded :17-27 拦截首启并与开发者模式互斥回写）
- `TimeStopProjectiles.update` (QoL/TimeStopProjectiles.cs:9-12) — 暂停时 `__runOriginal = !isPaused()` 冻结全部弹道

## Techniques

泛型 Feature<T> 框架 + 配置 Callback 字符串绑定（`Class:SetLoaded`）、Prefix 返回 false 跳过、`ref bool __runOriginal = false` 变体、静态配置旗标直写（Config.firebase_available 等）

## WorldBox Usage

Config（静态旗标） / MapBox.{calculateCurElapsed,isPaused} / ZoneCamera.update / Projectile.update / MapStats.recalcCounters / MoveCamera / DebugConfig.setOption

## NeoModLoader Usage

- BasicMod<T>.OnModLoad / GetConfig()/ModConfig（分区+BoolVal/IntVal）（Verified）
- default_config.json Callback 字符串绑定（Verified）

## Patch Targets

| Target | Type | File | Purpose |
|---|---|---|---|
| ZoneCamera.update | Prefix(skip) | LazyZoneCamera.cs:13 | 相机静止跳过更新 |
| MapBox.calculateCurElapsed | Prefix(replace result) | FPS.cs:6 | 帧率平滑 |
| Projectile.update | Prefix(__runOriginal) | TimeStopProjectiles.cs:9 | 暂停冻结弹道 |
| MapStats.recalcCounters | Prefix(skip) | DisableMapStats.cs:7 | 跳过统计重算 |

## Reusable Ideas

- "每功能一个 Feature<T> 组件 + 配置 Callback 热切换补丁"框架，可直接移植到任何 NML mod（Feature.cs 全文 54 行）
- 高刷屏模拟稳定性：按 fps 缩放 fixedDeltaTime，解决 >60fps 游戏加速（FPS.cs:11-13）
- `__runOriginal = false` 写法让 Prefix 与其他 mod 更兼容

## Pattern Candidates

- `feature-toggle-framework`
- `frame-rate-adaptive-sim`

## Evidence

- Main.cs:34-36 / Feature.cs:34 / FPS.cs:8-15 / LazyZoneCamera.cs:15-24 / DisableMapStats.cs:9-11
