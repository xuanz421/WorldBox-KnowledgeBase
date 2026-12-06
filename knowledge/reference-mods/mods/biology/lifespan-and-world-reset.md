---
title: 生物学 1.1.4 寿命覆盖与器官状态隔离
---

# 寿命覆盖与器官状态隔离

证据为 `Mods/Biology1.1.4/`，版本声明位于 `mod.json.close`。这里讨论游戏 Actor 的模拟状态。

## 两种状态所有权

自定义寿命写入 `Actor.data` 的 `bio_lifespan_override`，同时刷新 `stats["lifespan"]` 和 Actor ID 登记。自然死亡入口直接读 Actor data，登记只服务重放热路径。读档后登记从零开始，自然死亡检查遇到有效覆盖值时可再次登记，无覆盖时移除残留键（`Code/MortalityGuard.cs:11-25,54-75,107-143`）。

器官伤情从 `HealthSimulator.TryGetState` 读取已存在的内存状态。切换或重新加载世界时，`BioWorldReset` 用 `MapBox.on_world_loaded` 逐项清理器官状态表、寿命登记、复活收藏和其他按 Actor ID 保存的运行态。在此入口，Actor 身上的持久寿命覆盖继续由 Actor data 提供（`Code/BioWorldReset.cs:18-38`、`Code/HealthSimulator.cs:548-571`、`Code/MortalityGuard.cs:161-164`）。

## 自然死亡检查

`MortalityGuard.Ensure` 解析 `Actor.b55_updateNaturalDeaths` 与精确四参 `die` 后才挂 Prefix。超寿命且非不朽时请求 `AttackType.Age`；已有致命器官状态则走独立快速判断或节流模拟。无相关状态的普通 Actor 仍走原版路径（`Code/MortalityGuard.cs:28-50,54-94,167-200`）。

`ForceDie` 用临时 flag 防重入并反射调用 `Actor.die`，其返回成功只表示调用未抛异常。年龄分支在调用后直接跳过原版自然死亡，不检查 `ForceDie` 返回值。若其他 Prefix 拒绝死亡或调用失败，实际状态要看下一轮检查（`Code/MortalityGuard.cs:80-85,203-223`）。

可复用点在于将权威保存字段和运行时索引分开、全局自然死亡检查只读已有状态，以及跨世界按明确生命周期销毁缓存。存读档、覆盖值重放与死亡补丁联用待实测。
