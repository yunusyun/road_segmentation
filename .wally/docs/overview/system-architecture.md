---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp, roadDetect.h]
symbols: [main, roadRegion, calConnectRegionNums]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md, overview/callchain-panorama.md]
---

# 系统技术架构

单进程、单线程的 C++/OpenCV 控制台程序：终端触发 → CLI 入口载入视频首帧并注入种子点 → 分割引擎五段管线在内存 `Mat` 上完成道路提取 → GUI 窗口与 stdout 呈现。零持久化、零网络、零配置面。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["接入与触发层"]
        CLI["main 控制台入口 (meanShift.cpp)"]
        VID["VideoCapture 首帧载入 (meanShift.cpp:26-27)"]
    end
    subgraph engine ["核心引擎层"]
        ORCH["roadRegion 管线编排 (roadDetect.cpp:192)"]
        ALGO["fillHole / calConnectRegionNums / findBoundaryPoint"]
    end
    subgraph sdk ["SDK 与展示层"]
        OCV["OpenCV SDK (进程内链接)"]
        GUI["imshow / waitKey (GUI 输出)"]
    end

    CLI --> VID
    CLI --> ORCH
    ORCH --> ALGO
    ORCH --> OCV
    ALGO --> OCV
    ORCH --> GUI
```

| 架构层 | 包含文件 / 符号 | 核心职责 | 越界禁令（Agent 修改红线） |
|---|---|---|---|
| 接入与触发层 | `meanShift.cpp`（`main`:18、素材:25、种子:33-41） | 载入输入、注入种子、计时与阻塞展示 | 禁止在本层做图像处理；新增输入须走可配置而非继续硬编码 |
| 核心引擎层 | `roadDetect.cpp`/`roadDetect.h`（五函数 + 两结构体，`roadDetect.h:11-36`） | 平滑→漂移→染色→提取→修补→编号→连线 | 引擎不得反向依赖 main；展示调用（`:303-304`）是历史耦合点，重构时优先外移 |
| SDK 与展示层 | OpenCV（进程内链接）、GUI 窗口 | 全部算法原语与结果呈现 | OpenCV 版本升级前核对 [契约页](../integrations/downstream/opencv.md) 的旧式常量面 |

## 2. 进程启动装配与停机序列（Bootstrap Call Tree）

```text
meanShift.cpp:18 main()
  ├─ [1. input] meanShift.cpp:25-27 fvideo常量 -> VideoCapture -> cap >> src (仅首帧)
  ├─ [2. seeds] meanShift.cpp:33-41 8个硬编码Point压入stack
  ├─ [3. engine] meanShift.cpp:46 roadRegion(src, stack)   // 按值传参,src不被修改
  ├─ [4. observe] meanShift.cpp:49 输出 "Total time:" 计时行
  └─ [5. shutdown] meanShift.cpp:51-52 waitKey(0)等按键 -> return 0 (无清理钩子)
```

装配特点：无配置加载、无存储初始化、无后台线程启动；停机为按键退出，内存态随进程消亡。

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 鉴权与多租户 | 无 | 离线单用户程序，无该切面 |
| 并发、锁与线程卸载 | 无（全文无 `thread`/`mutex`） | 单线程顺序执行，无并发面 |
| 缓存与指纹失效 | 无 | 每次运行全量重算，无任何缓存层 |
| 异常到协议状态映射 | 无 `try/catch`（`meanShift.cpp`、`roadDetect.cpp` 全文核验） | 失败即未捕获异常或静默失真（全表见 [错误码字典](../contracts/error-codes.md)） |
| 可观测性 | 5 条 `clock()` 计时行（`roadDetect.cpp:207/230/268/276`、`meanShift.cpp:49`） | 分段耗时即性能画像（见 [Runbook](../operations/runbook-and-observability.md)） |
| 外部边界与降级 | OpenCV SDK + 视频文件 + GUI（[集成总览](../integrations/index.md)） | 无降级路径：任一边界失败直接崩溃或静默 |
| 配置面 | 全部硬编码常量（[配置字典](../contracts/configuration.md)） | 无环境变量、无配置文件，改参数=改源码重编译 |

> 深入路径：组件矩阵见 [组件总表](../architecture/index.md)；端到端调用树见 [调用链全景](callchain-panorama.md)；业务视角见 [业务架构全景](business-architecture.md)。

## 4. 架构演进与改造边界（已知方向）

| 演进方向 | 当前耦合点 | 改造边界与联动页 |
|---|---|---|
| 常量配置化 | 全部字面量内联（[配置字典](../contracts/configuration.md)） | 新增配置层后须同步该字典与 [CLI 组件页](../architecture/meanshift-cli-entry.md) |
| 展示与算法解耦 | `roadDetect.cpp:303-304` 引擎直调 `imshow` | 外移展示后更新 [WF-01](../business/road-region-segmentation.md) 调用树与 [OpenCV 契约](../integrations/downstream/opencv.md) 调用点清单 |
| 种子点自动化 | `meanShift.cpp:32` 注释构想未实现 | 落地时重写 [CLI 入口契约](../architecture/meanshift-cli-entry.md) 第 2 节载荷 |
| 引入构建系统与测试 | 仓内缺失（[构建与验证](../operations/dev-and-test.md)） | 建立后该页命令表从"候选"转"已验证" |

