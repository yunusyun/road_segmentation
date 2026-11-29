---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp]
symbols: [main, roadRegion]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/road-region-segmentation.md, business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

本仓只有一条端到端业务流程：从视频首帧中分割出道路区域并可视化。全量归档于此（无遗漏），并建立「业务场景 ↔ 触发入口 ↔ 处理链 ↔ 数据模型」索引。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口（`路径:行号`） | 串联模块与处理链 | 变更的核心数据 | 专页路径 |
|---|---|---|---|---|---|---|
| `WF-01` | `DOM-01 道路区域分割` | 视频首帧道路区域提取与可视化 | `main`（`meanShift.cpp:18`） | `main` → `roadRegion` 管线（漂移/染色/提取/修补/编号/连线，`roadDetect.cpp:192`）→ `imshow` 展示 | 内存 `Mat` 系列（无持久化） | [`road-region-segmentation.md`](road-region-segmentation.md) |

> 诚实声明：仓内不存在第二业务流；`meanShift.cpp:20-22` 注释提及的"桥/复杂路/雨天"仅是素材清单，不构成独立流程。

## 2. 业务域 ↔ 入口 ↔ 失败面 ↔ 配置交叉速查

| 业务域 | 入向入口 | 外部依赖 | 失败面 / 错误通道 | 核心常量配置 |
|---|---|---|---|---|
| `DOM-01` | 控制台 `main`（见 [入向接口参考](../contracts/api-reference.md)） | OpenCV SDK + 本地视频文件（见 [集成总览](../integrations/index.md)） | 无错误码、无异常处理，5 类静默失败面（见 [错误码字典](../contracts/error-codes.md)） | 视频路径、种子点、漂移/容差/结构元常量（见 [配置字典](../contracts/configuration.md)） |

## 3. 流程涉及的数据模型

`WF-01` 全程操作内存数据结构：`isVisit` 访问矩阵、`connectRegionNumSet` 域档案、`src/dst/mask` 三代 `Mat` 与灰度标号序列——字段字典与读写归属见 [领域数据模型](domain-models/index.md)；逐阶段规则与状态迁移见 [WF-01 专页](road-region-segmentation.md)。

## 4. 流程验证与证据现状

| 验证维度 | 现状 | 证据与入口 |
|---|---|---|
| 自动化测试 | 仓内 0 个测试用例（无 `tests/` 目录） | [构建与验证](../operations/dev-and-test.md) 第 2 节 |
| 替代验证手段 | 运行程序人工核对 `"meanshift"`/`"mask"` 两窗口 + 5 条计时行 | [Runbook 信号表](../operations/runbook-and-observability.md) |
| 验收记录义务 | 改动流程后记录素材、种子点与窗口结论 | [构建与验证](../operations/dev-and-test.md) 第 3 节第 4 条 |

