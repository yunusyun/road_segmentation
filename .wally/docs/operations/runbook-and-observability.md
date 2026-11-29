---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp]
symbols: [main, roadRegion]
upstream: [contracts/error-codes.md]
downstream: [operations/boundary.md]
---

# 可观测性信号与故障定位决策树（Agent Runbook）

本程序唯一可观测信号面是 stdout 的 5 条计时行与 2 个 GUI 窗口的内容形态；无日志、无指标、无健康检查端点。本页给出确定性排查路径。

## 1. 诊断信号读取入口表

| 信号类别 | 接口 / 位置 | 精确字面量 | 产出锚点（`路径:行号`） | 诊断含义 |
|---|---|---|---|---|
| 总耗时 | stdout | `"Total time:"` | `meanShift.cpp:49` | 包裹 `roadRegion` 全程 |
| 漂移耗时 | stdout | `"meanshift Time : "` | `roadDetect.cpp:207` | Stage 2 金字塔漂移 |
| 染色耗时 | stdout | `"FloodFill time:"` | `roadDetect.cpp:230` | Stage 3 种子 floodFill |
| 编号耗时 | stdout | `"ConnectRegion time:"` | `roadDetect.cpp:268` | Stage 6 DFS 连通域 |
| 连线耗时 | stdout | `"Find BoundaryPoint time:"` | `roadDetect.cpp:276` | Stage 7 极值点 |
| 染色结果 | 窗口 `"meanshift"` | — | `roadDetect.cpp:303` | 红色区域覆盖形态 |
| 掩膜结果 | 窗口 `"mask"` | — | `roadDetect.cpp:304` | 标号灰度 + 白色四边形 |

> grep 提示：计时行字面量含空格/冒号差异（`"meanshift Time : "` 有三段空格），须按 [术语表](../overview/glossary.md) 原文匹配。

## 2. 症状 → 根因定位与修复决策树

### 症状 A：`程序秒退或两窗口一闪而过/内容空白`
1. 核对 `E:/video/CH15-20170515134500.avi` 是否存在（`meanShift.cpp:25`）——`VideoCapture` 失败**不报错**，空 `Mat` 传播（[SF-01](../contracts/error-codes.md)）。
2. 若素材在位，确认 `cap >> src`（`meanShift.cpp:27`）后 `src` 非空（临时加 `cout << src.empty()` 验证后移除）。
3. 检查是否在无 GUI 会话下运行（见症状 D）。

### 症状 B：`"mask"` 窗口大面积全白或前景异常膨胀`
1. `fillHole` 假定输入四周边缘为背景（`roadDetect.cpp:26-30`）；若道路前景贴边，外部白化失败反把全图当前景——检查种子点是否把区域连到图像边缘（`meanShift.cpp:33-41`）。
2. 膨胀核为 10×10（`roadDetect.cpp:246`）；调小复测（改常量见 [配置字典](../contracts/configuration.md)）。

### 症状 C：`"meanshift"` 窗口红色区域溢出到车道线/天空`
1. floodFill 容差 `upDiff=20` 过大（`roadDetect.cpp:211-215`）——收紧后复测。
2. 漂移参数 `colorRad=30` 过大导致色彩聚类过合并（`roadDetect.cpp:199`）。
3. 种子点坐标与当前素材分辨率不匹配（重标定 `meanShift.cpp:34-41`，历史素材对照 `:20-22` 注释）。

### 症状 D：`启动即崩溃，抛 cv::Exception 且无窗口`
1. 确认在桌面会话运行（SSH/无头容器不可用，`roadDetect.cpp:303-304` 需要 HighGUI）。
2. 确认 OpenCV 运行库与编译版本一致（[构建与验证](dev-and-test.md)）。

### 症状 E：`连通域四边形残缺（部分区域没画框）`
1. 域数超过 5 个触发标号截断（`roadDetect.cpp:111` 步长 50 → 第 6 域 300 截为 44），`:136` 循环反查不到——调大步长（成对改 `:111`/`:136`/`:261`）或先做区域合并。

## 3. 性能画像基线

五条计时行构成天然分段画像：正常形态下漂移（`roadDetect.cpp:207`）与连通域（`:268`）占大头；若 `FloodFill time`（`:230`）异常放大，优先查种子点是否落入大片同色区域（容差链式生长）。

## 4. 观测扩展点（如需增强信号）

| 扩展点 | 插入位置 | 注意事项 |
|---|---|---|
| 域数量与点数输出 | `calConnectRegionNums` 返回后（`roadDetect.cpp:265-268`） | `regionSet` 每项 `pointNum` 当前无人消费，打印即可低成本暴露 `SF-03` 标号截断 |
| 空帧守卫 | `cap >> src` 之后（`meanShift.cpp:27`） | 加 `src.empty()` 判断可把 `SF-01` 从静默失败转显式退出 |
| 掩膜统计 | `fillHole` 之后（`roadDetect.cpp:248`） | 输出前景占比，供调参回归对比 |
| 落盘日志 | 任意 | 当前零写入契约会被打破，须同步 [部署运行时](deployment-and-runtime.md) 磁盘契约 |

