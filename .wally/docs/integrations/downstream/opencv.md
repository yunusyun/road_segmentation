---
kind: downstream-contract
scope: opencv
status: draft
origin: generated
source_paths: [meanShift.cpp, roadDetect.cpp, roadDetect.h]
symbols: [VideoCapture, GaussianBlur, pyrMeanShiftFiltering, floodFill, dilate, imshow, waitKey, line]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: [contracts/error-codes.md, operations/deployment-and-runtime.md]
---

# 下游出向契约：OpenCV SDK（进程内图像处理库）

OpenCV 提供本仓全部图像处理能力。**边界性质声明**：OpenCV 是编译期链接的进程内第三方 SDK，不是网络下游系统——本页以"函数签名 + 实参字典 + 返回语义 + 失败行为"替代网络契约的请求/响应字典。头文件引入口为 `roadDetect.h:3-4`（`opencv2/opencv.hpp` + `opencv2/imgproc/imgproc.hpp`）与 `meanShift.cpp:6-7`；仓内无版本锁定文件（`git ls-files` 无 CMake/包管理清单），代码使用 `CV_AA`（`roadDetect.cpp:182-185`）等 OpenCV 2.x 时代旧式常量。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 引入方式 | `#include <opencv2/opencv.hpp>` 等三个头 | `roadDetect.h:3-4`、`meanShift.cpp:6-7` |
| 命名空间 | `using namespace cv;`（全局污染式引入） | `roadDetect.h:7` |
| 连接形态 | 编译期链接 SDK，运行期同进程直调 | 无网络/无序列化 |
| 成功判定 | 本仓**不检查任何返回值/异常**——失败静默或进程级崩溃 | 全部调用点（见第 4 节） |
| 版本兼容面 | 未锁定；`CV_AA` 已废弃别名、`clock()` 计时依赖 `<time.h>` | `roadDetect.cpp:182-185`、`meanShift.cpp:9` |

## 2. 本仓上游调用方反查表（Who Calls OpenCV Here）

| OpenCV API | 上游调用模块与函数 | 所属链路 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `VideoCapture` / 流提取 | `main` | 入口载入 | `meanShift.cpp:26-27` |
| `GaussianBlur` | `roadRegion`（Stage 1） | 平滑预处理 | `roadDetect.cpp:194` |
| `pyrMeanShiftFiltering` | `roadRegion`（Stage 2） | 色彩漂移 | `roadDetect.cpp:204` |
| `floodFill`（漂移图染色） | `roadRegion`（Stage 3） | 道路染色 | `roadDetect.cpp:225` |
| `floodFill`（边缘泛洪） | `fillHole` | 孔洞填充 | `roadDetect.cpp:30` |
| `getStructuringElement` + `dilate` | `roadRegion`（Stage 5） | 形态学修补 | `roadDetect.cpp:246-247` |
| `line` | `findBoundaryPoint` | 边界连线 | `roadDetect.cpp:182-185` |
| `imshow` | `roadRegion`（Stage 8） | 结果展示 | `roadDetect.cpp:303-304` |
| `waitKey` | `main` | 事件循环 | `meanShift.cpp:51` |

## 3. 调用点总清单（12 个调用点，全部展开）

| 序号 | API 签名（本仓使用形态） | 实参实值 | 读写类型 | 原地/出参 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `VideoCapture cap(fvideo)` | 路径字符串 | 读（文件） | — | `meanShift.cpp:26` |
| 2 | `cap >> src` | — | 读 | 写入 `src` | `meanShift.cpp:27` |
| 3 | `GaussianBlur(img, img, Size(3,3), 1)` | 核 3×3、σ=1 | 读写 | 原地 | `roadDetect.cpp:194` |
| 4 | `pyrMeanShiftFiltering(img, dst, 15, 30, 1)` | sp=15、sr=30、maxLevel=1 | 读→写 | 出参 `dst` | `roadDetect.cpp:204` |
| 5 | `floodFill(dst, seed, Scalar(0,0,255), 0, lo, up)` | 染红、loDiff=2、upDiff=20 | 读写 | 原地 | `roadDetect.cpp:225` |
| 6 | `floodFill(tempImg, Point(0,0), Scalar(255))` | 边缘白化 | 读写 | 原地 | `roadDetect.cpp:30` |
| 7 | `getStructuringElement(MORPH_RECT, Size(10,10))` | 矩形 10×10 | 读 | 返回核 | `roadDetect.cpp:246` |
| 8 | `dilate(mask, mask, element)` | — | 读写 | 原地 | `roadDetect.cpp:247` |
| 9 | `line(mask, p1, p2, Scalar(255,255,255), 1, CV_AA)` | ×4 条 | 写 | 原地 | `roadDetect.cpp:182-185` |
| 10 | `imshow("meanshift", dst)` | — | 读 | 显示 | `roadDetect.cpp:303` |
| 11 | `imshow("mask", mask)` | — | 读 | 显示 | `roadDetect.cpp:304` |
| 12 | `waitKey(0)` | 无限等待 | — | — | `meanShift.cpp:51` |

## 4. 逐调用实参字典与失败行为（Failure Semantics）

### 4.1 `pyrMeanShiftFiltering`（`roadDetect.cpp:204`）

| 实参位置 | 类型 | 本仓值 | 语义与修改影响 |
|---|---|---|---|
| 1/2（src/dst） | `InputArray/OutputArray` | `img`、`dst` | 金字塔均值漂移；输出为三通道平滑图 |
| 3（sp） | `double` | `15` | 空间半径，调大合并更多邻域 |
| 4（sr） | `double` | `30` | 色彩半径，调大颜色聚类变粗 |
| 5（maxLevel） | `int` | `1` | 金字塔层数，调大提速但分辨率损失 |

失败行为：本仓未捕获 `cv::Exception`；图像为空（`VideoCapture` 打开失败传导）时抛出未捕获异常导致进程终止。

### 4.2 `floodFill`（两处：`roadDetect.cpp:225` 染色、`:30` 边缘泛洪）

| 实参位置 | 类型 | 本仓值 | 语义 |
|---|---|---|---|
| 1（image） | `InputOutputArray` | `dst` / `tempImg` | 原地改写 |
| 2（seedPoint） | `Point` | 种子点 / `Point(0,0)` | 生长起点；种子越界即抛异常（未捕获） |
| 3（newVal） | `Scalar` | `Scalar(0,0,255)` 红 / `Scalar(255)` 白 | 填充值 |
| 5/6（loDiff/upDiff） | `Scalar` | `Scalar(2,2,2)` / `Scalar(20,20,20)`（仅 :225） | 颜色容差 |

返回语义：返回填充像素数（`int`，本仓未消费）。

### 4.3 其余调用要点

- `VideoCapture`（`meanShift.cpp:26`）：构造失败**不抛异常**，对象进入无效态，`cap >> src` 得空 `Mat`——本仓未检测，空帧一路流入引擎（排障见 [Runbook](../../operations/runbook-and-observability.md)）。
- `imshow`（`roadDetect.cpp:303-304`）：无显示环境（纯终端/无 X/无 WindowServer）抛未捕获 `cv::Exception`；窗口内容需 `waitKey`（`meanShift.cpp:51`）驱动刷新。
- `line` 的 `CV_AA` 为 OpenCV 2.x 宏别名（现 `LINE_AA`），新版头仍兼容但属废弃面。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **升级/更换 OpenCV 版本**：核对 `CV_AA`（`roadDetect.cpp:182-185`）与 `using namespace cv` 全局引入（`roadDetect.h:7`）→ 重编译两文件 → 人工跑一帧核对窗口；本仓无版本锁定与 CI 兜底（[构建与验证](../../operations/dev-and-test.md)）。
- **给任一调用加错误检查**：在调用点补 `try/catch` 或返回值判断 → 同步更新 [错误码字典](../../contracts/error-codes.md) 的失败面表 → 补充 [Runbook](../../operations/runbook-and-observability.md) 对应症状分支。
- **新增 OpenCV API 调用**：调用点实参照本页第 3 节表格登记 → 更新 [参数映射矩阵](../topology-and-mapping.md) 与 [模块依赖矩阵](../../architecture/module-dep-matrix.md) 的调用边。
- **特殊协议陷阱**：`floodFill` 的 `Scalar` 容差在单通道图上仅取首分量（`fillHole` 的 `Scalar(255)`）；`Point` 构造是 `(x=列, y=行)`，本仓多处变量命名与之相反（[术语表辨析](../../overview/glossary.md)）。
