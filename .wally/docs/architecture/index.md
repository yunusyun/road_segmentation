---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp, roadDetect.h]
symbols: [main, roadRegion, calConnectRegionNums]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md, architecture/road-segmentation-engine.md, architecture/meanshift-cli-entry.md]
---

# 组件技术架构总表

本仓为单进程 C++/OpenCV 控制台程序，仅两个运行时组件：CLI 触发入口与分割核心引擎；其余跟踪文件均为规则/资产/文档类，全部归档于 Tier 3 表，保证仓库源码面 100% 纳入路由。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型（Archetype） | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `meanshift-cli` | `UI & CLI` | `meanShift.cpp` | `main`（`meanShift.cpp:18`） | 视频首帧载入、种子点注入、总计时、GUI 阻塞展示；不做任何图像处理 | 开发者终端 | `road-detect-engine` | [`meanshift-cli-entry.md`](meanshift-cli-entry.md) |
| `road-detect-engine` | `Core Engine` | `roadDetect.cpp`、`roadDetect.h` | `roadRegion`（`roadDetect.cpp:192`） | 五段分割管线、连通域编号、边界连线；不负责 IO 与展示决策（但直接调用 `imshow`） | `meanshift-cli` | OpenCV SDK | [`road-segmentation-engine.md`](road-segmentation-engine.md) |

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

| 源码/资产路径 | 核心导出 / 内容 | 调用方模块 | 具体职责说明 |
|---|---|---|---|
| `roadDetect.h` | `isVisit`（`roadDetect.h:11-14`）、`connectRegionNumSet`（`roadDetect.h:16-20`）、5 个函数声明（`roadDetect.h:25-36`） | `roadDetect.cpp:2`、`meanShift.cpp:5` | 引擎唯一公共头；结构体字典见 [领域数据模型](../business/domain-models/index.md) |
| `img.jpg` | 二进制图像资产 | 无（代码零引用） | 历史手工测试素材，未挂载于任何链路（[雷区页](../operations/pitfalls-and-adr.md)） |
| `README.md` | 单行标题 `# road_segmentation` | 无 | 无构建/运行说明 |
| `AGENTS.md`（`CLAUDE.md`、`CODEBUDDY.md` 为其符号链接） | SOP 规则与六阶段门禁 | 各 AI 客户端 | 协作规则入口，非运行时代码 |
| `.github/copilot-instructions.md`、`.cursor/rules/wally-sop.mdc`、`.windsurf/rules/wally-sop.md`、`.agent/rules/wally-sop.md` | SOP 规则镜像 | 各 IDE Agent | 规则分发，非运行时代码 |
| `.claude/`、`.codebuddy/`、`.codex/`、`.cursor/`、`.windsurf/`、`.agents/` 下的 hooks/scripts/skills | token 采集与 skill 定义 | 各 AI 客户端 | 工具链配置，非本程序代码 |
| `.gitignore` | `.wally/local/` 等排除规则 | Git | 见 [构建与验证](../operations/dev-and-test.md) 提交禁令 |

## 3. 组件间调用速查

```text
开发者终端
  └─> meanShift.cpp:18 main()
        └─> roadDetect.cpp:192 roadRegion(src, stack)   // 唯一跨组件调用边
              └─> OpenCV SDK（pyrMeanShiftFiltering / floodFill / dilate / imshow ...）
```

两组件间仅存在一条同步直调边（`meanShift.cpp:46` → `roadRegion`），无线程、队列、子进程桥接；组件级依赖明细与影响面见 [模块依赖矩阵](module-dep-matrix.md)，OpenCV 出向契约见 [集成总览](../integrations/index.md)。

## 4. 头文件边界与编译单元约定

| 编译单元 | 直接 include | 说明 |
|---|---|---|
| `meanShift.cpp` | `"stdafx.h"`（`:4`，仓内缺失）、`"roadDetect.h"`（`:5`）、OpenCV 头（`:6-7`） | 入口单元，产出可执行文件 |
| `roadDetect.cpp` | `"stdafx.h"`（`:1`，仓内缺失）、`"roadDetect.h"`（`:2`） | 引擎单元，被链接进同一可执行文件 |

约定：新增源文件必须经 `roadDetect.h` 或新头文件暴露声明，禁止在 `.cpp` 间互相 include；`stdafx.h` 属 MSVC 预编译头残留，补齐方案见 [构建与验证](../operations/dev-and-test.md) 第 1 节。

