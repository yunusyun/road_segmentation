---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp, roadDetect.h]
symbols: [main, roadRegion, Binary, fillHole, calConnectRegionNums, findBoundaryPoint]
upstream: [architecture/index.md]
downstream: [operations/pitfalls-and-adr.md, integrations/downstream/opencv.md]
---

# 仓内模块依赖矩阵与影响面图谱

三个源码文件构成"入口 → 引擎 → 头文件"的线性依赖链，无循环依赖；唯一的外部依赖是 OpenCV SDK（进程内链接）。本页供 Agent 评估改动波及半径。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    CLI["meanShift.cpp (CLI入口)"] --> ENG["roadDetect.cpp (分割引擎)"]
    ENG --> HDR["roadDetect.h (结构体与声明)"]
    CLI --> HDR2["roadDetect.h (结构体与声明)"]
    ENG --> OCV["OpenCV SDK (进程内链接)"]
    CLI --> OCV2["OpenCV SDK (进程内链接)"]
```

## 2. 模块×模块真实调用边明细

| 调用方模块（Caller） | 被调方模块（Callee） | 耦合介质（Include 调用 / 同步函数调用） | 契约符号 | 证据锚点（`路径:行号`） |
|---|---|---|---|---|
| `meanShift.cpp` | `roadDetect.cpp` | 同步函数调用（经头文件声明） | `roadRegion(img, pointSet)` | `meanShift.cpp:46` → `roadDetect.h:36` → `roadDetect.cpp:192` |
| `meanShift.cpp` | `roadDetect.h` | `#include` | `roadRegion` 声明 | `meanShift.cpp:5` |
| `roadDetect.cpp` | `roadDetect.h` | `#include` | 全部 5 个函数声明与 2 个结构体 | `roadDetect.cpp:2` |
| `roadDetect.cpp`（`fillHole`） | `roadDetect.cpp`（`Binary`） | 同文件内部直调 | `Binary(img)` | `roadDetect.cpp:24` → `roadDetect.cpp:4` |
| `roadDetect.cpp`（`roadRegion`） | `roadDetect.cpp`（`fillHole`/`calConnectRegionNums`/`findBoundaryPoint`） | 同文件内部直调 | 三个管线阶段调用 | `roadDetect.cpp:245`、`:248`、`:265`、`:273` |
| `roadDetect.cpp`（`findBoundaryPoint`） | OpenCV `line` | SDK 调用 | 4 条边界线 | `roadDetect.cpp:182-185` |
| `meanShift.cpp` | OpenCV `VideoCapture`/`waitKey` | SDK 调用 | 帧载入与事件循环 | `meanShift.cpp:26-27`、`:51` |

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

- **高扇入核心底座（High Fan-In）**：
  1. `roadDetect.h`（被 2 个编译单元包含）：改 `roadDetect.h:25-36` 任一签名 → 必须同步改 `roadDetect.cpp` 定义与 `meanShift.cpp:46` 调用点，并重编译两文件。
  2. OpenCV API 面（被两文件调用，约 12 个函数调用点，清单见 [OpenCV 契约](../integrations/downstream/opencv.md)）：升级 OpenCV 版本需全量核对 `CV_AA`（`roadDetect.cpp:182-185`）等旧式常量。
- **内部互调敏感点**：`Binary` 仅被 `fillHole` 调用（`roadDetect.cpp:24`），修改其阈值（`:14`）只影响孔洞填充清洗环节；`calConnectRegionNums` 的标号方案（`:111`）与 `findBoundaryPoint` 的反查循环（`:136`）互为隐式协议，单侧修改即断。
- **循环依赖与延迟导入记录**：C++ 无运行时 import；本仓**未发现循环依赖或延迟绑定**。
- **内嵌子仓 / 跨进程边界约定**：无 `vendor/`/子进程边界；OpenCV 为编译期链接的第三方库，源码不在仓内（[边界声明](../operations/boundary.md)）。

## 4. 跨仓依赖矩阵（`repo_deps`）

单仓工作区，无跨仓依赖边；外部 SDK 依赖见 [集成总览](../integrations/index.md)。

| 源仓 | 目标仓 | 依赖类型 | 契约接口 | 证据锚点 |
|---|---|---|---|---|
| 本仓（单仓） | OpenCV（第三方库，非仓） | `sdk` | `pyrMeanShiftFiltering`、`floodFill`、`dilate` 等 | `roadDetect.cpp:3-4`（include 证据） |

- **跨仓环检测结论**：单仓模式，无跨仓边，无环。
