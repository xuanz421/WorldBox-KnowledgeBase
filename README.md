# WorldBox Knowledge Base (WBKB)

WBKB 是供 AI 辅助开发 WorldBox 模组的公开知识库。它把原版代码事实、参考模组的实现思路和可复用模块分开组织。能读取 GitHub 的 AI 可以直接使用仓库链接。

| 开发问题 | 入口 |
| --- | --- |
| 原版有什么 API，调用顺序和数据流是什么？ | [源代码索引](knowledge/systems/system-index.md) |
| 其他模组怎么实现类似功能，有哪些技术取舍？ | [模组索引](knowledge/reference-mods/mod-index.md) |
| 有哪些做法可以接入我的模组？ | [模块索引](knowledge/patterns/module-index.md) |

## 给 AI 使用

```text
请用 WBKB 辅助我开发 WorldBox 模组：
https://github.com/xuanz421/WorldBox-KnowledgeBase

先读 AI-GUIDE.md，再按我的问题选择源代码、模组或模块索引。
查模组时，按机制比较实现思路与技术取舍。落地时，回到原版代码证据核对 API 和调用时机。
给出相关文档和证据位置，标出需要核对的行为。
```

[AI 阅读指南](AI-GUIDE.md) · [知识库总入口](knowledge-index.md)

## 从实际问题查实现

- 如何让世界记住一场战争，又能在取消收藏后停止追踪普通事件？[按世界保存与按事件留存](knowledge/patterns/persistence/persistent-mod-data.md)
- 如何跨页选中历史记录，导出时避免把游戏对象交给后台线程？[窗口生命周期、分页与导出](knowledge/patterns/ui/native-window-log-integration.md)

## 本地维护

公开阅读只需能访问 GitHub。维护者可以在本地提取 WorldBox `Assembly-CSharp` 和 NeoModLoader 的源码快照、建立 SQLite 代码索引，并核对知识条目的证据。仓库发布整理后的知识和工具。原始程序集、完整反编译快照和生成数据库保存在本地。 [架构与数据流](docs/ARCHITECTURE.md) · [维护规则与命令](AGENTS.md)
