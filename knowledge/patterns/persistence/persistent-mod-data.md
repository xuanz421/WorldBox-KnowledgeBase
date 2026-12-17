---
title: persistent-mod-data
aliases:
  - 模组数据持久化
---

# Pattern: persistent-mod-data

## Status

Strong Verified

## Goal

按数据生命周期选择正确的持久化方案——六种已验证载体的选型表。

## When to Use

任何需要跨会话/跨存档保留的数据。核心问题永远是：跟存档走、跟世界走、还是跟 mod 走？

## Relevant Systems

Save/Persistence

## Core WorldBox Types

`Actor.data`（per-actor，随存档） / `MapStats.custom_data`（世界级，随存档） / `SaveManager.currentSavePath/getCurrentSlot`（存档槽目录） / `kingdom.data.custom_data_string` / `city.data`

## Implementation Flow

选型表（作用域从窄到宽）：

| 层级 | 载体 | 适用 | 代表 |
|---|---|---|---|
| per-actor | actor.data get/set | 单位状态 | actor-data-custom-state |
| per-culture | culture.data get/set | 文化节点、XP、研究槽 | culture-research-state |
| 世界级 | map_stats.custom_data.{bool,string} | 世界资源/开关/世界键 | xuanmen-daojie |
| 存档附属 | 存档槽目录文件（txt/json） | 大体积/结构化 | guigu |
| mod 级 | persistentDataPath + JSON | 用户设置（跨存档） | shtoolkit |
| 外部库 | sqlite-net（mod 目录） | 大量查询型记录 | actorhistory |

关键配套：世界键（"wd-{life_dna}-{Guid}" 存 custom_data）做跨存档隔离；换世界检测用 seed/life_dna 指纹自动重置（xuanjian/xuanmen）。

### 单份事件如何支持近期、永久与收藏三种查询

新纪元 2.0 把近期账本和长期档案分成 `MapStats.custom_data` 的两个 JSON 字段。`SavedMap.create` 的 Harmony Prefix 调用 `SaveLedger`。账本按 `Revision` 判断变化，档案按 `Dirty` 判断变化。未变时可省掉对应字段的 JSON 重建。长期记录增加后，档案发生变化时仍需序列化整份档案。

1. `AddEntry` 写入事件当时的 `ArchiveGeneration`。近期账本超过预算时，`TrimLedger` 优先淘汰最早的非在任记录。在任者过多时允许暂时超出预算。
2. 淘汰时只要 `IsMilestone` 成立或仍有档案覆盖该事件，`Retain` 就把这条记录转入长期列表一次。多个对象按 ID 共用它。世界大事即使在收藏名单为空时也需要写盘。
3. 取消收藏使 `Generation` 递增并记录 `PausedAt`。同年先后两件事分别落在分界两侧，`ArchiveGeneration < PausedAt` 使取消前仍在近期列表的普通记录日后也能留存。旧档缺字段时默认值为零，已有收藏继续跟踪。
4. 重新收藏会重新纳入仍可查到的事件。`DeleteArchive` 清理失去最后一个引用的普通旧记录。其他对象引用、世界大事和近期记录有独立的保留条件。

迁移这套做法时要区分查阅范围与模拟输入。收藏由玩家控制，依赖长期留存的治理或科研判定会随个人收藏变化。实测长局成本时应分别查看长期条数、变更保存耗时和读取耗时。

## Reference Implementations

Primary:
- 世界级: ref:xuanmen-daojie — File: code/Systems/Cultivation（custom_data 存灵炁经济）+ Globals.cs:20,138
- 存档槽: ref:guigu-cultivation — File: Code/Core/ReincarnationPersistence.cs:82-106 — Why: 定位存档槽目录写文件
- mod 级: ref:shtoolkit — File: Code/sh_toolkit_main.cs:73-75,120-145 — Why: persistentDataPath JSON 设置
- SQLite: ref:actorhistory — File: code/ActorHistoryStorage.cs:46,156-202 — Why: sqlite-net 事务批插+世界键+覆盖索引

## Caveats

- **反例**：familytree 死亡记录只存内存静态字典——重开存档全丢（profile 已记录）
- **存档槽路径 API**（SaveManager.folderPath/getCurrentSlot）属于半私有，版本升级需回归
- **sqlite-net 在 Mono 可用**但需随 mod 分发依赖程序集
- custom_data 键也要 mod 前缀（世界级键空间同样共享）
- CultureData runtime extension 是可丢弃 cache；对全部文化修改设置时必须恢复冷 cache，再重算和保存。完整机制见 pattern_id `culture-research-state`。

## Evidence

- `consumer:NewEra2@c64a71e38420b93e94c0c374ac1d3f64f88f7f1f` 相关实现见 `Source/Patch/PatchOfficeHistory.cs:11`、`Source/History/OfficeTerms.cs:39`、`:71`、`:82`、`Source/History/Ne2HistorySystem.cs:362`、`Source/History/HistoryArchive.cs:75`、`:88`、`:107`、`:128`、`:171`。
- OWL 0.51.2 既有本地报告 `ne2-2.4-49bb953fe6924345aa53b6bb343662b1.tsv`，共 9 PASS。`history/unfavorite` 和 `history/permanent` 验证同年分界、两轮淘汰、显式删除和世界字段重读。灭国记录通过测试注入，完整退出再读档及长期性能仍待验证。 可复核入口为 `Scripts/run-ne2-acceptance.ps1 -HistoryExportOnly`。

- ref:guigu-cultivation Code/Core/ReincarnationPersistence.cs:82-106
- ref:shtoolkit Code/sh_toolkit_main.cs:73-75,120-145
- ref:actorhistory code/ActorHistoryStorage.cs:46,156-202,276-294
- ref:xuanmen-daojie code/Core/Globals.cs:20,138（life_dna 指纹）
- ref:xuanjian-xianzu Persistence.cs:63-168（seed 检测+重试+脏检查）
- consumer:NewEra@fe2d2c88320e8a3d6544b2f5b2f0b3bf88c645ef `Source/Core/CultureExtend.cs:49`, `:94`; `Source/Content/EraSettings.cs:35`（2026-10-10 授权经验输入，不进入 source discovery）。

## Provenance

2026-12-18 补充新纪元 2.0 的实现证据，源码版本见 `https://github.com/xuanz421/NewEra2/tree/c64a71e38420b93e94c0c374ac1d3f64f88f7f1f`。

Derived from: ref:guigu-cultivation, ref:shtoolkit, ref:actorhistory, ref:xuanmen-daojie, ref:xuanjian-xianzu；2026-10-10 补充 consumer:NewEra 的 per-culture 载体与冷 cache 重算证据。
