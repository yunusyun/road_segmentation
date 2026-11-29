---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp, roadDetect.h]
symbols: [main, roadRegion, Binary, fillHole, calConnectRegionNums, findBoundaryPoint]
upstream: [INDEX.md]
downstream: [business/road-region-segmentation.md, integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

全仓仅一条主干同步链路（`WF-01`）：终端启动 → 首帧载入 → 五段分割管线 → 窗口展示。本页以精简索引 + 主干树供 Agent 快速追踪执行流（引擎声明面见 `roadDetect.h:25-36`）；逐阶段精确阈值与状态迁移见 [WF-01 专页](../business/road-region-segmentation.md)。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号（`路径:行号`） | 终点落点 | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 道路分割主链路 | 同步单线程 | `main`（`meanShift.cpp:18`） | 2 个 GUI 窗口 + 5 条 stdout 计时行 | [`business/road-region-segmentation.md`](../business/road-region-segmentation.md) |

> 无异步链路、无定时链路：全文核验无 `thread`/`queue`/`subprocess`/定时器调用。

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Trace）

### `CC-01`：道路分割主链路

```text
终端启动 -> meanShift.cpp:18 main()
  ├─ [load] meanShift.cpp:26-27 VideoCapture("E:/video/CH15-...avi") >> src
  │    └─ [失败面] 打开失败不检测 -> 空Mat传播 (SF-01)
  ├─ [seeds] meanShift.cpp:33-41 stack 8个种子点
  └─ [pipeline] meanShift.cpp:46 roadRegion(src, stack)
       ├─ [Stage 平滑] roadDetect.cpp:194 GaussianBlur(img,img,3x3,1)
       ├─ [Stage 漂移] roadDetect.cpp:204 pyrMeanShiftFiltering(img,dst,15,30,1)
       │    └─ [打点] roadDetect.cpp:207 "meanshift Time : "
       ├─ [Stage 染色] roadDetect.cpp:222-227 while(pointSet) floodFill(dst,seed,红,loDiff=2,upDiff=20)
       │    └─ [打点] roadDetect.cpp:230 "FloodFill time:"
       ├─ [Stage 提取] roadDetect.cpp:232-243 BGR==(0,0,255) -> mask=255
       ├─ [Stage 修补] roadDetect.cpp:245 fillHole -> :247 dilate(10x10) -> :248 fillHole
       │    └─ [内部调用] roadDetect.cpp:24 Binary(img)  // fillHole内唯一调用方
       ├─ [Stage 编号] roadDetect.cpp:261-265 grayValue=50, calConnectRegionNums(mask,validImg,regionSet,grayValue)
       │    └─ [打点] roadDetect.cpp:268 "ConnectRegion time:"
       ├─ [Stage 连线] roadDetect.cpp:273 findBoundaryPoint(mask,grayValue)
       │    └─ [打点] roadDetect.cpp:276 "Find BoundaryPoint time:"
       └─ [Stage 展示] roadDetect.cpp:303-304 imshow("meanshift",dst) + imshow("mask",mask)
  └─ [exit] meanShift.cpp:49 "Total time:" -> :51 waitKey(0) -> :52 return 0
```

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表（Static-Jump Bridges）

静态断链通常出现在线程投递、队列、子进程、动态分发处；本仓经全文核验**不存在任何此类桥接**：

| 桥接机制 | 核验结论 | 依据 |
|---|---|---|
| `thread` / `mutex` / `async` | 0 处 | 三份源文件全文无相关调用 |
| 队列 / 消费循环 | 0 处（`pointSet`/`stack` 为同步 LIFO 容器，非跨线程队列） | `roadDetect.cpp:222-227` |
| `subprocess` / `system` / `popen` | 0 处 | — |
| 动态分发 / 函数表 | 0 处（全部静态直调） | [模块依赖矩阵](../architecture/module-dep-matrix.md) |
| 唯一"类桥接"点 | OpenCV SDK 边界（进程内直调，无断链） | [OpenCV 契约](../integrations/downstream/opencv.md) |

> 追踪入口载荷与各阶段参数映射：[参数组装映射矩阵](../integrations/topology-and-mapping.md)；链路失败面：[错误码字典](../contracts/error-codes.md)。

## 4. 链路追踪检查单（Agent Trace Checklist）

1. 自上而下按本页 `CC-01` 树逐跳核对 `路径:行号`，遇到 OpenCV 调用切到 [OpenCV 契约](../integrations/downstream/opencv.md) 查实参语义。
2. 涉及阈值判断时，以 [WF-01 规则表](../business/road-region-segmentation.md) 的精确数值为准，不以本页树内缩写为准。
3. 追踪数据形态变化（三通道/单通道、0/255/标号）时对照 [领域数据模型](../business/domain-models/index.md) 的读写归属矩阵。
4. 任何一跳的行为与文档不符，优先回读源码字面并按 [边界声明](../operations/boundary.md) 的诚实纪律修正文档而非脑补。

