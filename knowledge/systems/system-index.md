---
title: 源代码索引
aliases:
  - Systems Index
---

# 源代码索引（Systems Index）

查 WorldBox 本体的类型、调用链、数据归属和扩展点。用 [catalog.json](catalog.json) 的 `system_id` 或 `core_types` 找系统文档。原版证据基线为 `worldbox-0.51.2-51d275f0168b`。需要精确的 member 签名和引用位置时，用本地 `wbkb` 查询对应快照。

## Entity

- [actor](entity/actor.md) — Actor / ActorData / ActorAsset / ActorManager：三层结构、创建-更新-死亡全生命周期、custom_data 扩展点
- [traits](entity/traits.md) — ActorTrait / TraitGroupAsset / AssetManager.traits：trait 注册、base_stats 注入、持久化与漂移边界

## Settlement

- [city](settlement/city.md) — City / CityData / CityManager：城市生命周期、公民归属、dirty 重建
- [buildings](settlement/buildings.md) — BuildingAsset / BuildingLibrary / BuildingManager：建造管线、容量语义

## Economy

- [resources](economy/resources.md) — ResourceAsset / CityStorageSlot：生产-消耗-搬运调用链闭环、存储归属
- [jobs](economy/jobs.md) — ActorJob / CitizenJobAsset / ProfessionAsset：两轴四层的职业/工作体系
- [items](economy/items.md) — ItemAsset / Item+ItemData / ActorEquipment：有身份物品、装备合成、词缀池

## Political

- [kingdom](political/kingdom.md) — Kingdom / KingdomData / KingdomManager：双层身份、clan/alliance/war、政体扩展

## Technical

- [assets](technical/assets.md) — AssetManager / *Library / *Asset：注册管线、init 三阶段、linkAssets 派生结构
- [save](technical/save.md) — SaveManager / SaveCustomData：落盘路径、id 稳定性、缺失静默丢弃

## 跨系统速查

- [资产注册与持久化速查](asset-registration-persistence-cheatsheet.md) — 6 类资产（Trait/Building/Resource/CitizenJob/Equipment/Custom Data）注册与持久化单页消费层 + BuildingAsset 最小字段 checklist（跨系统消费层文档，非 system，不进 catalog.json）

## Planned / Partial（未调查）

- culture（A）/ combat（A）/ boats（A）/ behaviour（A，多系统 deferred 汇聚点）
- world（B）/ ui（B，partial）/ events（B，partial）

全量清单、Tier 依据与命名修正见 [SYSTEM_INVENTORY.md](SYSTEM_INVENTORY.md)。

## Tree Metadata

- [SYSTEM_INVENTORY.md](SYSTEM_INVENTORY.md) — 系统清单、命名修正与六批 harvest 日志
- [S_TIER_AUDIT.md](S_TIER_AUDIT.md) — S 级收尾审计（10/10 verified 维持、跨系统一致性）
