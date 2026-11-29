---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp, roadDetect.h, README.md, .gitignore]
symbols: [main, roadRegion]
upstream: [INDEX.md]
downstream: [operations/deployment-and-runtime.md, operations/runbook-and-observability.md]
---

# 构建启动与单测验证手册（Agent Verification Playbook）

诚实基线：本仓**无构建系统（无 CMake/Makefile/MSVC 工程）、无依赖锁定、无任何测试、无 CI**（`git ls-files` 全量核验）。下列命令均为基于源码 include 关系推导的**候选命令，未在本仓验证过**；使用前须先补齐 `stdafx.h` 与 OpenCV 环境。

## 1. 环境前置与可执行命令速查

| 动作 | 候选执行命令（未验证） | 依据（`路径:行号`） | 前置与坑 |
|---|---|---|---|
| 安装 OpenCV | 包管理器安装或源码编译（如 `brew install opencv` / vcpkg） | `roadDetect.h:3-4`、`meanShift.cpp:6-7`（include 面） | 仓内无版本锁定；代码含 OpenCV 2.x 旧常量 `CV_AA`（`roadDetect.cpp:182-185`），新版兼容但需实测 |
| 补齐预编译头 | 自建空 `stdafx.h`（内容可为 `#pragma once`） | `meanShift.cpp:4`、`roadDetect.cpp:1` | 仓内**不存在**该文件，直接编译必失败 |
| 编译（MSVC 路线） | `cl /EHsc /std:c++14 meanShift.cpp roadDetect.cpp /I<opencv-include> /link <opencv-libs>` | 同上 | `meanShift.cpp` 为 UTF-16 LE 编码，MSVC 需识别 BOM（`/source-charset` 默认可处理带 BOM UTF-16） |
| 编译（GCC/Clang 路线） | 先 `iconv -f UTF-16LE -t UTF-8 meanShift.cpp > meanShift.utf8.cpp` 再 `g++ -std=c++14 meanShift.utf8.cpp roadDetect.cpp $(pkg-config --cflags --libs opencv4)` | `file meanShift.cpp` 实测编码 | 转码后 include 名与 `stdafx` 仍需处理；本仓未验证 |
| 运行 | 直接运行产物可执行文件 | 入口 `meanShift.cpp:18` | 需要 GUI 会话（[部署运行时](deployment-and-runtime.md)）与 `E:/video/...` 素材（`meanShift.cpp:25`） |
| 全量单测 | **不存在**（`tests/` 目录不存在） | `git ls-files` 无测试文件 | — |
| Lint / 静态检查 | **未配置** | 无 `.clang-format`/配置文件 | — |

## 2. 源码模块 → 必跑回归测试映射表（Module-to-Test Map）

| 被修改的源码文件 | 必跑测试 | 现状 |
|---|---|---|
| `roadDetect.cpp` / `roadDetect.h` / `meanShift.cpp` | 无任何自动测试 | 替代验证：运行程序人工核对 `"meanshift"` 与 `"mask"` 两窗口（`roadDetect.cpp:303-304`），并观察 5 条计时行（[Runbook](runbook-and-observability.md)） |

SOP 侧的测试规范文档 `.wally/docs/unittest/unittest.md` 与 `integration_test/integration_test.md` 为外部权威页（模板态规范，非本仓已执行的测试证据）；`.wally/config.json` 中 `readiness: pending` 且 deploy/it 命令为空，IT/Deploy 阶段自动跳过属配置事实。

## 3. 测试环境隔离与验证编写规范（未来新增测试时的硬约定）

1. **输入素材隔离**：程序用绝对路径读视频（`meanShift.cpp:25`）；新增测试须以可注入路径/合成 `Mat` 替换，禁止依赖 `E:/video` 真实存在。
2. **GUI 解耦**：`imshow`/`waitKey`（`roadDetect.cpp:303-304`、`meanShift.cpp:51`）在无头环境抛异常——测试化改造应将展示与算法拆离（算法输入输出全在 [领域数据模型](../business/domain-models/index.md) 的内存 `Mat`）。
3. **提交禁令**（取自 `.gitignore` 与 AGENTS 规则）：不提交测试生成的图像/临时库/会话记录；`.wally/local/` 与 `*.bk.*` 已被 `.gitignore:4-9` 排除。
4. **验收基线**：改动后须记录本次使用的素材、种子点与两窗口截图结论（本仓无 CI 兜底，人工证据是唯一验收形态）。

## 4. 依赖与版本矩阵现状

| 依赖项 | 锁定状态 | 兼容性证据 | 风险 |
|---|---|---|---|
| OpenCV 版本 | **未锁定**（无 CMake/包管理清单） | 代码含 `CV_AA`（`roadDetect.cpp:182-185`）等 2.x 旧式常量，新版头文件兼容性未实测 | 升级需按 [OpenCV 契约](../integrations/downstream/opencv.md) 全量核对 12 个调用点 |
| C++ 标准 | 未声明（无构建配置） | 源码为 C++98 兼容写法（无 auto/lambda） | 任一 `-std` 档位均可编译候选 |
| 编译器 | 未锁定 | MSVC 路线依赖 BOM 识别（`meanShift.cpp` UTF-16）；GCC/Clang 需先转码 | 跨工具链迁移是本仓最大构建成本 |
| CI | 不存在（`.github/` 仅含 copilot-instructions.md） | `git ls-files` 核验 | 无自动回归兜底，验证义务在人 |

