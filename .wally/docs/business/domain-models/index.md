---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [roadDetect.h, roadDetect.cpp, meanShift.cpp]
symbols: [isVisit, connectRegionNumSet, validImg, regionSet, mask, dst]
upstream: [business/index.md, business/road-region-segmentation.md]
downstream: [architecture/road-segmentation-engine.md]
---

# 核心领域与数据模型总览

全部领域数据为进程内存中的 C++ 结构体与 OpenCV `Mat`，**无任何持久化层**（无 DB/无文件写出）；两类结构体字典与三代图像的读写归属在本页一次锁清。

## 1. 实体与关系图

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
    class Mat_镜像图 {
        +src 原始首帧
        +dst 漂移染色图
        +mask 道路掩膜
    }
    class WF01_流程 {
        +main 载入
        +roadRegion 管线
    }
    WF01_流程 --> Mat_镜像图 : 读写
    WF01_流程 --> isVisit : validImg网格
    WF01_流程 --> connectRegionNumSet : regionSet档案
    isVisit ..> Mat_镜像图 : pixelValue镜像mask灰度
```

## 2. 精确字段字典（Exact Schema Dictionary）

> 字段名、类型、默认值 100% 取自 `roadDetect.h` 结构体定义与使用点，禁止推测。

### 2.1 `isVisit`（`roadDetect.h:11-14`）

| 字段 | 类型 | 初始值 | 写入方 | 业务约束 |
|---|---|---|---|---|
| `flag` | `bool` | `false`（`roadDetect.cpp:53`） | `calConnectRegionNums`（`:53`、`:78`、`:102`） | 访问过即 `true`，防重入 DFS |
| `pixelValue` | `int` | 镜像 `mask` 灰度（`roadDetect.cpp:52`） | `calConnectRegionNums`（`:52`） | 非零视为前景候选（`:66` 判据） |

### 2.2 `connectRegionNumSet`（`roadDetect.h:16-20`）

| 字段 | 类型 | 赋值规则 | 写入锚点 | 消费方 |
|---|---|---|---|---|
| `startPoint` | `cv::Point` | 域首个扫描像素 `(x=列, y=行)` | `roadDetect.cpp:72` | 仅存档（当前无人读取） |
| `regionID` | `int` | 从 1 自增；单像素域回滚 `regionID--` | `roadDetect.cpp:73`、`:118` | 仅存档 |
| `pointNum` | `int` | 初值 1；DFS 结束回填 `eachRegionPixelNum` | `roadDetect.cpp:74`、`:113-114` | 仅存档（淘汰判据） |

### 2.3 关键容器与三代 `Mat`

| 变量 | 类型/尺寸 | 创建锚点 | 语义 |
|---|---|---|---|
| `src` | `Mat`（BGR 三通道） | `meanShift.cpp:24-27` | 视频首帧原件（`roadRegion` 按值传参后不被修改） |
| `dst` | `Mat`（三通道） | `roadDetect.cpp:197`、`:204` | 漂移平滑图，被染红后即最终展示图 |
| `mask` | `Mat`（`CV_8UC1`，全 0 初始化） | `roadDetect.cpp:232` | 道路掩膜：0 背景 → 255 前景 → 50/100/... 标号 → 白线 |
| `validImg` | `vector<vector<isVisit>>` | `roadDetect.cpp:251-256` | 逐像素访问网格（尺寸随 `mask`） |
| `regionSet` | `vector<connectRegionNumSet>` | `roadDetect.cpp:258` | 有效连通域档案集合 |

## 3. 存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确位置 | 权威写入方（`路径:行号`） | 读取消费方（`路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| 进程内存 `src` | 栈/堆（无路径） | `cap >> src`（`meanShift.cpp:27`） | `roadRegion` 形参拷贝（`:46`→`:192`） | 单线程，无竞争 |
| 进程内存 `dst` | 同上 | `pyrMeanShiftFiltering`（`:204`）、`floodFill`（`:225`） | 掩膜提取循环（`:234-243`）、`imshow`（`:303`） | 同上 |
| 进程内存 `mask` | 同上 | 提取循环（`:240`）、`fillHole`×2（`:245`、`:248`）、`dilate`（`:247`）、标号写入（`:69`、`:105`）、`line`（`:182-185`） | `calConnectRegionNums`（`:265`）、`findBoundaryPoint`（`:273`）、`imshow`（`:304`） | 同上；**注意** `:273` 之后被白线覆写不可再编号 |
| 进程内存 `validImg`/`regionSet` | 同上 | `calConnectRegionNums`（`:52-119`） | 返回值域数（`:128`）；结构体字段当前无下游读取 | 同上 |
| 磁盘 | **零写入** | 无 | 无 | 本流程不落盘（[部署运行时](../../operations/deployment-and-runtime.md)） |

## 4. 字段增删改共变清单（Schema Change Playbook）

- **给 `isVisit`/`connectRegionNumSet` 增字段**：改 `roadDetect.h:11-20` 定义 → 补 `calConnectRegionNums` 内初始化/赋值点（`roadDetect.cpp:52-76`）→ 评估 `roadRegion` 预分配代码（`:251-258`）→ 更新本页字典。
- **改 `mask` 语义（如引入多级前景）**：复核掩膜二值不变量（[引擎不变量](../../architecture/road-segmentation-engine.md)）与 `pixelValue` 非零判据（`roadDetect.cpp:66`）→ 同步 [WF-01 状态机](../road-region-segmentation.md)。
- **把结果持久化（新增 imwrite）**：属新增存储载体，必须同步更新第 3 节矩阵与 [部署磁盘契约](../../operations/deployment-and-runtime.md)，并遵守 `.gitignore` 不提交生成图像的提交禁令（[构建与验证](../../operations/dev-and-test.md)）。
