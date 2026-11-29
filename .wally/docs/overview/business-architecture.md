---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp]
symbols: [main, roadRegion]
upstream: [INDEX.md]
downstream: [business/index.md, business/road-region-segmentation.md, business/domain-models/index.md]
---

# 业务架构全景

本仓服务单一角色（算法开发者/研究者），交付单一业务能力：从交通监控视频首帧中半自动提取道路区域掩膜与外接四边形，供算法调参与效果目视评估；无多仓协作、无线上业务闭环。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源 (Actors)"]
        DEV["算法开发者 (终端启动)"]
    end
    subgraph domains ["业务能力域"]
        D1["DOM-01 道路区域分割"]
    end
    subgraph comps ["支撑组件与依赖"]
        C1["CLI入口 main"]
        C2["分割引擎 roadRegion"]
        C3["OpenCV SDK + 视频素材"]
    end

    DEV --> D1
    D1 --> C1
    C1 --> C2
    C2 --> C3
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心数据实体 | 归属代码模块 | 核心前置约束 | 关联业务清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | 道路区域分割 | 均值漂移预处理 + 种子点染色生长 + 形态学修补 + 连通域分析，产出可视化掩膜 | `src`/`dst`/`mask`（Mat）、`regionSet`（域档案） | `meanShift.cpp`、`roadDetect.cpp` | 素材就位于硬编码路径且种子点落在路面 | [业务总表](../business/index.md) |

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口（`路径:行号`） | 串联组件与依赖（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| `WF-01` | 视频首帧道路区域提取与可视化 | `main`（`meanShift.cpp:18`） | `main → roadRegion → OpenCV → imshow` | `背景0 → 前景255 → 标号50..250 → 白线255` | [`business/road-region-segmentation.md`](../business/road-region-segmentation.md) |

## 4. 全局业务不变量（不可破坏的业务红线）

1. **掩膜二值不变量**：连通域编号前 `mask` 只允许 `{0,255}` —— 校验锚点：染色提取 `roadDetect.cpp:232-243`、`fillHole` 清洗 `:22-37`、非零判据 `:66`。
2. **标号协议不变量**：连通域标号从 50 起、步长 50，反查连线必须同步 —— 校验锚点：`roadDetect.cpp:111`（写入）与 `:136`（反查）成对。
3. **种子点-素材耦合不变量**：8 个种子坐标与视频分辨率一一对应，换素材必换种子 —— 约束锚点：`meanShift.cpp:25` 与 `:33-41` 同源维护。
4. **无副作用退出不变量**：流程不落盘、不改仓内文件，重跑即重置 —— 事实锚点：`roadDetect.cpp:303-304`（仅显示）与 `git ls-files` 零输出产物。

> 流程细节、精确阈值与失败面：[WF-01 专页](../business/road-region-segmentation.md)；数据实体字段字典：[领域数据模型](../business/domain-models/index.md)。
