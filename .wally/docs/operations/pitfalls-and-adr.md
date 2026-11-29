---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp, roadDetect.h]
symbols: [Binary, calConnectRegionNums, findBoundaryPoint, roadRegion, main]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [contracts/error-codes.md]
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

汇总决定本仓代码形态的三个硬性设计权衡、九处高危隐式耦合与两处未挂载存量代码，Agent 动手前必读本页。

## 1. 核心架构决策与不可违背的工程约束（Key ADRs）

| 编号 | 决策主题 | 核心实现机制与源码锚点 | Agent 修改时必须遵守的硬约束 |
|---|---|---|---|
| `ADR-01` | 种子点驱动分割（半自动路线） | 8 个硬编码种子点 + floodFill 染色（`meanShift.cpp:33-41`、`roadDetect.cpp:222-227`）；`roadDetect.h:25-36` 的声明面即引擎全部能力边界；`:32` 注释"自动模块"表明曾计划自动化 | 未实现自动选点前，任何素材更换必须重标定种子；勿把种子逻辑写死进引擎（保持 main 注入） |
| `ADR-02` | 均值漂移预处理 + 容差生长两段式 | 先 `pyrMeanShiftFiltering`（`roadDetect.cpp:204`）压平色彩，再小容差 floodFill（`:210-215`） | 两阶段参数联动决定分割质量；单侧调参必须复测窗口 |
| `ADR-03` | 单帧内存态处理（无循环/无落盘） | `cap >> src` 仅取首帧（`meanShift.cpp:27`）；全链路内存 `Mat`，结果仅 `imshow`（`roadDetect.cpp:303-304`） | 改为视频流/落盘属于架构级变更，须同步 [运行时契约](deployment-and-runtime.md) 与 [数据模型](../business/domain-models/index.md) |

## 2. 修改高危雷区与隐式耦合表（Danger Zones & Hidden Couplings）

| 高危源码位置（`路径:行号`） | 涉及符号 | 隐蔽陷阱机制 | 安全修改标准动作 |
|---|---|---|---|
| `roadDetect.cpp:15` | `Binary` 内 `data[i] = 0` | 应为 `data[j]`：错把清零写到对角线像素，`(i,j)` 本身反被置 255；对 0/255 掩 inputs 不触发故潜伏 | 修复时同步验证 `fillHole` 路径（`:24` 是唯一调用方） |
| `roadDetect.cpp:111` | `grayImgValue += 50` | 标号以 `uchar` 存储：第 6 域 300 截断为 44，并与 `:136` 步长反查、`:261` 初值构成三点隐式协议 | 三处成对修改并评估域数上限（[SF-03](../contracts/error-codes.md)） |
| `roadDetect.cpp:177-180` | `findBoundaryPoint` 极值点 | 变量名 X 后缀存行号、Y 后缀存列号，与 `Point(x=列,y=行)` 惯例相反；照名字改坐标必错 | 以 [术语表辨析](../overview/glossary.md) 对照表为准 |
| `roadDetect.cpp:182-185` | `line(mask, ...)` | 直接在标号掩膜上画白线——**副作用覆写标号像素**，画后再跑 `calConnectRegionNums` 会得到错误域 | 连线必须保持在编号之后（现序 `:265` → `:273`） |
| `roadDetect.cpp:192` | `roadRegion(Mat img, vector<Point> pointSet)` | 双双按值传参：引擎内 `GaussianBlur` 改副本，`main` 的 `src` 不变——若期望原地语义会误判 | 需要回传结果时改引用/指针并联动 `meanShift.cpp:46` |
| `roadDetect.cpp:69`、`:105` | 标号写入 | `grayImgValue`（int）赋给 `uchar` 隐式截断，编译器仅告警 | 见上行 111 条目 |
| `meanShift.cpp` 文件级 | 源文件编码 | UTF-16 LE + CRLF：MSVC 依赖 BOM 识别，GCC/Clang 直接解析失败 | 跨工具链先转码（[构建手册](dev-and-test.md)） |
| `meanShift.cpp:4`、`roadDetect.cpp:1` | `#include "stdafx.h"` | 仓内不存在该头——工程级预编译头残留，脱离原工程无法编译 | 自建空 `stdafx.h` 或删除两处 include |
| `roadDetect.cpp:28-34`、`roadDetect.cpp:278-298` | 注释残片 | 头文件注释为中文、实现内有大段注释掉的边界连线历史代码（见下节） | 勿在死代码处"修复"逻辑，主链路不经过它 |

## 3. 存量死路径与历史兼容保留代码警示（Legacy / Unmounted Code Traps)

| 存量代码位置（`路径:行号`） | 符号 / 资产名 | 当前真实状态 | 当前真正生效的主入口 |
|---|---|---|---|
| `roadDetect.cpp:278-298` | 注释掉的 `boundaryPoint` 两两连线循环 | **未挂载**：整块被注释，掩膜连线实际由 `findBoundaryPoint` 内 `:182-185` 完成 | `roadDetect.cpp:273`（`findBoundaryPoint`） |
| 仓根 `img.jpg` | 图像资产 | **未挂载**：代码零引用（全仓无 `imread`/`img.jpg` 字面引用），疑似历史手工测试素材 | 无——删除不影响行为（破坏性操作前先确认归属） |
| `meanShift.cpp:32` 注释 `"自动模块"` | 种子自动选点构想 | **未实现**：种子仍为 `:33-41` 硬编码 | `meanShift.cpp:33-41` |
| `meanShift.cpp:20-22` 注释素材清单 | `CH7/CH12/test.avi` | 仅注释文档，运行不读取 | `meanShift.cpp:25`（唯一生效路径） |

## 4. 修改前置检查单（与门禁联动)

改任何 `roadDetect.*` 前按序核对：[模块依赖矩阵](../architecture/module-dep-matrix.md) 影响面 → 本页雷区表 → [配置字典成对常量](../contracts/configuration.md) → 人工窗口验证（[Runbook](runbook-and-observability.md)）；失败面语义变化同步 [错误码字典](../contracts/error-codes.md)。
