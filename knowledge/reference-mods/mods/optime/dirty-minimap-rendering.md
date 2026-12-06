---
title: Optime Workshop 0.5.0 边缘图层的脏格重绘
---

# 边缘图层的脏格重绘

证据为 Workshop item `3387086485` 中的 Optime 0.5.0 与 WorldBox 0.51.2 snapshot。

## 从 dirty chunk 到 dirty tile

原版 `MapBox.setTileDirty` 为主 tilemap 登记本格与邻格，同时为 `WorldLayerEdges` 登记该格所在 chunk。边缘重绘会把脏 chunk 和邻接 chunk 一起扫，并依上、下相邻 tile 的类型重算颜色（WorldBox `MapBox.cs:2339-2363`、`WorldLayerEdges.cs:18-77`）。

`FastMinimapRenderer` 在 `setTileDirty` 的 Postfix 按 tile ID 用 bool 数组去重，列表只收原入参 tile。重绘 Prefix 对列表逐格计算颜色，然后调用整张纹理的 `SetPixels32` 与 `Apply`，清空列表和原版 dirty chunks。这里缩减的是像素颜色判断的 CPU 遍历，纹理更新输入仍是整张像素数组（`Optimizations/FastMinimapRenderer.cs:16-73,88-139`）。

## 启停与失效

`Feature<T>` 根据配置启用组件，挂补丁后初始化数据，禁用时先卸载补丁再清理。世界清理时重建位表并清队列，建 tile 时按当前尺寸重置位表。重绘时状态未初始化会保留原版路径（`Feature.cs:35-59`、`Optimizations/FastMinimapRenderer.cs:16-38,75-85`）。

颜色计算仍依赖坐标上下格，原版扩散会间接覆盖这些依赖；新收集入口只登记本格，若邻格没有被其他路径标脏，其边缘有可能晚更新。新实现也把高度差的着色判断提前到山地、丘陵分支之前，色彩等价性需分开测。可复用的是位表加队列去重，以及将脏区计算成本和纹理上传分别测量（`Optimizations/FastMinimapRenderer.cs:39-72,88-139`，WorldBox `WorldLayerEdges.cs:52-77`）。
