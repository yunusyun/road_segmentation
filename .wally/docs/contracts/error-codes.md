---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp, roadDetect.h]
symbols: [main, roadRegion, Binary, calConnectRegionNums]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md, operations/pitfalls-and-adr.md]
---

# 错误码、异常传播与降级标识字典

诚实结论：本仓**零自定义错误码、零自定义异常、零 try/catch、零错误返回值**（对 `meanShift.cpp`、`roadDetect.cpp`、`roadDetect.h:1-36` 全文核验，无 `throw`/`catch`/errno 分支）。本页登记的是真实存在的**隐式失败面**与其静默传播路径，供排障反查。

## 1. 异常捕获与协议状态映射规则

| 边界位置（`路径:行号`） | 内部异常类型 | 对外表现 | 是否阻断执行 |
|---|---|---|---|
| `meanShift.cpp:26-27`（视频载入） | 无异常（`VideoCapture` 失败为静默无效态） | 空 `Mat` 向下游传播，后续阶段结果异常或崩溃 | 不阻断（最危险路径） |
| `roadDetect.cpp:204` 等全部 OpenCV 调用 | `cv::Exception`（未捕获） | 进程终止 + 未处理异常栈 | 进程级崩溃 |
| `roadDetect.cpp:303-304`（imshow） | `cv::Exception`（无 GUI 环境） | 进程终止 | 进程级崩溃 |
| `meanShift.cpp:52` | — | 退出码恒 `0`，调用方无法感知失败 | — |

## 2. 隐式失败面全表（Silent Failure Surface）

| 失败面编号 | 精确触发条件 | 源码位置（`路径:行号`） | 外部可见症状 | 排障入口 |
|---|---|---|---|---|
| `SF-01` | 视频路径不存在/解码失败 | `meanShift.cpp:25-27` | 窗口内容空白或直接崩溃；无任何报错 | [Runbook 症状 A](../operations/runbook-and-observability.md) |
| `SF-02` | 种子点坐标越界或落在非路面 | `meanShift.cpp:33-41` → `roadDetect.cpp:225` | `floodFill` 抛异常，或分割区域错乱 | [Runbook 症状 C](../operations/runbook-and-observability.md) |
| `SF-03` | 连通域超过 5 个，标号 300 截断为 44 | `roadDetect.cpp:111`（`+50` 步长） | 第 6+ 域不被连线（`:136` 的 k 循环上限 250），掩膜出现 44 灰度杂域 | [雷区页陷阱表](../operations/pitfalls-and-adr.md) |
| `SF-04` | `Binary` 错位写 `data[i]`（应为 `data[j]`） | `roadDetect.cpp:15` | 清洗结果对角线错置；对 0/255 掩膜不触发，属潜伏 bug | [引擎页逐函数契约](../architecture/road-segmentation-engine.md) |
| `SF-05` | `fillHole` 输入边缘含前景 | `roadDetect.cpp:26-30` | 边缘前景被当"外部"白化反补，掩膜整体翻白 | [Runbook 症状 B](../operations/runbook-and-observability.md) |
| `SF-06` | 无 GUI 会话运行 | `roadDetect.cpp:303-304` | `cv::Exception` 未捕获，进程终止 | [部署运行时](../operations/deployment-and-runtime.md) |

## 3. 下游错误码翻译矩阵（Downstream Error Translation）

| 依赖方 | 原始失败信号 | 本仓拦截位置 | 翻译结果 |
|---|---|---|---|
| OpenCV SDK | `cv::Exception`（空图、越界种子、无 GUI） | **无拦截**（全调用点未捕获） | 进程崩溃，无错误码产出 |
| OpenCV `VideoCapture` | 无效句柄（不抛异常） | **无拦截**（`meanShift.cpp:27`） | 空 `Mat` 静默传播（`SF-01`） |

## 4. 后台异步任务失败与降级标识表

不适用：本仓无后台任务、无异步队列、无降级标识字面量（`degraded` 等字符串在源码中不存在，已 grep 核验为 0 命中）。全部 5 条 stdout 输出均为正常路径计时打点，字面量清单见 [Runbook 观测信号表](../operations/runbook-and-observability.md)。
