---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp, roadDetect.h]
symbols: [main, roadRegion, pyrMeanShiftFiltering, floodFill, VideoCapture, imshow]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/opencv.md]
---

# 上下游集成与调用拓扑总览

本仓为离线单进程程序：**无任何网络 / RPC / 消息队列 / 数据库外部下游服务依赖**。全部"出向"边界都是对进程内链接的 OpenCV SDK 的函数调用，以及两个本地 IO 边界（视频文件读入、GUI 窗口输出）。本页登记这两个双向边界与唯一 SDK 依赖。

## 1. 上下游调用拓扑图（Inbound ↔ Internal ↔ Outbound）

```mermaid
graph LR
    subgraph inbound ["上游触发源"]
        DEV["开发者终端启动 exe"]
        VID["本地视频文件 (硬编码路径)"]
    end
    subgraph internal ["本仓处理层"]
        CLI["main (meanShift.cpp)"]
        ENG["roadRegion 管线 (roadDetect.cpp)"]
    end
    subgraph outbound ["出向边界"]
        OCV["OpenCV SDK (进程内链接)"]
        GUI["imshow 窗口 (GUI 输出)"]
        STDOUT["stdout 计时行"]
    end

    DEV --> CLI
    VID --> CLI
    CLI --> ENG
    ENG --> OCV
    ENG --> GUI
    CLI --> STDOUT
```

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 / 模块 | 源码路径 | 直接上游调用方（符号 + `路径:行号`） | 调用的仓内下游模块 | 调用的出向边界 | 组件架构页 |
|---|---|---|---|---|---|
| `main` 入口 | `meanShift.cpp` | 开发者终端（无仓内调用方） | `roadRegion`（`roadDetect.cpp:192`） | `VideoCapture`（`meanShift.cpp:26`）、`waitKey`（`:51`） | [`meanshift-cli-entry.md`](../architecture/meanshift-cli-entry.md) |
| `roadRegion` 管线 | `roadDetect.cpp` | `main`（`meanShift.cpp:46`） | `fillHole`（`:245`、`:248`）、`calConnectRegionNums`（`:265`）、`findBoundaryPoint`（`:273`） | `GaussianBlur`（`:194`）、`pyrMeanShiftFiltering`（`:204`）、`floodFill`（`:225`）、`dilate`（`:247`）、`line`（`:182-185`）、`imshow`（`:303-304`） | [`road-segmentation-engine.md`](../architecture/road-segmentation-engine.md) |
| `fillHole` | `roadDetect.cpp` | `roadRegion`（`:245`、`:248`） | `Binary`（`:24`） | `floodFill`（`:30`） | [`road-segmentation-engine.md`](../architecture/road-segmentation-engine.md) |

## 3. 外部依赖系统全量清单（Dependency Registry）

> 强制区分传输底座与业务封装层：本仓不存在 HTTP/RPC/MQ 传输底座，**无外部下游服务依赖**；唯一外部依赖为进程内 OpenCV SDK，另有两个本地 IO 边界。逐 API 参数契约独立成篇于 [OpenCV SDK 契约](downstream/opencv.md)。

| 依赖目标 | 承担业务职责 | 边界性质 | 本仓调用文件 | 调用点数 | 失败检测现状 | 专页 |
|---|---|---|---|---|---|---|
| OpenCV（`opencv2/opencv.hpp` + `imgproc`） | 全部图像处理算法 | 进程内 SDK（编译期链接，无网络） | `meanShift.cpp:6-7`、`roadDetect.cpp`（经 `roadDetect.h:3-4`） | 12+ | **全部未检查返回值/异常**（见 [错误码字典](../contracts/error-codes.md)） | [`downstream/opencv.md`](downstream/opencv.md) |
| 本地视频文件 `E:/video/CH15-20170515134500.avi` | 输入首帧 | 文件系统只读 | `meanShift.cpp:25-27` | 1 | **未检查** `VideoCapture` 打开结果 | [部署运行时](../operations/deployment-and-runtime.md) |
| GUI 窗口系统（`imshow`/`waitKey`） | 结果展示 | 本进程 → 窗口管理器 | `roadDetect.cpp:303-304`、`meanShift.cpp:51` | 3 | 无 GUI 环境时抛未捕获 `cv::Exception` | [部署运行时](../operations/deployment-and-runtime.md) |

## 4. 入参与出参字段映射导航

入口载荷（视频路径、种子点）→ 管线参数 → OpenCV 调用实参 → 输出窗口的字段级映射矩阵见 [参数组装与字段映射](topology-and-mapping.md)；业务流程视角的端到端链路见 [道路区域分割流程](../business/road-region-segmentation.md)。
