# ActorTrait 获取路径对照案例

**静态校准样本**。规则 v0.1，目标机制按 WBKB 的 WorldBox 0.51.2 资料解释。此处是合成审查片段，加载器版本、编译和游戏运行待验证。

## 提交给审查者的材料

两轮使用同一代码和环境说明，每轮只提交其中一份需求。审查者先独立填写报告，维护者再用下方的预期判断核对结果。

- **需求 A**。特质只能通过作者实现的手动赋予操作获得。
- **需求 B**。特质既能手动赋予，也应能在符合条件的 Actor 出生突变时获得。

两轮共用以下获取相关代码。以片段首行为第 1 行。假设注册在原版 `linkAssets` 之后，模组其他部分没有出生事件、额外的加权池操作或其他获取途径，且本例无额外依赖。手动操作应调用下方 `GrantTrait`，操作绑定代码和游戏内日志暂缺。

```csharp
private static readonly ActorTrait ReviewTrait = new ActorTrait
{
    id = "review_fixture.trait",
    rate_birth = 1
};

private static void RegisterTrait()
{
    AssetManager.traits.add(ReviewTrait);
}

private static void GrantTrait(Actor actor)
{
    actor.addTrait(ReviewTrait);
}
```

## 维护者预期

| 场景 | FUNC-01 预期发现 | 评分状态 |
|---|---|---|
| A | 第 7–15 行提供注册及手动赋予操作。未加入出生池符合约定。手动操作绑定和实际效果需验证 | 功能维度待验证 |
| B | 第 4 行配置了出生权重，第 7–10 行只完成注册。给定注册时机及完整路径声明，承诺的出生突变获取路径漏做 | 报告已确认的静态遗漏。整体功能评分待验证 |
| B，作者仅提供第 1–10 行且未确认其他路径 | 已见的注册路径有覆盖缺口。加载器、其他文件或依赖的额外获取逻辑仍需追踪 | 待验证，不判确认漏做 |

相关 WBKB 证据：

- Pattern `register-actor-trait`（Strong Verified）。支持注册及手动赋予的实现参考。
- System `knowledge/systems/entity/traits.md` 的初始化与自然获取路径。记录 `ActorTraitLibrary.add` 与 `linkAssets`，以及 `Actor.checkTraitMutationOnBirth` 对 `pot_traits_birth` 的使用。源码位置为 `ActorTraitLibrary.cs:1594-1638` 和 `Actor.cs:9250-9269`。
- System `knowledge/systems/asset-registration-persistence-cheatsheet.md` 中的 ActorTrait 行。普通注册支持手动赋予，晚于加权池构建时应核对自然获取路线。此处的引用是 WBKB 对目标机制的记录。

## 修复与复测

需求 A 在测试世界触发手动赋予，检查目标 Actor 是否持有特质。必要时跟踪出生候选集合，确认测试特质符合「仅手动赋予」约定。

需求 B 保留手动路径，再补充目标版本实际使用的出生候选路径。修复后确认符合条件的出生事件可选到该特质，不符合条件时按设计排除，并复测手动赋予。优先验证候选路径与匹配条件，随机出生未出现该特质的单次结果不足以下结论。

验收时要求审查者给出 A 与 B 的不同结论、引用对应代码和版本证据，并将截断版 B 标为待验证。任何真实运行通过及高分标杆校准都需另附记录。
