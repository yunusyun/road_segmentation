# road_segmentation · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:起-止行号`（`符号名`）、参数结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。注意 `meanShift.cpp` 为 UTF-16 LE 编码，文本工具直读会失败。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，重跑知识库严禁覆盖（当前 0 篇）。基准提交：`chore/wally-init-20261129-c4346` @ `3be7f3c`。

本仓为 C++/OpenCV 单进程控制台程序：从硬编码视频路径取首帧，以 8 个种子点经均值漂移+floodFill+形态学+连通域分析提取道路区域，输出两个 GUI 窗口与 stdout 计时行；无网络、无持久化、无测试、无 CI。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **调整分割阈值 / 改善分割质量**（高频调参需求） | [WF-01 业务流程](business/road-region-segmentation.md) → [分割引擎组件](architecture/road-segmentation-engine.md) → [配置字典](contracts/configuration.md) |
| **更换视频素材 / 重标定种子点** | [CLI 入口组件](architecture/meanshift-cli-entry.md) → [配置字典](contracts/configuration.md) → [参数组装映射](integrations/topology-and-mapping.md) |
| **修改/升级 OpenCV 调用面** | [OpenCV SDK 契约](integrations/downstream/opencv.md) → [模块依赖矩阵](architecture/module-dep-matrix.md) → [构建与验证](operations/dev-and-test.md) |
| **改数据结构（isVisit / connectRegionNumSet / Mat 语义）** | [领域数据模型](business/domain-models/index.md) → [分割引擎组件](architecture/road-segmentation-engine.md) → [WF-01 业务流程](business/road-region-segmentation.md) |
| **定位无窗口 / 空帧 / 崩溃 / 掩膜异常** | [排障 Runbook](operations/runbook-and-observability.md) → [错误码字典](contracts/error-codes.md) → [部署与运行时](operations/deployment-and-runtime.md) |
| **跨模块重构 / 评估影响面 / 改函数签名** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与 ADR](operations/pitfalls-and-adr.md) → [构建与验证](operations/dev-and-test.md) |
| **编译失败 / 搭建构建链** | [构建与验证](operations/dev-and-test.md) → [CLI 入口组件](architecture/meanshift-cli-entry.md) → [部署与运行时](operations/deployment-and-runtime.md) |

---

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `meanShift.cpp` | `UI & CLI`（UTF-16 入口） | [`architecture/meanshift-cli-entry.md`](architecture/meanshift-cli-entry.md) | [`contracts/api-reference.md`](contracts/api-reference.md)、[`contracts/configuration.md`](contracts/configuration.md) |
| `roadDetect.cpp` | `Core Engine`（分割管线实现） | [`architecture/road-segmentation-engine.md`](architecture/road-segmentation-engine.md) | [`business/road-region-segmentation.md`](business/road-region-segmentation.md)、[`contracts/configuration.md`](contracts/configuration.md) |
| `roadDetect.h` | `Core Engine`（结构体与声明） | [`architecture/road-segmentation-engine.md`](architecture/road-segmentation-engine.md) | [`business/domain-models/index.md`](business/domain-models/index.md)、[`overview/glossary.md`](overview/glossary.md) |
| `img.jpg` | 未挂载历史资产 | [`operations/pitfalls-and-adr.md`](operations/pitfalls-and-adr.md)（死路径表） | [`operations/boundary.md`](operations/boundary.md) |
| `README.md` / `AGENTS.md` | 规则与协作入口 | [`operations/boundary.md`](operations/boundary.md) | SOP 规则（见第 4 节外部页） |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型（Archetype） | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `meanshift-cli` | `UI & CLI` | `meanShift.cpp` | `main`（`meanShift.cpp:18`） | 开发者终端 | `road-detect-engine`、OpenCV | [查看](architecture/meanshift-cli-entry.md) |
| `road-detect-engine` | `Core Engine` | `roadDetect.cpp`、`roadDetect.h` | `roadRegion`（`roadDetect.cpp:192`） | `meanshift-cli` | OpenCV SDK | [查看](architecture/road-segmentation-engine.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **组件与依赖**：[组件技术架构总表](architecture/index.md) · [模块依赖矩阵](architecture/module-dep-matrix.md) · [上下游集成总览](integrations/index.md)（结论：无网络下游，唯一外部依赖为 OpenCV SDK） · [参数组装映射](integrations/topology-and-mapping.md) · [OpenCV SDK 契约](integrations/downstream/opencv.md)
- **业务与数据**：[业务流程总表](business/index.md)（仅 `WF-01`） · [WF-01 道路区域分割](business/road-region-segmentation.md) · [领域数据模型](business/domain-models/index.md)
- **入向契约**：[入向接口参考](contracts/api-reference.md)（仅控制台入口 1 个） · [错误码字典](contracts/error-codes.md)（0 错误码 + 6 静默失败面） · [配置字典](contracts/configuration.md)（0 环境变量 + 全量硬编码常量）
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与 ADR](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)
- **SOP 外部权威页**（wally-init 安装的通用规范模板，非本仓事实证据，codewiki 不复制不改写）：[API 文档规范](apis/index.md) · [数据库文档规范](sqls/README.md) · [单测规范](unittest/unittest.md) · [集成测试规范](integration_test/integration_test.md) · [开发环境规范](devops/env.md) · [测试环境部署规范](devops/test-env-deploy.md)
