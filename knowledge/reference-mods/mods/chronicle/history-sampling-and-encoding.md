---
title: Chronicle 1.3.0 历史采样、地形增量与存档侧写
---

# 历史采样、地形增量与存档侧写

证据为 `Mods/Chronicle_1.3.0/`。

## 采样时钟

`ChronicleRecorder.Update` 在世界就绪、地图有分区且 Loader 空闲时采样。以游戏时间除以 5 取整标记月份，月份变更才采军队，年份变更才采年度帧。跳过的月份没有逐月补录。年度帧采领土所有权、地形、首都及战事，复用内容相同的领土数组，建筑采取更稀疏的采样。月度列表最多 24,000 条，旧样本从头移除（`Code/ChronicleMod.cs:50-74`、`Code/ChronicleHistory.cs:88-94,153-213,233-247`）。

## 地形增量与随机定位

`captureTerrain` 扫当前地图，把每 tile 类型转成 palette byte。`addTerrain` 复用完全相同的地形帧，变化少于地图大小的八分之一且增量链未到上限时，保存变化坐标与新值，否则保存全量。回放时找到最近全量帧，顺序播放可沿用已恢复的缓存再应用增量。压缩降低了历史大小，每次地形采样仍需扫描当前整图（`Code/ChronicleHistory.cs:386-459`）。

## 存档交接

原版 `SaveManager.loadData` Prefix 暂存档案路径并挂起采样，`MapBox.finishMakingWorld` Postfix 读取该路径的 `chronicle.dat`。接受检查比对宽、高和分区数，因此尺寸完全相同的外来 sidecar 也会通过这道检查。文件内含 magic、版本、palette、地形全量或增量、年度帧与月度记录，领土数组用 RLE 串行化。写入先完成临时文件，再删除旧件并移动新件（`Code/ChronicleMod.cs:77-113,141-166`、`Code/ChronicleHistory.cs:127-141,552-570,617-677,680-728,873-906`）。

异频采样、有界增量链及回放缓存可独立参考。尺寸一致性和临时文件换代是单独的校验问题，源文件成功写入与地图文件同步、低频采样对回放效果的影响仍待实测。
