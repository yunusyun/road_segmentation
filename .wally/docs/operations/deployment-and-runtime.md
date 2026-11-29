---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp]
symbols: [main, roadRegion, imshow, waitKey, VideoCapture]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md]
---

# 部署产物、进程拓扑与运行时资源契约

本仓产物是单个桌面控制台可执行文件（需 GUI 会话），运行期**只读不写**（零磁盘写入、零网络、零子进程），属最简部署形态：拷贝可执行文件 + 准备输入素材即可运行。

## 1. 构建资产清单

| 构建文件（`路径`） | 构建产物 | 关键约束 |
|---|---|---|
| （不存在）CMake/Makefile/MSVC 工程 | 无官方构建产物定义 | 构建需手工命令，见 [构建与验证](dev-and-test.md) |
| `meanShift.cpp` + `roadDetect.cpp` + `roadDetect.h` | 单可执行文件（候选编译方案） | 依赖 OpenCV 链接与缺失的 `stdafx.h`（`meanShift.cpp:4`） |

## 2. 运行期资源与磁盘目录契约（Resource Contract）

> Agent 编写涉及 IO 的逻辑前必须对齐：当前程序**没有任何运行期写入**。

```text
运行期资源面（全部只读）：
├── E:/video/CH15-20170515134500.avi   # 硬编码输入素材（meanShift.cpp:25），须运行前就位
├── GUI 窗口会话                        # imshow 需要的显示环境（roadDetect.cpp:303-304）
└── （无其他）                          # 无配置文件读取、无日志落盘、无临时文件、无输出图像写出
```

| 资源项 | 方向 | 读取/写入锚点 | 缺失后果 |
|---|---|---|---|
| 视频文件 | 只读（仅首帧） | `meanShift.cpp:26-27` | 静默空帧（[SF-01](../contracts/error-codes.md)） |
| 窗口系统 | 双向（创建窗口 + `waitKey` 事件） | `roadDetect.cpp:303-304`、`meanShift.cpp:51` | 未捕获 `cv::Exception` 崩溃 |
| stdout | 只写（5 条计时行） | `meanShift.cpp:49`、`roadDetect.cpp:207` 等 | 无（总是可用） |
| 磁盘/网络/子进程 | **无** | `git ls-files` 与全文核验无 `Popen/system/socket` 类调用 | — |

## 3. 进程、子进程与外部边界

| 边界类型 | 方向与形态 | 调用模块（`路径:行号`） | 约束 |
|---|---|---|---|
| 进程模型 | 单进程单线程，同步顺序执行 | `main`（`meanShift.cpp:18`）全程无 `thread`/`fork` | 无并发面 |
| 进程生命周期 | 启动 → 处理 → `waitKey(0)` 阻塞 → 按任意键退出 | `meanShift.cpp:51-52` | 无优雅停机逻辑；强杀无副作用（内存态丢失即"回滚"） |
| 本地子进程 | **零**（无 `system`/`popen`/`exec`） | — | — |
| 出向网络 | **零**（无 socket/HTTP） | — | 离线程序，无防火墙面 |
| GUI 边界 | 本进程 → 窗口管理器（`HighGUI`） | `roadDetect.cpp:303-304`、`meanShift.cpp:51` | 无 SSH/无头环境不可运行（[Runbook 症状 D](runbook-and-observability.md)） |

## 4. 部署检查单（人工 Runbook 化）

1. 确认目标机有 GUI 会话与 OpenCV 运行库；
2. 将素材置于 `E:/video/CH15-20170515134500.avi`（或改 `meanShift.cpp:25` 重编译，见 [配置字典](../contracts/configuration.md)）；
3. 运行可执行文件，按 [Runbook](runbook-and-observability.md) 核对 5 条计时行与两个窗口；
4. 退出即完成，无需清理（零写入保证）。
