---
kind: workflow
scope: WF-01-road-region-segmentation
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp, roadDetect.h]
symbols: [main, roadRegion, Binary, fillHole, calConnectRegionNums, findBoundaryPoint]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/index.md, integrations/downstream/opencv.md]
---

# `WF-01 · 视频首帧道路区域提取与可视化`

开发者于终端启动程序后，同步单线程完成首帧载入、道路染色、掩膜修补、连通域编号与边界连线，最终以两个 GUI 窗口呈现；全程纯内存、无落盘、无返回值。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: 开发者终端启动 -> meanShift.cpp:18 main()
  ├─ [Step 1 载入] meanShift.cpp:26-27 VideoCapture("E:/video/CH15-20170515134500.avi") >> src
  │    └─ [未检测失败] 打不开视频 -> 空 Mat 继续执行（静默失败面）
  ├─ [Step 2 种子注入] meanShift.cpp:33-41 stack = 8个硬编码Point
  ├─ [Step 3 管线执行] meanShift.cpp:46 roadRegion(src, stack)
  │    ├─ [3.1 平滑] roadDetect.cpp:194 GaussianBlur(img,img,3x3,1)
  │    ├─ [3.2 漂移] roadDetect.cpp:204 pyrMeanShiftFiltering(img,dst,15,30,1)
  │    ├─ [3.3 染色] roadDetect.cpp:222-227 while(pointSet) floodFill(dst,seed,红,2,20)
  │    ├─ [3.4 提取] roadDetect.cpp:232-243 BGR==(0,0,255) -> mask=255
  │    ├─ [3.5 修补] roadDetect.cpp:245-248 fillHole -> dilate(10x10) -> fillHole
  │    ├─ [3.6 编号] roadDetect.cpp:261-265 grayValue=50, calConnectRegionNums(mask,...)
  │    ├─ [3.7 连线] roadDetect.cpp:273 findBoundaryPoint(mask,grayValue)
  │    └─ [3.8 展示] roadDetect.cpp:303-304 imshow("meanshift") + imshow("mask")
  └─ [Step 4 阻塞] meanShift.cpp:49 输出Total time -> :51 waitKey(0) -> :52 return 0
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

> Agent 必读精度：以下数值与布尔条件逐行取自源码 `if/else` 与常量定义。

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 阈值常量 | 命中分支行为 | 数据副作用 |
|---|---|---|---|---|
| 载入 | `main`（`meanShift.cpp:26-27`） | 无任何条件判断 | 失败与成功同路径 | `src` 可能为空 |
| 清洗 | `Binary`（`roadDetect.cpp:12-17`） | `==0 \|\| ==255` 跳过；`<10` 归零；其余置 255 | 三分支 | 错位写 `data[i]`（存量 bug，`roadDetect.cpp:15`） |
| 染色 | `roadRegion`（`roadDetect.cpp:222-227`） | `while (pointSet.size())` LIFO 出栈 | 种子耗尽退出循环 | `dst` 红色区域扩大 |
| 提取 | `roadRegion`（`roadDetect.cpp:238`） | `[0]==0 && [1]==0 && [2]==255`（BGR 全等） | 命中置 255 | 生成 `mask` |
| 编号种子 | `calConnectRegionNums`（`roadDetect.cpp:66`） | `pixelValue && !flag`（非零且未访问） | 开新域并 DFS | `mask` 灰度被改写 |
| 域淘汰 | `calConnectRegionNums`（`roadDetect.cpp:113-119`） | `eachRegionPixelNum > 1` 保留，否则弹出并 `regionID--` | 单像素域回滚 | `regionSet` 只留有效域 |
| 标号递增 | `calConnectRegionNums`（`roadDetect.cpp:111`） | 每域无条件 `+50` | — | 第 6 域起 300 截断为 44（uchar 上限） |
| 连线 | `findBoundaryPoint`（`roadDetect.cpp:136`） | `for (k=50; k<=grayValue; k+=50)` | 标号缺失则该域无四边形 | 白线覆写 `mask` 标号像素 |
| 展示 | `main`（`meanShift.cpp:51`） | `waitKey(0)` 无限等待 | 任一键退出 | 进程结束 |

## 3. 掩膜像素状态机（State Machine）

```mermaid
stateDiagram-v2
    [*] --> 背景灰0: mask初始化 Scalar(0)
    背景灰0 --> 前景255: floodFill染红命中 (232-243)
    前景255 --> 补洞255: fillHole (245)
    补洞255 --> 膨胀255: dilate 10x10 (247)
    膨胀255 --> 标号50至250: calConnectRegionNums (105)
    标号50至250 --> 白线255: findBoundaryPoint画线 (182-185)
    白线255 --> [*]: imshow展示 (304)
```

- **不可违反的业务不变量**：编号阶段（`roadDetect.cpp:265`）之前 `mask` 必须只含 0/255（否则噪声成为伪域）；标号写入后除 `findBoundaryPoint` 画线外不得再改 `mask`；状态机守卫位置即各阶段调用点，见 [引擎不变量](../architecture/road-segmentation-engine.md)。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件 | 保护/回滚动作 |
|---|---|---|
| 重复运行 | 不适用（纯内存、无落盘，进程退出即复位） | 天然幂等 |
| 并发触发 | 无锁、无共享状态跨线程 | 单线程程序，无并发面 |
| 视频缺失/空帧 | **无检测**（`meanShift.cpp:26-27`） | 空帧传导，后续 OpenCV 调用抛未捕获异常（[错误码字典](../contracts/error-codes.md)） |
| 种子点落点错误 | **无检测** | 区域误并入背景/邻域，仅能人工从窗口目视发现 |
| 标号超 5 域 | **无检测**（`roadDetect.cpp:111` 截断） | 第 6 域标号 44 且不被 `:136` 循环连线——静默失真 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改分割质量相关规则**：`roadDetect.cpp:198-215`（漂移/容差）→ 复核 `:246-247`（膨胀）→ 重跑 [WF-01 验证命令](../operations/dev-and-test.md)（本仓无自动测试，人工核对窗口）。
- **修改种子策略**（含实现 `:32` 注释构想中的"自动模块"）：改 `meanShift.cpp:33-41` → 评估与视频分辨率耦合（`:20-22` 素材清单）→ 更新 [参数映射](../integrations/topology-and-mapping.md)。
- **修改数据结构**：`isVisit`/`connectRegionNumSet`（`roadDetect.h:11-20`）→ 同步 [领域数据模型](domain-models/index.md) 字段字典与 `roadDetect.cpp:251-258` 的分配代码。
- **新增输出通道**（如落盘 imwrite）：在 `roadDetect.cpp:303-304` 前插入 → 更新 [部署运行时](../operations/deployment-and-runtime.md) 磁盘契约（当前零写入）。
