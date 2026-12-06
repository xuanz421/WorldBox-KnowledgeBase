---
title: 诸天神座 0.3.3 时间神殿快照、回溯与分支提交
---

# 时间神殿快照、回溯与分支提交

证据为 `Mods/诸天神座（0.3.3）/` 和 WorldBox 0.51.2 snapshot。

## 快照和时间线分开写入

`CreateSnapshot` 在当前时间线末尾确定父节点，创建独立 `node_*` 目录，以原版 `SaveManager.saveWorldToDirectory` 生成可读档的世界副本。随后写节点 metadata、追加内存列表，再存档世界设置和 manifest。捕获异常会尝试清理节点目录；检查地图保存成功使用返回值非空，原版在部分写盘异常后仍可返回 `SavedMap`。自动任务还区分同一年度里已有的手动节点，避免重复创建（`code/Core/ShiDaiTimeTemple.cs:387-464,552-565`，WorldBox `SaveManager.cs:126-174`）。

## 先确认读档，再改变时间线

`LoadNode` 反射调用非公开 `SaveManager.loadWorld(string,bool)`，先暂存预期目录、节点 ID 和目标时间线。Loader 报告的规范化路径匹配后才接受请求，世界就绪时再检查归属。回到某条时间线的末端会切回该线，从历史节点读入则生成新分支。新分支在世界就绪后写 manifest，避免仅发起加载便改掉当前分支（`code/Core/ShiDaiTimeTemple.cs:601-657,670-729`）。

## 清单损坏和清单缺失

`SaveManifest` 写临时 JSON，删除旧 manifest 后再移动新件，报错只记日志。`LoadManifest` 在读入抛异常时设置修复标志，按 node metadata 重建主线。文件不存在或反序列化返回 null 时则创建空清单，不会走相同的目录重建路径。因此，在删除旧件之后中断，可能留下磁盘上的节点却没有导航索引。损坏清单重建为主线的顺序来自节点创建时间，原分支归属需要额外验证（`code/Core/ShiDaiTimeTemple.cs:149-211,241-253`）。

可复用点是节点数据与导航索引分开、以读档确认事件作为元数据提交边界。实际损坏恢复、跨分支回溯和地图写盘失败尚未实测。
