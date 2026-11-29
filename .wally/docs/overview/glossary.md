---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [roadDetect.h, roadDetect.cpp, meanShift.cpp]
symbols: [isVisit, connectRegionNumSet, calConnectRegionNums, Binary, fillHole, findBoundaryPoint, roadRegion, main]
upstream: [INDEX.md]
downstream: [business/domain-models/index.md, architecture/road-segmentation-engine.md]
---

# 领域术语与代码符号精确映射表

消除道路分割需求话术与 C++/OpenCV 源码符号之间的命名鸿沟，供 Agent 将自然语言需求精准翻译为代码符号与文件位置。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求/业务常见叫法（含别名/缩写） | 精确技术与业务定义 | 源码对应类 / 结构 / 函数 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 道路区域 / 路面区域 | 以种子点为起点、颜色相近的像素经 floodFill 染红后提取的连通掩膜 | `roadRegion` 内 `mask` 提取循环 | `roadDetect.cpp:232-243` |
| 种子点 / 初始点 / 自动模块点 | 硬编码在 main 中的 8 个 `cv::Point`，LIFO 供 floodFill 使用（变量名 `stack` 但实为 `vector<Point>`） | `main` 中 `stack` | `meanShift.cpp:33-41` |
| 均值漂移 / MeanShift 预处理 | OpenCV 金字塔均值漂移滤波，平滑色彩后再做区域生长 | `pyrMeanShiftFiltering` 调用 | `roadDetect.cpp:204` |
| 漂移半径（空间/色彩） | 均值漂移的空间半径与色彩半径参数 | `spatialRad`、`colorRad` | `roadDetect.cpp:198-199` |
| 掩膜 / mask / 二值图 | 记录"是否属于道路区域"的单通道 8 位图，仅含 0 与 255 | 局部变量 `mask` | `roadDetect.cpp:232` |
| 连通域 / 连通区域 | 掩膜内 8 连通的像素集合，DFS 栈扫描编号 | `calConnectRegionNums` | `roadDetect.cpp:39-130` |
| 连通域标号 / 灰度标号 | 每个连通域被写入掩膜的灰度标识，从 50 起、步长 50 | 参数 `grayImgValue`（引用递增） | `roadDetect.cpp:111` |
| 孔洞填充 | 用边缘 floodFill + 反色 + 按位或修补掩膜内部黑洞 | `fillHole` | `roadDetect.cpp:22-37` |
| 边界点 / 极值点 / 四角点 | 每个连通域的最上/最左/最下/最右像素点（非真实轮廓） | `findBoundaryPoint` | `roadDetect.cpp:132-189` |
| 二值化 | 把灰度图压成 0/255 的清洗步骤（阈值 10） | `Binary` | `roadDetect.cpp:4-20` |
| 膨胀 | 10×10 矩形结构元膨胀，弥合道路区域裂缝 | `cv::dilate` 调用 | `roadDetect.cpp:246-247` |
| 耗时打点 | 五处 stdout 计时输出，是本仓唯一的可观测信号 | `cout << "..."` 系列 | `meanShift.cpp:49`、`roadDetect.cpp:207` |

## 2. 易混概念严格辨析（Disambiguation）

| 概念 A（`源码符号`） | 概念 B（`源码符号`） | 关键差异（粒度 / 读写时机 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| `src`（main 的原始帧） | `img`（roadRegion 形参） | `roadRegion(Mat img, ...)` 按值传参，函数内 `GaussianBlur(img,img,...)` 只改副本，main 的 `src` 不受影响 | `meanShift.cpp:24` vs `roadDetect.cpp:192-194` |
| `dst`（均值漂移输出） | `mask`（道路掩膜） | `dst` 是三通道滤波图并承载红色 floodFill 染色；`mask` 是从 `dst` 提取的二值单通道图 | `roadDetect.cpp:204` vs `roadDetect.cpp:232-243` |
| `stack`（main 的种子点容器） | `stack`（calConnectRegionNums 内 DFS 栈） | 前者是 8 个种子点的 `vector<Point>`（名字有误导性）；后者是 DFS 遍历用的临时栈，两者无数据传递 | `meanShift.cpp:33` vs `roadDetect.cpp:58` |
| `findBoundaryPoint` 的 `minHightX/minHightY` | `cv::Point(x=列, y=行)` 惯例 | 变量名 X 后缀存的是行号 i、Y 后缀存列号 j，与 Point(x,y) 恰好相反；`Point(minHightY, minHightX)` 才是正确的(x=列,y=行) | `roadDetect.cpp:138-145` vs `roadDetect.cpp:177-180` |
| `regionSet`（连通域档案） | `validImg`（访问标记矩阵） | `regionSet` 记录起点/编号/点数；`validImg` 是逐像素的 `isVisit{flag,pixelValue}` 网格 | `roadDetect.h:16-20` vs `roadDetect.h:11-14` |
| `grayValue`（roadRegion 的初值 50） | `grayImgValue`（calConnectRegionNums 的递增值） | 同一变量经引用传出：进入时 50，每接受一个连通域 +50；调用 `findBoundaryPoint(mask, grayValue)` 时已是终值 | `roadDetect.cpp:261` vs `roadDetect.cpp:265-273` |

## 3. 代码命名与枚举惯例

- **文件角色约定**：`roadDetect.h` 只放结构体（`isVisit`、`connectRegionNumSet`）与五个处理函数声明（`roadDetect.h:25-36`）；实现全部在 `roadDetect.cpp`；`meanShift.cpp` 是唯一可执行入口。
- **关键字面量约定**：道路红 `Scalar(0,0,255)`（BGR，`roadDetect.cpp:225`）；掩膜前景 `255`、背景 `0`；连通域标号序列 `50/100/150/...`（步长 50，`roadDetect.cpp:111`）；边界线白色 `Scalar(255,255,255)`（`roadDetect.cpp:182-185`）。
- **计时标签字面量**：`"meanshift Time : "`、`"FloodFill time:"`、`"ConnectRegion time:"`、`"Find BoundaryPoint time:"`、`"Total time:"`，排障 grep 时须按原文匹配。

## 4. 术语 → 文档路由对照

| 需求关键词命中 | 优先跳转页面 |
|---|---|
| 种子点 / 素材 / 视频路径 | [CLI 入口组件](../architecture/meanshift-cli-entry.md)、[配置字典](../contracts/configuration.md) |
| 阈值 / 容差 / 半径 / 步长 | [配置字典](../contracts/configuration.md)、[WF-01 规则表](../business/road-region-segmentation.md) |
| 连通域 / 标号 / 掩膜 / 前景 | [领域数据模型](../business/domain-models/index.md)、[分割引擎](../architecture/road-segmentation-engine.md) |
| 计时 / 耗时 / 打点 | [Runbook 观测信号表](../operations/runbook-and-observability.md) |

