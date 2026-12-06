---
title: 跨模组对比总结
aliases:
  - Cross-Mod Summary
---

# Cross-Mod Summary

Reference Mods 的横向对比。按玩法找入口可用模组索引的 By System，按工程问题查这里的对照。收录范围使用 catalog 的 Tier，证据与验证状态以各 profile 和专题为准。

## 按技术用途查参考实现

| Mod | 一句话用途 |
|---|---|
| **economymod** | 后台统计、分帧年度阶段机、补数拆账，与外交大修共享税链；旧版另有城市贸易图的 DLL 反编译证据 |
| **diplomacy-overhaul** | 进贡与盈余的分类账、先发军饷后年结、子系统熔断、附庸与议会状态维护 |
| **zong-fa-zhi** | 宗子与王位独立决策，快照请求、纯内核、世界提交及账本事务 ID |
| **bingyuan** | 征募数量同时受兵额、城市预算与速率限制；与国库招募 gate 相交 |
| **chronicle** | 按月录军队、按年录疆域，重用未变化快照并以 GZip sidecar 存放 |
| **civilization-tech** | Culture 研究进度与派生修正、建筑许可检查与执行入口双门控 |
| **crown-of-thorns-and-sword** | 城池买卖与真实换国、强附庸参战传播，适合检查多对象事务的提交与失败边界 |
| **subspecies-expansion** | 共享 trait 的决策分拆，库就绪后解析，读档时补种 |
| **civilization-trait-expansion** | Culture/Kingdom/Actor trait 分层、原生城市消费点、国家解锁来源与分封流程；入库计量、随机上界、身份清理与库存刷新反例，未实机验收 |
| **chinesename** | IPatch 接口、程序集扫描自动注册、双注册兼容和局部 Harmony hook |
| **powerbox** | NML Feature 体系权威样本：40+ 神力全部走 ModAssetFeature/ModButtonFeature 自动发现，零样板 |
| **xavii-nation-types** | 王国/政体/外交系统改造全链路：定义表驱动+KingdomTrait+custom_data+行为树 tick 入口 |
| **guigu-cultivation** | 大型世界级模拟的工程实践：分帧切片、读档牺牲窗、Phase 延迟加载、逐补丁隔离 |
| **fanren-xiuxianzhuan** | 独立修仙体系完整范本：自建帧切片心跳+actor.data 全状态+宗门组织实体重建+六品灵石找零——与 guigu（挂原版月结）构成对偶实现 |
| **xuanmen-daojie** | 深度 Actor 改造：stats/data 双轨持久化、updateStats Transpiler、BatchActors 系统总线 |
| **ancient-warfare-3** | SQLite 档案随存档、协作式异步调度与存档屏障、DormantPatchTypes 停用门、自有寻路接管。C0-C6 的档案专题均可从主档查阅 |
| **actorhistory** | 事件观察类 mod 范本：40+ 事件钩子→分类叙事→SQLite 世界键隔离存储 |
| **zhutian-shenzuo** | 存档级快照时间线与节点 metadata 恢复，0.3.3 的 Actor dispatcher 汇总逐单位阶段 |
| **xuanjian-xianzu** | 修仙内容模组：TSV+Base64 世界字符串持久化、安全批量打补丁、金丹转世/权柄争夺 |
| **thefantasyworld** | 职业 RPG 层：trait 工厂+action_special_effect 逐帧升级、死亡保护链、神明复活存档落盘 |
| **shtoolkit** | 百宝箱型工具集：WorldBehaviourAsset 匿名闭包、多载合并 patch、Bresenham 视线遍历 |
| **boatrebalancebox** | 船只 rebalance 双层范式：数据层直改共享资产（零 Harmony）+ 行为层重写索敌/齐射/命中链——Boats 系统唯一 reference |
| **biology** | 1.0.7 的器官模拟与属性版本守卫，1.1.4 的持久寿命覆盖及可选本地配音进程 |
| **optime** | Feature<T> 配置热切换框架，Workshop 0.5.0 的 Actor pass 合并、minimap dirty list 与 sprite 节流 |
| **funboost** | 配置 gate 和 SkipFlags 协调，多次进入同一原版行为时有 Actor ID 重入守卫 |
| **sandbox** | 泛型类 manual Harmony patch 配方 + powers.clone 落地神力模板 |
| **familytree** | 死亡快照模式 + 纯 UGUI 平移缩放关系图 |
| **incensefiredway** | 特质升级链（境界后缀重写）+ 神明免疫 Prefix 批量否决（霸体）+ FMOD 直放 wav |
| **mapdeal** | 零 Harmony 深度地图操作：反射 tiles_map + SmoothLoader 生成链复刻 |
| **creepmobboost** | 零 Harmony 运行时决策注入：BehaviourTaskActor+DecisionAsset 挂现有种族主动筑巢 |
| **worldresilience** | 逆向侵蚀世界自愈（~180 行 Prefix 替换本体）+ 自定义世界法则注册（NML 旧式 IMod） |
| **buzzoff** | spawn-veto 否决范式微型样本（`__result=null; return false`） |
| **nerffiredamage** | 教科书级 Prefix 全量替换微型样本（烧血 10%→1%） |
| **unlock-all** | world_law default_state 直改 + 献祭计数保全解锁（NCMS） |
| **hanhai-unlock-all** | GameProgress 官方解锁后门 + 首帧布尔闸（NCMS 微型样本） |
| **simple-chinese-localization** | NML 本地化管线参考实现：IReloadable 热重载 + LocalizedText.Start Postfix 修刷新 |

## Harmony 安装方式

```text
逐类 CreateAndPatchAll（故障隔离）   guigu-cultivation, xuanjian-xianzu, boatrebalancebox
Assembly/PatchAll（一次挂载）        xavii-nation-types, xuanmen-daojie, actorhistory,
                                    fanren-xiuxianzhuan, zhutian-shenzuo, funboost, thefantasyworld
程序集扫描自动发现                   chinesename, zong-fa-zhi
反射扫描逐类有序 + DormantPatchTypes  ancient-warfare-3（停用门 + 空结果告警区分意外/主动）
Manual CreateProcessor（泛型类）     sandbox
```

## 覆盖：神力/系统入口

```text
NML Feature 体系          powerbox
powers.clone + DropAsset  sandbox, powerbox
GodPowerLibrary 直建       ancient-warfare-3, zhutian-shenzuo
WorldBehaviourAsset 闭包  shtoolkit
行为树节点 Prefix tick    xavii-nation-types, guigu-cultivation(BatchActors)
MonoBehaviour 自建心跳    fanren-xiuxianzhuan(CultivationUpdater), zhutian-shenzuo(YuanMaiTicker)
原版按钮挂接配置窗口       funboost(纪元按钮右键), fanren-xiuxianzhuan(自建 tab)
```

## 持久化载体

```text
actor.data 字符串键（随存档）    guigu, incensefiredway, xuanmen-daojie, chinesename,
                                fanren(fanren.* 键族), zhutian-shenzuo(三级键族)
Actor.data 自定义寿命            biology 1.1.4
Culture.data 研究事实            civilization-tech
Kingdom.data 独立国库            economymod, diplomacy-overhaul, crown-of-thorns-and-sword
map_stats.custom_data（世界级）  thefantasyworld, xuanmen-daojie, actorhistory(世界键),
                                zhutian-shenzuo(时代/本源/时间神殿设置)
存档槽目录文件                    guigu
存档目录 JSON sidecar           fanren(fanren_fangshi.json), ancient-warfare-3(SQLite 档案随存档导出)
persistentDataPath JSON         shtoolkit, xuanmen-daojie, zhutian-shenzuo(用户内容 3 代备份)
SQLite（sqlite-net）            actorhistory
SQLite（System.Data.SQLite 随包） ancient-warfare-3(118 表档案 + 进程隔离运行时库)
存档目录快照时间线                zhutian-shenzuo(时间神殿)
内存静态字典（会丢失）            familytree, biology(器官状态), bingyuan(欠饷缓存)
零持久化（纯资产+patch）          funboost, boatrebalancebox, nerffiredamage, unlock-all
```

## 财政来源与结算周期

| 实现 | 从哪里扣 | 国库状态与时机 |
| --- | --- | --- |
| `ref:economymod` 2.3.5 | 市民 `loot` 落税后按城主分成与实际城库入库拆账，年度从城库结贡 | `rb_king_treasury`。两个年度入口用正数游戏年的运行时年戳去重。 |
| `ref:diplomacy-overhaul` 0.14.0 | 城主 `loot` 进贡至国王/国库，国库进项按直属附庸规则转一份给宗主 | `vd_treasury`。年度按国家 ID 错峰，付军饷后本期转上期。 |
| `ref:crown-of-thorns-and-sword` 2.0 包 | 逐城从足额 Actor 的个人 `money` 扣人头税，另有教廷税和强弱附庸岁币 | `lm_v2_treasury`，教廷另存 `lm_v2_papal_treasury`。跨年重新排国家队列，每次 tick 最多处理两个有效国家。 |

三个余额字段各自保存。荆冠与剑扣过的个人钱会进入古典经济学后续 `money + loot` 采样口径，两个模组同时开启时实际先后有待实测。`DujActive` 则已确认会把普通市民税交回原版 `payTaxToLeader`，使古典经济学的正常市民税基不再从该入口增长。账本要对齐来源、收款方和滚动时点，才能比较同一年里的财政数据。证据见上述模组的税务专题与古典经济学 `Source/Core/GameHelpers.cs:397-407`。

款项迁移的对照可用 `ref:economymod` 城库余额差、`ref:diplomacy-overhaul` 先记败方国库再加城市赔款、`ref:crown-of-thorns-and-sword` 教廷税多账户入账，以及 `ref:funboost` 先尝试入库再按请求量发 loot。它们回答的是不同的计量问题，应记录请求量、实付、目标余额变化及记账金额。

## 同一原版操作里的不同写入者

| 入口 | 已确认的边界 |
| --- | --- |
| `City.tryToMakeWarrior` → `City.makeWarrior` | `ref:bingyuan` 从 Prefix 直接调用下层职业写入；`ref:diplomacy-overhaul` 在上层否决原版征兵，在下层 Postfix 归类禁军。两份本机 `0Harmony` 2.9.0.0 都先执行各 Prefix，再决定原方法是否跑，单个否决不足以限制另一个 Prefix 的世界写入。 |
| `Kingdom.setKing` | `ref:zong-fa-zhi` 以内部事务和候选规则放行，账本按最终君主 ID 检查；`ref:crown-of-thorns-and-sword` 可替换 `ref Actor pActor` 或拒绝；`ref:diplomacy-overhaul` 登记任职与摄政候选，后续开始摄政时再匹配在位君主 ID。应分别观测入口候选、最终君主和史书记录。 |
| `City.joinAnotherKingdom` | `ref:crown-of-thorns-and-sword` 的购城传 `pCaptured:false`，仅压住自己的捕获史钩子；`ref:diplomacy-overhaul` 的 Prefix 放行和平移交，王朝周期与禁军相关的 Postfix 仍各自检查安全门。换国行为的语义与日志抑制分属两个层面。 |

这些是静态调用关系。具体 Prefix 顺序、各模组安全开关和实际加载程序集影响联用结果。定位符号与待验证项见各 profile 和 `unresolved.jsonl`。换国证据补充为外交大修 `Code/Core/Hooks.cs:57-79`、`Code/Military/Guard.cs:404-421`。继位证据补充为荆冠与剑 `Code/Patches/HarmonyPatches.cs:400-443`、外交大修 `Code/Core/Hooks.cs:38-51` 和 `Code/Situations/Defs/Regency.cs:100-113`。

## 外置数据的写入与恢复

| 目的 | 参考实现 | 应分别验证的状态 |
| --- | --- | --- |
| 回放历史 | `ref:chronicle` 的 `chronicle.dat` | 对应地图、格式版本、连续差量链、换档时旧历史是否保留。 |
| 保留谱系 | `ref:zong-fa-zhi` 的主账本与宗子表 | 地图确实落盘、两个 sidecar 各自写入、读失败后旧代与只读状态。 |
| 回溯世界 | `ref:zhutian-shenzuo` 的地图节点和 manifest | 节点地图可读、节点元数据存在、清单可导航、载入确认后切换分支。 |
| 统计与事件历史 | `ref:economymod` 的世界 ID 历史与事件流 | 业务世界标识、写入确认、旧档回退，以及使用同一世界 ID 时的覆盖边界。 |

WorldBox 0.51.2 的 `SaveManager.saveMapData` 会捕获部分写盘异常、清理临时文件并返回 `SavedMap`。Chronicle 在保存 Postfix 无条件尝试写 sidecar，古典经济学检查结果非空，时间神殿以非空接受快照。宗法制额外比较地图文件的时间与长度并保留上代账本，仍存在地图成功而账本失败的路径。这里的判断依据是 `SaveManager.cs:126-183`、Chronicle `Code/ChronicleMod.cs:160-166`、古典经济学 `Source/Core/NationSave.cs:194-208`、诸天神座 `code/Core/ShiDaiTimeTemple.cs:418-429`、宗法制 `Code/Patches/LineageLedgerPatch.cs:183-217`。

## 性能技术要量哪段

| 技术 | 样本 | 保留的开销 |
| --- | --- | --- |
| 后台聚合、主线程发布 | `ref:economymod` | 采样仍遍历主线程数据；worker 失败会触发同步计算，需保留完整性标志。 |
| 把待办拆到多帧 | `ref:guigu-cultivation`、`ref:zong-fa-zhi` | 每步或每族的成本并无固定时间上限；年度/加载批次的取消与重试行为各异。 |
| 用脏格缩小计算范围 | `ref:optime` | 位表去重降低边缘颜色计算，整纹理上传和邻格失效仍需分别观测。 |
| 快照差量与有界重建 | `ref:chronicle` | 地形采样仍扫整图，压缩与顺序重放主要降低存储和恢复成本。 |

## Knowledge Gaps

1. **经济/资源循环的联测**——已有财政和资源消费证据，征兵成本与多模组财政写入顺序、农业与采矿全库存闭环仍需要专项验证
2. **Jobs/Professions 深度改造**——ancient-warfare 朝廷科举/官职、fanren ProfessionSystem 均为 secondary，仍无 primary
3. **Culture/Religion 创建型 API**——powerbox 有创建神力但未深挖数据结构
4. **Books/Items/Crafting**——文明科技已有选择/执行两处工艺门禁证据，fanren 有 data key 型法宝/丹药；物品资产注册与材料消耗的端到端闭环仍待深挖
5. **多人协作模组间通信**——ancient-warfare api/multiplayer 的 replica 只读 facade 提供首个正面样本；玄鉴仙族未声明 VideoCopilot 硬依赖仍是反面教材
6. **性能工程**——显著增强：optime（Feature 开关）+ guigu/fanren 帧切片 + ancient-warfare 异步调度/主线程时间预算 + zhutian ActorTickGate 门禁；仍缺 profiler 驱动的系统研究

这些缺口应写入 Z8（System Knowledge Map）的待调查清单。
