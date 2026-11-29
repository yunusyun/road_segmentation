---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: [README.md, meanShift.cpp, roadDetect.cpp, roadDetect.h]
symbols: [main, roadRegion]
upstream: [INDEX.md]
downstream: []
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

界定本套 `.wally/docs/` 已核验的源码快照、仓外黑盒与静态分析局限，防止 Agent 脑补仓外实现或把弱命中当字面证据。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`chore/wally-init-20261129-c4346` @ `3be7f3c68611ea39c5eabbb93d058e9182b40ab3`
- **生成模式与覆盖目录**：`full` · 已完整扫描并建档的源码面：`meanShift.cpp`、`roadDetect.cpp`、`roadDetect.h`（全部三个源码文件逐行阅读）；`README.md`、`.gitignore`、`AGENTS.md` 与 `.wally/` 配置面作为规则与资产一并核验
- **生成物可信度声明**：除 `origin: human` / `status: verified` 人工页外（本仓当前 0 篇），全部自动生成页为 `status: draft`；Agent 改核心逻辑前必须按页内 `路径:行号` 回读源码字面核验

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes)

| 外部黑盒目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| OpenCV 库内部实现 | `roadDetect.h:3-4`、`meanShift.cpp:6-7`（include 边界） | 12 个调用点的实参、原地/出参语义、失败抛异常形态（[契约页](../integrations/downstream/opencv.md)） | 算法内部精度、多线程行为、具体版本 ABI |
| 输入视频内容 | `meanShift.cpp:25-27` | 仅"取首帧"这一读取行为 | 素材真实分辨率/内容（种子点标定依赖它，仓内不可见） |
| `stdafx.h` 预编译头 | `meanShift.cpp:4`、`roadDetect.cpp:1` | include 字面存在 | 原工程中该头的历史内容（仓内缺失，编译断点） |
| GUI 窗口系统 | `roadDetect.cpp:303-304`、`meanShift.cpp:51` | 窗口创建与事件等待调用 | 目标机窗口管理器行为（无头环境失败） |

## 3. 动态分发与运行期注入边界

| 动态机制位置 | 机制说明 | Agent 注意事项 |
|---|---|---|
| 无 | 本仓无反射、无动态加载、无运行期配置注入（全部编译期字面量，见 [配置字典](../contracts/configuration.md)） | 行为 100% 由源码字面量决定，无环境漂移面 |

## 4. 静态分析局限与诚实声明

- 本轮生成基于逐行 `Read` 全文（3 个源文件共约 400 行）+ `git ls-files` 全量对账，**未使用代码图谱工具**（仓内无索引）；`callers` 结论来自全文人工追踪，本仓调用图极小（7 条边）故可信。
- `meanShift.cpp` 为 UTF-16 LE 编码，文本工具直读会失败——本套文档中该文件的行号基于 BOM 后逐行计数，与 MSVC 视角一致。
- 未验证事项：OpenCV 实际版本兼容性、候选编译命令（仓内无构建配置与 CI，[构建手册](dev-and-test.md) 中命令标注为未验证）。
- SOP 外部权威页（`apis/`、`sqls/`、`unittest/`、`integration_test/`、`devops/`）为 wally-init 安装的通用规范模板，其占位表不代表本仓事实，本套 codewiki 页未复制其正文，仅经 [INDEX](../INDEX.md) 链接引用。
