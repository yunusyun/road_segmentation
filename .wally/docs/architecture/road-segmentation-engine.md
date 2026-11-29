---
kind: component
scope: road-segmentation-engine
status: draft
origin: generated
source_paths: [roadDetect.h, roadDetect.cpp]
symbols: [Binary, fillHole, calConnectRegionNums, findBoundaryPoint, roadRegion, isVisit, connectRegionNumSet]
upstream: [architecture/meanshift-cli-entry.md, business/road-region-segmentation.md]
downstream: [integrations/downstream/opencv.md, business/domain-models/index.md]
---

# `roadDetect`（道路区域分割核心引擎）

本引擎以"均值漂移平滑 + 种子点 floodFill 染色 + 形态学修补 + DFS 连通域编号 + 极值点连线"五段管线，从单帧视频图像中提取道路区域掩膜与外接四边形。核心输入输出均为 OpenCV `Mat`（无持久化、无返回值，结果通过 `imshow` 窗口与掩膜副作用呈现）。

## 1. 引擎核心不变量（Hard Invariants）

1. **掩膜二值不变量**：进入连通域编号前，`mask` 只允许含 `{0, 255}` 两值——由染色提取循环（`roadDetect.cpp:232-243`）、`fillHole`（`roadDetect.cpp:245`）与 `Binary` 清洗共同保证；一旦出现中间灰度，`calConnectRegionNums` 的 `pixelValue` 非零判断（`roadDetect.cpp:66`）会把噪声当连通域。
2. **标号步长不变量**：连通域灰度标号从 50 开始、每接受一个域 `+50`（`roadDetect.cpp:111`），`findBoundaryPoint` 以 `k=50..grayValue` 步长 50 反查（`roadDetect.cpp:136`）——两处步长必须同步修改，且标号总数超过 5 个时 300 截断为 44（uchar 上限 255），后续域既无法被 `k` 循环命中也会与背景灰度混淆。
3. **单像素域淘汰不变量**：`pointNum == 1` 的孤立域会被弹出并回收标号（`roadDetect.cpp:113-119`），保证 `regionSet` 内不存在噪声单点。

## 2. 核心类型层次与职责表

```mermaid
classDiagram
    class isVisit {
        +bool flag
        +int pixelValue
    }
    class connectRegionNumSet {
        +Point startPoint
        +int regionID
        +int pointNum
    }
    class roadDetect_hpp_api {
        +Binary(img)
        +fillHole(img, dst)
        +calConnectRegionNums(grayImg, validImg, regionSet, grayImgValue) int
        +findBoundaryPoint(mask, grayValue) vector_Point
        +roadRegion(img, pointSet)
    }
    roadDetect_hpp_api ..> isVisit : 扫描标记矩阵
    roadDetect_hpp_api ..> connectRegionNumSet : 域档案输出
```

| 核心符号 | 源码锚点（`路径:行号`） | 持有的关键状态 | 职责与生命周期 |
|---|---|---|---|
| `Binary` | `roadDetect.cpp:4-20` | 无（原地改写形参 `img`） | 灰度清洗：<10 归零、≥10 置 255；仅被 `fillHole` 调用 |
| `fillHole` | `roadDetect.cpp:22-37` | 临时 `tempImg/cutImg/reverseImg` | 边缘 floodFill 反推孔洞，`dst = img \| reverseImg` 输出 |
| `calConnectRegionNums` | `roadDetect.cpp:39-130` | 出参 `validImg`、`regionSet`、`grayImgValue` | DFS 8 连通扫描并写灰度标号，返回域数量 |
| `findBoundaryPoint` | `roadDetect.cpp:132-189` | 无（原地改写 `mask` 画线） | 求每域四个极值点并在掩膜上画白色四边形 |
| `roadRegion` | `roadDetect.cpp:192-305` | 局部 `dst`、`mask`、`validImg`、`regionSet` | 管线编排入口，形参按值传入 |
| `isVisit` | `roadDetect.h:11-14` | `flag`、`pixelValue` | 逐像素访问标记，由 `roadRegion:251-256` 预分配 |
| `connectRegionNumSet` | `roadDetect.h:16-20` | `startPoint`、`regionID`、`pointNum` | 连通域档案，仅 `calConnectRegionNums` 写入 |

## 3. 核心处理管线与关键阈值（Pipeline & Thresholds）

```text
roadRegion (roadDetect.cpp:192)
  ├─ [Stage 1 平滑] roadDetect.cpp:194 GaussianBlur(img,img,Size(3,3),1)
  ├─ [Stage 2 漂移] roadDetect.cpp:204 pyrMeanShiftFiltering(img,dst,15,30,1) -> 打点 :207
  ├─ [Stage 3 染色] roadDetect.cpp:222-227 逐种子点 floodFill(dst,seed,红,loDiff=2,upDiff=20)
  ├─ [Stage 4 提取] roadDetect.cpp:232-243 dst中BGR==(0,0,255) -> mask=255
  ├─ [Stage 5 修补] roadDetect.cpp:245 fillHole -> :246-247 dilate(10x10) -> :248 fillHole
  ├─ [Stage 6 编号] roadDetect.cpp:261-268 grayValue=50, calConnectRegionNums -> 打点 :268
  ├─ [Stage 7 连线] roadDetect.cpp:273-276 findBoundaryPoint(mask,grayValue) -> 打点 :276
  └─ [Stage 8 展示] roadDetect.cpp:303-304 imshow("meanshift",dst) + imshow("mask",mask)
```

| 关键常量 / 算法阈值 | 代码值 | 源码位置 | 业务/性能作用（修改影响） |
|---|---|---|---|
| 高斯核 | `3×3, sigma=1` | `roadDetect.cpp:194` | 预去噪；改大核会抹掉道路边缘细节 |
| 空间/色彩半径/金字塔层 | `15 / 30 / 1` | `roadDetect.cpp:198-200` | 漂移平滑强度；调大导致过合并、耗时上升 |
| floodFill 容差 | `loDiff=2, upDiff=20` | `roadDetect.cpp:210-215` | 颜色生长容忍度；调大区域溢出到非路面 |
| 二值化阈值 | `10` | `roadDetect.cpp:14` | `Binary` 内 <10 归零；针对灰度残影 |
| 膨胀结构元 | `MORPH_RECT 10×10` | `roadDetect.cpp:246` | 桥接道路裂缝；改小裂缝保留、改大侵入背景 |
| 标号初值/步长 | `50 / 50` | `roadDetect.cpp:261`、`roadDetect.cpp:111` | 域编号方案；见不变量 2 的 5 域上限陷阱 |
| 单像素淘汰 | `pointNum > 1` 才保留 | `roadDetect.cpp:113` | 过滤孤立噪点域 |

## 4. 逐函数实现契约与陷阱（Function Contracts）

- **`Binary`（`roadDetect.cpp:4-20`）**：行指针 `img.ptr<uchar>(i)` 扫描；`:12-13` 已是 0/255 的跳过；`:14-15` `<10` 分支写的是 `data[i]`（列 i）而非 `data[j]`——**存量 bug**：清零落在对角线像素上，`(i,j)` 本身反被 `:17` 置 255。对纯 0/255 掩膜该分支不触发，故长期未暴露（详见 [高危雷区](../operations/pitfalls-and-adr.md)）。
- **`fillHole`（`roadDetect.cpp:22-37`）**：`Binary` 清洗（`:24`）→ 四周补 2 像素黑边（`:26-28`）→ 从 `(0,0)` floodFill 标白外部（`:30`）→ 裁回原尺寸（`:31-32`）→ 反相（`:34`）→ `img | reverseImg`（`:36`）即得"原图前景 + 反相外部 = 填洞结果"。要求 `img` 四周边缘为背景，否则外部连通失败。
- **`calConnectRegionNums`（`roadDetect.cpp:39-130`）**：先全图回填 `validImg`（`:45-56`）；扫描发现未访问的非零像素即作为域种子（`:66-80`，`:69` 写标号）；DFS 用 `vector<Point> stack` 后进先出（`:82-109`），8 邻域窗口钳制在图像边界内（`:91-94`）；每完成一域 `grayImgValue += 50`（`:111`）；单像素域回滚（`:113-119`）。复杂度 O(像素数)。
- **`findBoundaryPoint`（`roadDetect.cpp:132-189`）**：对每个标号 k 求四个极值像素（`:146-175`），压入 4 个 `Point(列,行)`（`:177-180`），并在 `mask` 上画白线四边形（`:182-185`）——**副作用直接覆写标号像素**，调用后掩膜不可再用于编号。
- **`roadRegion`（`roadDetect.cpp:192-305`）**：形参按值（`:192`），main 侧 `src` 不被平滑污染；`:278-298` 为整段注释掉的历史边界连线代码（存量死代码，勿在此处改逻辑追"生效"）；函数不 return，窗口刷新依赖 main 的 `waitKey(0)`（`meanShift.cpp:51`）。

## 5. 共变耦合与扩展清单（Agent Co-Change Playbook）

- **调整分割阈值**：改 `roadDetect.cpp:198-200` / `:210-215` → 复核 [配置字典](../contracts/configuration.md) 常量表 → 用新视频帧人工核对两个窗口输出（本仓无自动测试，见 [构建与验证](../operations/dev-and-test.md)）。
- **调整标号方案**：改 `roadDetect.cpp:111` 步长必须同步改 `:136` 的 k 循环步长与 `:261` 初值，并评估 >5 域时的 uchar 截断。
- **新增处理阶段**：在 `roadRegion` 管线内插入（顺序约束：染色→提取→修补→编号→连线），并同步更新 [调用链全景](../overview/callchain-panorama.md) 与 [业务流程页](../business/road-region-segmentation.md) 的调用树。
- **修改 `roadDetect.h:25-36` 任一签名**：全仓搜索调用点——`Binary`/`fillHole` 仅仓内互调，`roadRegion` 被 `meanShift.cpp:46` 调用；OpenCV 侧契约见 [OpenCV SDK 契约](../integrations/downstream/opencv.md)。
