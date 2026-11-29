---
kind: component
scope: meanshift-cli-entry
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.h]
symbols: [main, VideoCapture, waitKey, roadRegion]
upstream: [contracts/api-reference.md]
downstream: [architecture/road-segmentation-engine.md, integrations/downstream/opencv.md, operations/deployment-and-runtime.md]
---

# `meanShift`（控制台入口 / CLI 触发组件）

唯一的可执行入口：从硬编码路径读入视频首帧，注入 8 个硬编码种子点驱动分割引擎，最终以两个 GUI 窗口和 stdout 计时行呈现结果。属 `UI & CLI` 多态组件（无 HTTP/无参数解析/无交互循环）。

## 1. 入口契约与执行形态

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 入口符号 | `int main()` | `meanShift.cpp:18` |
| 输入源 | 硬编码字符串 `E:/video/CH15-20170515134500.avi`（仅取首帧 `cap >> src`） | `meanShift.cpp:25-27` |
| 备选素材注释 | 桥面 `CH15-...`；复杂路 `CH7/CH12-20170515141500.avi`；雨天 `test.avi` | `meanShift.cpp:20-22` |
| 种子点注入 | 8 个 `Point` 依次 `push_back`，`roadRegion` 侧 LIFO 出栈 | `meanShift.cpp:33-41` |
| 核心调用 | `roadRegion(src, stack)`（引擎见 [分割引擎](road-segmentation-engine.md)） | `meanShift.cpp:46` |
| 输出形态 | stdout 计时行 + `imshow` 两窗口，阻塞于 `waitKey(0)` | `meanShift.cpp:49-51` |
| 退出码 | 恒 `return 0`（任何失败无错误通道，见 [错误码字典](../contracts/error-codes.md)） | `meanShift.cpp:52` |

## 2. 传递给引擎的输入载荷

```text
main (meanShift.cpp:18)
  ├─ [load] meanShift.cpp:26 VideoCapture cap("E:/video/CH15-20170515134500.avi")
  │    └─ [unchecked] 打开失败不检测 -> :27 cap >> src 得到空 Mat 继续下发
  ├─ [seeds] meanShift.cpp:33-41 stack = [(549,383),(640,498),(646,491),(752,476),
  │                                        (717,272),(1104,435),(1262,536),(1865,799)]
  └─ [dispatch] meanShift.cpp:46 roadRegion(src, stack)  // Mat 与 vector 均按值拷贝
```

种子点为 `(x=列, y=行)` 坐标，隐含假设"落在路面像素上"；坐标与视频分辨率强耦合（1865 列暗示宽 ≥1866 的图像），换素材必须重标定（[参数映射](../integrations/topology-and-mapping.md)）。

## 3. 输出与计时观测点

| 输出信号 | 精确字面量 | 产出锚点 | 说明 |
|---|---|---|---|
| 总耗时 | `"Total time:"` | `meanShift.cpp:49` | 包裹 `roadRegion` 全程 |
| 引擎分段耗时 | `"meanshift Time : "` 等 4 行 | `roadDetect.cpp:207`、`:230`、`:268`、`:276` | 引擎内部打点，排障入口见 [Runbook](../operations/runbook-and-observability.md) |
| GUI 窗口 | `"meanshift"`、`"mask"` | `roadDetect.cpp:303-304` | 窗口创建依赖 `waitKey`（`meanShift.cpp:51`）事件循环 |
| 临时工作素材 | `img.jpg`（仓内跟踪、代码零引用） | `git ls-files` 可见 | 历史遗留资产，非本入口消费 |

## 4. 编译与文件级陷阱（Build & File Traps）

- **编码陷阱**：`meanShift.cpp` 是 **UTF-16 LE + CRLF**（BOM 开头，`file` 验证）。MSVC 可识别带 BOM 的 UTF-16 源文件；GCC/Clang 默认按 UTF-8 解析会直接报错，跨工具链编译前需转码（[部署与运行时](../operations/deployment-and-runtime.md)）。
- **缺失头陷阱**：`meanShift.cpp:4` 与 `roadDetect.cpp:1` 均包含 `"stdafx.h"`，但本仓**不存在** `stdafx.h`（MSVC 预编译头，需工程生成或手工补空文件）。
- **命名陷阱**：入口文件名 `meanShift.cpp` 与 `roadRegion` 内的 `pyrMeanShiftFiltering`（`roadDetect.cpp:204`）语义重叠，但文件本身不含任何 MeanShift 实现，仅为入口。
- **单帧语义**：`cap >> src` 只读一帧（`meanShift.cpp:27`），无循环——文件名叫视频处理，实为单帧处理程序。

## 5. 共变耦合与扩展清单（Agent Co-Change Playbook）

- **更换测试素材**：改 `meanShift.cpp:25` 路径 → 重标定 `:33-41` 种子点坐标 → 同步更新 `:20-22` 注释素材清单与 [配置字典](../contracts/configuration.md)。
- **改为命令行参数化**：改 `main` 签名读 `argv` → 需处理 `VideoCapture` 失败分支（当前零校验）→ 更新 [入向接口参考](../contracts/api-reference.md) 的入参契约表。
- **改为全视频循环**：在 `:46` 外套帧循环需评估 `roadRegion` 的 `imshow` 窗口复用与 `waitKey` 节流，并联动 [Runbook 观测信号](../operations/runbook-and-observability.md)。
- **移动/重命名本文件**：唯一外部依赖是 `roadDetect.h`（引擎声明面 `roadDetect.h:25-36`，经 `meanShift.cpp:5` 引入）与 `"stdafx.h"`（`meanShift.cpp:4`）；调用它的只有构建系统（仓内无引用方）。
