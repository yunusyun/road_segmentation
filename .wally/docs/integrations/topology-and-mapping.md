---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp]
symbols: [main, roadRegion, findBoundaryPoint, calConnectRegionNums]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/opencv.md, business/road-region-segmentation.md]
---

# 上下游参数组装与字段映射矩阵

专为"入口加参数/改阈值如何传导到管线各阶段与 OpenCV 调用实参"需求设计：本仓无下游请求字典，映射对象是入口载荷 → 管线中间 `Mat` → OpenCV 实参 → 输出信号。

## 1. 上游入口 → 管线扇出编排顺序表（Fan-Out Sequence）

| 上游入口 | 主编排函数（`路径:行号`） | 按序调用的处理阶段链 | 短路 / 聚合规则 |
|---|---|---|---|
| 控制台启动 `main` | `main`（`meanShift.cpp:18`） | `1. VideoCapture 读首帧`（`:26-27`）→ `2. roadRegion`（`:46`）→ `3. waitKey 阻塞`（`:51`） | 首帧为空不中断，空 `Mat` 一路传入引擎（[错误码字典](../contracts/error-codes.md)） |
| `roadRegion(img, pointSet)` | `roadRegion`（`roadDetect.cpp:192`） | `GaussianBlur`（`:194`）→ `pyrMeanShiftFiltering`（`:204`）→ 种子点 `floodFill` 循环（`:222-227`）→ 掩膜提取（`:232-243`）→ `fillHole`→`dilate`→`fillHole`（`:245-248`）→ `calConnectRegionNums`（`:265`）→ `findBoundaryPoint`（`:273`）→ `imshow`（`:303-304`） | 无任何分支短路；种子点循环 LIFO 消费完即进入下一阶段 |

## 2. 核心场景字段级映射矩阵（Field-Level Mapping）

### 场景：入口载荷 → OpenCV 调用实参

| 入口/中间字段（类型） | 转换/默认值注入逻辑 | 目标 OpenCV 调用 | 精确实参（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `fvideo`（`string`） | 硬编码常量，无转换 | `VideoCapture` 构造 | `E:/video/CH15-20170515134500.avi` | `meanShift.cpp:25-26` |
| `src`（`Mat`，BGR 三通道） | `cap >> src` 取首帧后按值传参（副本） | `GaussianBlur` | `img, img, Size(3,3), 1` | `meanShift.cpp:27` → `roadDetect.cpp:194` |
| `stack[0..7]`（`vector<Point>`，x=列 y=行） | LIFO 逐点出栈作 floodFill 种子 | `floodFill` | `dst, seed, Scalar(0,0,255), 0, loDiff, upDiff` | `roadDetect.cpp:222-227` |
| `lowValue`/`upValue`（`int`） | `isColor=true` 时三元复制三分量 | `floodFill` 第 5/6 实参 | `Scalar(2,2,2)` / `Scalar(20,20,20)` | `roadDetect.cpp:210-215` |
| `spatialRad`/`colorRad`/`maxPyrLevel`（`int`） | 字面常量直传 | `pyrMeanShiftFiltering` | `15, 30, 1` | `roadDetect.cpp:198-204` |
| `dst`（`Mat`） 染红像素 | 逐像素比较 BGR 三通道 | （纯 C++ 循环） | `mask.at<uchar>(i,j) = 255` | `roadDetect.cpp:232-243` |
| `mask`（`Mat`，单通道） | `MORPH_RECT` 结构元 | `getStructuringElement` + `dilate` | `Size(10,10)` | `roadDetect.cpp:246-247` |
| `grayValue`（`int&`） | 初值 50，每连通域 +50 | （写回掩膜灰度） | `mask.at<uchar>(k,t) = grayImgValue` | `roadDetect.cpp:261`、`:105`、`:111` |
| `boundaryPoint`（`vector<Point>`） | 每域 4 极值点 | `line` ×4 | `Scalar(255,255,255), 1, CV_AA` | `roadDetect.cpp:177-185` |

### 场景：管线中间产物 → 出口信号回填

| 中间产物键路径（类型） | 变形/回填逻辑 | 出口目标 | 源码锚点（`路径:行号`） |
|---|---|---|---|
| `dst`（染红后的漂移图） | 直接展示 | 窗口 `"meanshift"` | `roadDetect.cpp:303` |
| `mask`（含标号与白线的掩膜） | 直接展示 | 窗口 `"mask"` | `roadDetect.cpp:304` |
| 五段 `clock()` 差值 | `(end-start)/CLOCKS_PER_SEC` 格式化 | stdout 计时行 | `meanShift.cpp:49`、`roadDetect.cpp:207`、`:230`、`:268`、`:276` |

## 3. 通用参数拼装模式与共变修改清单（Co-Change Checklist）

- **无公共信封构造器**：所有 OpenCV 实参均为调用点字面量内联，不存在集中配置对象——新增可调参数时**必须**先落入 [配置字典](../contracts/configuration.md) 再改调用点，避免第三处散落。
- **唯一隐式协议**：`grayValue` 经 `calConnectRegionNums` 引用传出（`roadDetect.cpp:265`），`findBoundaryPoint` 以步长 50 反查（`:136`）；新增任何写灰度的代码都会破坏该协议。
- **新增/调整入口参数标准改动链（Agent Checklist）**：
  1. 入口载荷定义（`meanShift.cpp:25` 或 `:33-41`）；
  2. `roadRegion` 形参与管线注入点（`roadDetect.cpp:192` 起）；
  3. OpenCV 调用实参（对照 [OpenCV 契约](downstream/opencv.md) 的参数表）；
  4. 更新 [配置字典](../contracts/configuration.md) 常量表与本页映射矩阵；
  5. 人工核对两个窗口输出（本仓无自动回归，见 [构建与验证](../operations/dev-and-test.md)）。

## 4. 映射表维护规约（When to Update This Page)

| 触发变更 | 必须同步的本页小节 | 联动页 |
|---|---|---|
| 入口载荷增删（路径/种子/未来参数） | 第 1 节扇出表、第 2 节字段矩阵 | [入向接口参考](../contracts/api-reference.md)、[CLI 组件页](../architecture/meanshift-cli-entry.md) |
| 管线阶段增删或 reorder | 第 1 节阶段链、第 2 节映射行 | [WF-01 调用树](../business/road-region-segmentation.md)、[调用链全景](../overview/callchain-panorama.md) |
| OpenCV 实参调整 | 第 2 节实参列 | [OpenCV 契约](downstream/opencv.md)、[配置字典](../contracts/configuration.md) |
| 出口信号增删 | 第 2 节回填表 | [Runbook 观测信号表](../operations/runbook-and-observability.md) |

