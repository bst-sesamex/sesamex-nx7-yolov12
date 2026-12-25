[English](./README_en.md) | 简体中文

# sesamex-nx7-yolov12

YOLOv12 目标检测 在 BST **NX-7100-D032-L** 上的部署包 —— yolo12n / yolo12s / yolo12m / yolo12l / yolo12x 共 5 个 BSTNNX FP16 编译包，编译期全量仿真 bit-match 通过，板端验证通过（C++ 与 Python demo）。

- **用途**：输出 COCO 80 类检测框，用于通用目标检测或下游跟踪/抓取
- **上游**：Ultralytics YOLOv12（AGPL-3.0）
- **工具链**：`bst_ai_tools:2.2.0-a2000l`（bst_run 2.2.0，目标 `A2000L`）
- **板端 runtime**：libbsnnrt v1.5.7（BSNN 0.13 API），OpenCV 4.6，Ubuntu 24.04 aarch64

## 1. 模型与参数

| 参数 | 值 |
|---|---|
| 输入 | 640×640 RGB（letterbox，pad 114） |
| 输出 | `[1,84,8400]`（4 box + 80 类，DFL 解码已在图内） |
| 后处理 | CPU：置信度阈值 + NMS |
| 类别数 | 80（COCO） |
| 精度 | FP16 |
| batch | 1 |

## 2. 支持的模型与板端 FPS（NX-7100-D032-L，sampbench 纯推理，batch 1，-l 100 -p 4）

| 模型 | FPS |
|---|---:|
| `yolo12n` | 606.06 |
| `yolo12s` | 422.12 |
| `yolo12m` | 249.56 |
| `yolo12l` | 157.83 |
| `yolo12x` | 84.50 |

## 3. 目录结构

```
├── README_cn.md / README_en.md   本文件（中文 / English）
├── use.md                       目录用途速览
├── runtime_envs.md              板端/工具链版本记录
├── LICENSE                      Apache-2.0（代码）；权重 AGPL-3.0 见 §9
├── manifest.yaml                BSTNNX 版本 + 各包 SHA256 索引
├── conversion/                  模型编译：pt→onnx 导出、编译脚本、上游资产
├── model/a2000l/                5 个编译产物包（每包 5 文件）
├── runtime/cpp/                 C++ 板端 demo（CMake）
├── runtime/python/              Python 板端 demo（ctypes 直调 libbsnnrt）
├── evaluator/                   验证脚本（pybsnn / onnx 双后端）
├── test_data/                   测试图（功能图 / letterbox 边界图）
├── benchmarks/a2000l/           sampbench 测速记录
└── tools/                       校验 / 资产校验 / 上板 / benchmark 脚本
```

每包固定 5 文件：`metadata.bin` / `weight_0.bin` / `weight_1.bin` / `low_level_dag_0.bin` / `rvv_lib.bin`。

## 4. 模型转换（pt → onnx，x86 主机）

```bash
pip3 install ultralytics==8.3.241 onnx onnxsim
cd conversion
python3 export_onnx_yolo.py --pt-dir assets/pt --out-dir assets/onnx
# 产物: conversion/assets/onnx/yolo12{n,s,m,l,x}.onnx（opset 12, 640×640）
```

## 5. 模型编译（onnx → BSTNNX FP16，x86 主机 docker）

```bash
cd conversion
bash compile.sh                      # 全部 5 个规格 → conversion/output/a2000l/
bash compile.sh yolo12n             # 只编译一个规格
# 编译完成后把 output/a2000l/<variant> 拷入 model/a2000l/，然后校验:
python3 ../tools/verify_models.py
```

## 6. 板端测试（NX-7100-D032-L，Ubuntu 24.04 aarch64）

### 6.1 C++ demo

```bash
# 上板（主机侧，板 IP/密码作参数）
bash tools/deploy_to_board.sh <board-ip> <root-password> a2000l

# 板上编译（cmake + g++，OpenCV 4.x，libbsnnrt 0.13 API）
cd runtime/cpp && bash build.sh

# 运行（任务由输出 shape 自动识别；默认 yolo12n + test_data/bus.jpg）
bash run_demo.sh
./build/yolo12_demo -i ../../test_data/bus.jpg -m ../../model/a2000l/yolo12n -o ./output/result.jpg
```

### 6.2 Python demo（ctypes 直调 libbsnnrt，自包含，无需 pybsnn wheel）

```bash
cd runtime/python
python3 pybsnn_demo.py -i ../../test_data/bus.jpg -m ../../model/a2000l/yolo12n
python3 pybsnn_demo.py -i ../../test_data/bus.jpg -m ../../model/a2000l/yolo12n --loop 100   # 附 FPS
```

### 6.3 纯推理 FPS（sampbench）

```bash
/userdata/bsnn/app/bsnn-sampbench -m model/a2000l/yolo12n/metadata.bin -l 100 -p 4
# 或一键全部 5 个规格:
bash tools/benchmark_all.sh a2000l 100
```

## 7. 可视化示例

| 模型 | 文件 |
|---|---|
| `yolo12n` | [test_data/yolo12n_cpp_a2000l.jpg](./test_data/yolo12n_cpp_a2000l.jpg) |
| `yolo12s` | [test_data/yolo12s_cpp_a2000l.jpg](./test_data/yolo12s_cpp_a2000l.jpg) |
| `yolo12m` | [test_data/yolo12m_cpp_a2000l.jpg](./test_data/yolo12m_cpp_a2000l.jpg) |
| `yolo12l` | [test_data/yolo12l_cpp_a2000l.jpg](./test_data/yolo12l_cpp_a2000l.jpg) |
| `yolo12x` | [test_data/yolo12x_cpp_a2000l.jpg](./test_data/yolo12x_cpp_a2000l.jpg) |

```bash
./build/yolo12_demo -i ../../test_data/bus.jpg -m ../../model/a2000l/yolo12x -o ./output/result.jpg
```

## 8. 验证标准

- 板端编译包（pybsnn 后端）与上游 ONNX（onnxruntime FP32 参考）逐张量对比；
- MAE = sum(|x − y|) / N；余弦相似度 = dot(x, y) / (norm2(x) × norm2(y))；
- 逐张量余弦相似度 ≥ 0.99 判 PASS，模型结果取最差张量；零范数张量无定义，不计 PASS；
- 复现命令见 [evaluator/README.md](./evaluator/README.md)。

NX-7100-D032-L 实测（100 张随机测试图，seed 0）：

| 模型 | 通过张量 | 最低余弦相似度 | 最大 MAE | 最大绝对误差 | 结果 |
|---|---|---|---|---|---|
| `yolo12n` | 1/1 | 0.999997057 | 0.011774890 | 44.204544 | PASS |
| `yolo12s` | 1/1 | 0.999997920 | 0.007417398 | 91.065369 | PASS |
| `yolo12m` | 1/1 | 0.999999381 | 0.008199282 | 17.817261 | PASS |
| `yolo12l` | 1/1 | 0.999999009 | 0.010337531 | 36.259598 | PASS |
| `yolo12x` | 1/1 | 0.999999239 | 0.007438748 | 24.096466 | PASS |

## 9. 许可

- **代码/配置/文档**（runtime、conversion、evaluator、tools）：Apache-2.0，见 [LICENSE](./LICENSE)。
- **模型权重**（model/ 编译包及上游 .pt/.onnx）：Ultralytics YOLOv12 以 **AGPL-3.0** 发布，
  编译产物沿用该许可；商用需 Ultralytics 商业授权。
