---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp, roadDetect.h]
symbols: [main, roadRegion, Binary, findBoundaryPoint, calConnectRegionNums]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md, integrations/topology-and-mapping.md]
---

# 配置项、环境变量与动态开关全集

本仓**无配置文件、无命令行参数、无环境变量读取**（对三份源码全文扫描 `getenv`/`environ`/`argc` 均为 0 命中）：全部配置以字面常量内联于调用点。本页将该散落面 100% 清单化。

## 1. 配置覆盖优先级链

实际生效链只有一层：`代码硬编码字面量`（无任何覆盖机制）。解析入口：无——改动配置即改源码后重编译（[构建与验证](../operations/dev-and-test.md)）。

## 2. 环境变量全集（100% 扫描结果）

| 扫描目标 | 扫描结论 | 依据 |
|---|---|---|
| `getenv` / `environ` / 环境读取 | **0 个** | `meanShift.cpp`、`roadDetect.cpp`、`roadDetect.h:1-36` 全文无相关调用 |
| 命令行参数（`argc`/`argv`） | **0 个**（`main` 签名为无参形态 `main()`，`meanShift.cpp:18`） | — |

运行期**隐式环境依赖**（非配置项但影响行为）：GUI 窗口会话（`imshow` 需要，`roadDetect.cpp:303`）；工作目录无关（视频用绝对路径）。

## 3. 全量硬编码常量字典（Hardcoded Constants Inventory）

| 常量语义 | 代码值 | 类型 | 源码锚点（`路径:行号`） | 修改影响 |
|---|---|---|---|---|
| 输入视频路径 | `E:/video/CH15-20170515134500.avi` | `string` | `meanShift.cpp:25` | 换素材首帧；**违反"地址走配置项"工程规范的反例**（历史遗留） |
| 备选素材注释 | `CH7/CH12-20170515141500.avi`、`test.avi` | 注释 | `meanShift.cpp:20-22` | 仅文档作用，不参与运行 |
| 种子点 ×8 | `(549,383)` `(640,498)` `(646,491)` `(752,476)` `(717,272)` `(1104,435)` `(1262,536)` `(1865,799)` | `Point(列,行)` | `meanShift.cpp:34-41` | 换素材必须重标定（与分辨率强耦合） |
| 高斯核 | `3×3`，`sigma=1` | `Size/int` | `roadDetect.cpp:194` | 预去噪强度 |
| 漂移参数 | `spatialRad=15`、`colorRad=30`、`maxPyrLevel=1` | `int` | `roadDetect.cpp:198-200` | 平滑/合并强度（`pyrMeanShiftFiltering`） |
| floodFill 容差 | `lowValue=2`、`upValue=20` | `int` | `roadDetect.cpp:210-211` | 颜色生长容忍度 |
| 彩色模式开关 | `isColor=true`（编译期分支） | `bool` | `roadDetect.cpp:212` | 容差 Scalar 分量数 |
| 二值化阈值 | `10` | `int` | `roadDetect.cpp:14` | `Binary` 清洗分界 |
| 膨胀结构元 | `MORPH_RECT 10×10` | `Size` | `roadDetect.cpp:246` | 桥接裂缝宽度 |
| 标号初值 | `50` | `int` | `roadDetect.cpp:261` | 见下行步长联动 |
| 标号步长 | `50`（`grayImgValue` 递增） | `int` | `roadDetect.cpp:111` | 与 `:136` 反查循环构成隐式协议，必须成对改 |
| 极值反查循环 | `k=50` 起、步长 `50`、上限 `grayValue` | `int` | `roadDetect.cpp:136` | 决定哪些域被画四边形 |
| 边界线颜色/线宽 | `Scalar(255,255,255)`、`1`、`CV_AA` | — | `roadDetect.cpp:182-185` | 掩膜可视化样式 |
| 染红颜色 | `Scalar(0,0,255)`（BGR 红） | — | `roadDetect.cpp:225` | 与 `:238` 提取判据三通道全等耦合，必须成对改 |
| imshow 窗口名 | `"meanshift"`、`"mask"` | `string` | `roadDetect.cpp:303-304` | 仅展示标识 |

## 4. 下游服务端点与凭据安全规则

| 目标 | 地址/来源 | 凭据规则 | 未配置回退 |
|---|---|---|---|
| OpenCV SDK | 编译期链接，无端点 | 不涉及凭据 | 链接失败即编译期报错（无运行期回退） |
| 视频文件 | 绝对路径硬编码（`meanShift.cpp:25`） | 不涉及凭据 | **无回退**：文件缺失静默失败（[错误码字典 SF-01](error-codes.md)） |

## 5. 共变耦合与修改清单（Co-Change Playbook)

- **把常量提为可配置**（推荐改造方向）：新增配置读取层后，本页第 3 节表格逐项迁移并登记读取锚点；同时遵守 AGENTS 规范"不许硬编码资源地址"。
- **成对协议常量**：标号初值/步长/反查循环（`roadDetect.cpp:261`、`:111`、`:136`）与染红/提取判据（`:225`、`:238`）两组必须联动修改，单侧改动即产生 [静默失真](error-codes.md)。
- **新增常量**：先登记本页，再改调用点；OpenCV 实参语义对照 [参数映射矩阵](../integrations/topology-and-mapping.md)。
