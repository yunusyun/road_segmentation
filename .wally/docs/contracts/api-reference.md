---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.h]
symbols: [main, roadRegion]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md, business/road-region-segmentation.md]
---

# 入向接口契约全集（Inbound API / CLI Reference）

本仓**无 HTTP/REST/RPC/MCP/SDK 导出**，对外暴露的全部入向接口只有一个控制台可执行入口 `main`。完整枚举如下，零省略。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 接口协议形态 | 操作系统进程启动（无命令行参数解析，`argc/argv` 未使用） | `meanShift.cpp:18` |
| 认证与鉴权 | 无（本地离线程序） | — |
| 响应包络 | 无结构化响应：stdout 计时行（5 条字面量）+ 2 个 GUI 窗口 + 退出码恒 0 | `meanShift.cpp:49-52`、`roadDetect.cpp:303-304` |
| 参数化能力 | **零**：输入全部硬编码（见 [配置字典](configuration.md)） | `meanShift.cpp:25`、`:33-41` |

## 2. 全量入向接口路由总表（Master Inbound Inventory)

| 分组 | 协议 / 方法 | 精确入口 | 鉴权级别 | 执行模式 | Handler 符号与源码锚点 | 下游调用链落点 |
|---|---|---|---|---|---|---|
| 控制台 | 进程启动 | 可执行文件运行（无参数） | 无 | 同步阻塞（`waitKey(0)` 挂起至按键） | `main`（`meanShift.cpp:18-53`） | `roadRegion`（`roadDetect.cpp:192`）→ OpenCV（[契约](../integrations/downstream/opencv.md)） |

## 3. 逐接口入参/出参精确契约（Endpoint Schemas）

### `[console] 运行可执行文件` — 视频首帧道路分割

- **入口与编排链**：`meanShift.cpp:18`（`main`）→ `meanShift.cpp:46` 调 `roadRegion`（声明于 `roadDetect.h:36`）（关联流程：[WF-01](../business/road-region-segmentation.md)）。
- **入参字典**（全部为编译期常量，非运行期输入）：

| 位置 | 字段名 | 类型 | 必填 | 值 / 约束 | 含义与去向 |
|---|---|---|---|---|---|
| 常量 | `fvideo` | `string` | 固定 | `"E:/video/CH15-20170515134500.avi"` | 传给 `VideoCapture`（`meanShift.cpp:26`） |
| 常量 | `stack[0..7]` | `vector<Point>` | 固定 | 8 组 `(列,行)` 坐标，见 [配置字典](configuration.md) 全表 | LIFO 传给 `roadRegion` 作 floodFill 种子 |
| 环境 | GUI 会话 | — | 运行期必须 | 需要窗口系统支撑 `imshow` | 无 GUI 抛未捕获异常 |

- **出参结构**：无返回值；副作用 = 窗口 `"meanshift"`（漂移染色图）、窗口 `"mask"`（标号掩膜，`roadDetect.cpp:303-304`）、stdout 5 条计时行（`meanShift.cpp:49`、`roadDetect.cpp:207/230/268/276`）、退出码 `0`（`meanShift.cpp:52`）。
- **错误分支**：**零显式错误处理**——所有失败均以静默失真或未捕获异常终止进程呈现（全表见 [错误码字典](error-codes.md)）。

## 4. 与 SOP API 文档的关系

`.wally/docs/apis/index.md` 与 `apis/_template.md` 为 wally-init 安装的 SOP 外部权威页（模板态，登记 API 契约的规范化格式），本页不复制其正文；本仓真实存在的接口只有上表 1 个，SOP 页中的占位表不构成本仓接口证据（[边界声明](../operations/boundary.md)）。
