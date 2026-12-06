---
title: 兵源 Plus+1 征兵、军饷与抚恤支付
---

# 征兵、军饷与抚恤支付

证据为本机 `Mods/兵源/` 的 Plus+1 源码，以及并装的外交大修 0.14.0 与 NML 目录中的 `0Harmony`。

## 从预算到职业变更

`Recruit.OnTry` 先过每城冷却和战争规则，再以成年人口（可选含婴幼儿）算批量目标。该目标受兵额、可负担人数和每秒速率三道限制。请求资助时，`Treasury.BuildDonors` 从本城开始，优先首都，再按 gold 排序取其他同国城市，总候选至多八城并短期缓存。支付前汇总 gold 和可用食物，支出时按每笔库存余额差算实付（`Code/Recruit.cs:249-315`、`Code/Treasury.cs:9-18,54-75,80-127,134-193`）。

`DraftPass` 对候选重复检查预算，调用 `city.makeWarrior(a)` 并确认职业后才实际收款。扣款失败时直接结束循环，此 Actor 已经变成 Warrior，尚未加入 `Managed` 或计入 `made`。底层实付可能部分成功，当前代码没有对应的退款或还原职业路径。这是可定位的失败窗口，是否在普通游戏中遇到仍需验证（`Code/Recruit.cs:357-406`、`Code/Treasury.cs:160-193`）。

## 军饷、退伍与抚恤

- `Salary` 以游戏年份调度，按城市对仍在伍的 Actor 付款。结算失败把 Actor ID 记到内存欠饷表，开启退伍处理时调用原版 `City.checkIfWarriorStillOk`。兵源的 Prefix 暂时压低 `warrior_slots`，Postfix 和 Finalizer 都按 `__state` 还原。欠饷跟踪是运行时状态，`Recruit.ClearAll` 会同时清储备、抚恤和工资子系统（`Code/Salary.cs:33-80,109-195`、`Code/Recruit.cs:79-89,452-511`）。
- `Actor.die` Prefix 抓取死亡前的城市，Postfix 调 `Pension.OnDeath`。Actor ID 去重后检查是否纳管、是否有在世亲属，再允许按实际可付金额发放。开启个人账户时，gold 和食物折为余额，平分给亲属并把除不尽的余数给首位（`Code/Pension.cs:16-54,112-133`、`Code/Account.cs:35-64`）。

## 组合 patch 的边界

外交大修的 `Guard.CanRecruit` 会检查禁军与地方兵的欠饷、可负担人数及空额；它在 `City.tryToMakeWarrior` Prefix 上设 veto。兵源的同入口 Prefix 自己调用 `City.makeWarrior`，该调用另外触发外交大修对禁军身份的 Postfix，后者仅检查 `WantsMember` 后登记或去除标志（兵源 `Code/Recruit.cs:373-396,423-435`，外交大修 `Code/Economy/Treasury.cs:317-330`、`Code/Military/Guard.cs:126-154,645-654`）。

本机 NML 与 BepInEx 各带一份版本为 `2.9.0.0` 的 `0Harmony.dll`，文件哈希不同。用仓库的 ILSpy 11.0.0.9375 对两份 DLL 单独反编译 `HarmonyLib.Public.Patching.HarmonyManipulator`。两份输出的 `WritePrefixes` 方法文本一致，都会逐项发出 Prefix 调用，将返回值和 `__runOriginal` 做 AND，在循环后才对原方法分支。

| DLL 来源 | SHA-256 | 反编译证据 |
| --- | --- | --- |
| `worldbox_Data/StreamingAssets/mods/NML/Assemblies/0Harmony.dll` | `dfbd444ea824f2c2d2c67a69ffbe13695fa740981e08a3ea04845582f901b0f2` | `HarmonyLib.Public.Patching.HarmonyManipulator.decompiled.cs:146-211`，缓存 `data/cache/harmony-2.9.0.0-prefix/` |
| `BepInEx/core/0Harmony.dll` | `1a21cc03424fc82c3dd1346905d16494536b9595ae4162228d99fb7c285c1031` | 同名反编译文件 `176-241`，缓存 `data/cache/harmony-2.9.0.0-bepinex-prefix/` |

这两份程序集都允许一个 Prefix 返回 false 后，另一 Prefix 继续执行。实际加载来源及同开的招募和财政结果尚待实机确认。

## 可复用做法

供应顺序、每城吞吐 gate、用 `__state` 配对恢复临时改写都可单独参考。扣款与职业变更跨越多个对象，在复用时要确认失败回滚以及同一操作的计量时点。
