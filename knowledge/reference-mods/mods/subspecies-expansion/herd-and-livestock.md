---
title: 亚种拓展 2.6.0 牧群的住房、人口与捕食入口
---

# 牧群的住房、人口与捕食入口

证据为 `Mods/亚种拓展_2.6.0/`。

## 两个 trait，各自有消费点

`subspecies_livestock` 与 `subspecies_herd` 作为独立的 `SubspeciesTrait` 注册，通过 Actor 当前的 Subspecies 判断。牧群的 `BehFindHouse.execute` Prefix 直接跳过找房，`City.getPopulationPeople` Postfix 从报告人口扣除牧群，`City.updateCityStatus` 只从 homeless 扣没有房子的牧群。已有房屋不在这些 patch 中迁出。人口和 homeless 是两个独立口径（`Code/Traits/LivestockHerdTraits.cs:40-65,107-185,241-308`）。

肉畜涉及搜寻、可攻击目标判断及命中后的进食。`MeatSourceRules` 识别携带肉畜 trait 的亚种，修改猎食和猎人搜索所读的肉源、食性及同国/同物种条件。普通攻击判定失败后，`LivestockCanAttackPatch` 需看到调用方启用了阵营检查，并重查捕食者、目标、食性和部分攻击条件，才改为放行。该参数描述调用选项，Postfix 收到的返回值没有携带原版拒绝原因。命中路径也被补丁改写以识别这些肉源（`Code/Traits/MeatSourceRules.cs:41-80,160-229,268-352,362-405,420-459`）。

## 成本与兼容边界

人口与 homeless 入口各自扫描城市单位表，而找房 gate 不改变 `city.units` 成员关系。其他模组直接读取该列表或原版其他 `CityStatus` 字段时，读到的口径可能不同。两个 Transpiler 搜索点和直接攻击入口也依赖原版方法结构。

可复用的是 trait 注册之后逐个接到行为、统计和下游结算，让每个入口只处理自己负责的条件。人口刷新频率、现有住房、同国肉畜和饥饿流程仍需要游戏内验证。
