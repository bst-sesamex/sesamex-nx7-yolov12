[简体中文](./README_cn.md) | English

# sesamex-nx7-yolov12

YOLOv12 object detection on BST **NX-7100-D032-L** — yolo12n / yolo12s / yolo12m / yolo12l / yolo12x, 5 BSTNNX FP16 packages. Compile-time full-simulation bit-match passed; board-verified (C++ and Python demos).

- **Purpose**: COCO-80 bounding boxes for generic detection or downstream tracking
- **Upstream**: Ultralytics YOLOv12 (AGPL-3.0)
- **Toolchain**: `bst_ai_tools:2.2.0-a2000l` (bst_run 2.2.0, target `A2000L`)
- **Board runtime**: libbsnnrt v1.5.7 (BSNN 0.13 API), OpenCV 4.6, Ubuntu 24.04 aarch64

## 1. Model and parameters

| parameter | value |
|---|---|
| input | 640x640 RGB (letterbox, pad 114) |
| output | `[1,84,8400]` (4 box + 80 classes, DFL decode inside the graph) |
| postprocess | CPU: confidence threshold + NMS |
| classes | 80 (COCO) |
| precision | FP16 |
| batch | 1 |

## 2. Packages and board FPS (NX-7100-D032-L, sampbench, batch 1, -l 100 -p 4)

| model | FPS |
|---|---:|
| `yolo12n` | 606.06 |
| `yolo12s` | 422.12 |
| `yolo12m` | 249.56 |
| `yolo12l` | 157.83 |
| `yolo12x` | 84.50 |

## 3. Layout

```
├── README_cn.md / README_en.md   this file (Chinese / English)
├── use.md                       directory overview
├── runtime_envs.md              board / toolchain versions
├── LICENSE                      Apache-2.0 (code); weights AGPL-3.0, see §9
├── manifest.yaml                BSTNNX version + per-package SHA256
├── conversion/                  pt→onnx export, compile scripts, upstream assets
├── model/a2000l/                5 compiled packages (5 files each)
├── runtime/cpp/                 C++ board demo (CMake)
├── runtime/python/              Python board demo (ctypes over libbsnnrt)
├── evaluator/                   validation scripts (pybsnn / onnx)
├── test_data/                   test images (functional / letterbox edge)
├── benchmarks/a2000l/           sampbench records
└── tools/                       verify / assets / deploy / benchmark scripts
```

Each package has 5 files: `metadata.bin` / `weight_0.bin` / `weight_1.bin` / `low_level_dag_0.bin` / `rvv_lib.bin`.

## 4. Model conversion (pt → onnx, x86 host)

```bash
pip3 install ultralytics==8.3.241 onnx onnxsim
cd conversion
python3 export_onnx_yolo.py --pt-dir assets/pt --out-dir assets/onnx
# out: conversion/assets/onnx/yolo12{n,s,m,l,x}.onnx (opset 12, 640x640)
```

## 5. Compilation (onnx → BSTNNX FP16, x86 host docker)

```bash
cd conversion
bash compile.sh                      # all 5 variants -> conversion/output/a2000l/
bash compile.sh yolo12n             # single variant
# copy output/a2000l/<variant> into model/a2000l/, then:
python3 ../tools/verify_models.py
```

## 6. Board test (NX-7100-D032-L, Ubuntu 24.04 aarch64)

### 6.1 C++ demo

```bash
# deploy from the host
bash tools/deploy_to_board.sh <board-ip> <root-password> a2000l

# build on the board
cd runtime/cpp && bash build.sh

# run (task auto-detected; default yolo12n + test_data/bus.jpg)
bash run_demo.sh
./build/yolo12_demo -i ../../test_data/bus.jpg -m ../../model/a2000l/yolo12n -o ./output/result.jpg
```

### 6.2 Python demo (ctypes over libbsnnrt, self-contained)

```bash
cd runtime/python
python3 pybsnn_demo.py -i ../../test_data/bus.jpg -m ../../model/a2000l/yolo12n
python3 pybsnn_demo.py -i ../../test_data/bus.jpg -m ../../model/a2000l/yolo12n --loop 100   # FPS
```

### 6.3 Pure-inference FPS (sampbench)

```bash
/userdata/bsnn/app/bsnn-sampbench -m model/a2000l/yolo12n/metadata.bin -l 100 -p 4
# all 5 variants:
bash tools/benchmark_all.sh a2000l 100
```

## 7. Visual examples

| model | file |
|---|---|
| `yolo12n` | [test_data/yolo12n_cpp_a2000l.jpg](./test_data/yolo12n_cpp_a2000l.jpg) |
| `yolo12s` | [test_data/yolo12s_cpp_a2000l.jpg](./test_data/yolo12s_cpp_a2000l.jpg) |
| `yolo12m` | [test_data/yolo12m_cpp_a2000l.jpg](./test_data/yolo12m_cpp_a2000l.jpg) |
| `yolo12l` | [test_data/yolo12l_cpp_a2000l.jpg](./test_data/yolo12l_cpp_a2000l.jpg) |
| `yolo12x` | [test_data/yolo12x_cpp_a2000l.jpg](./test_data/yolo12x_cpp_a2000l.jpg) |

```bash
./build/yolo12_demo -i ../../test_data/bus.jpg -m ../../model/a2000l/yolo12x -o ./output/result.jpg
```

## 8. Validation standard

- board package (pybsnn backend) vs upstream ONNX (onnxruntime FP32), tensor by tensor;
- MAE = sum(|x - y|) / N; cosine = dot(x, y) / (norm2(x) x norm2(y));
- PASS when cosine >= 0.99 per tensor, model result = worst tensor; zero vectors are not counted;
- how to reproduce: [evaluator/README.md](./evaluator/README.md).

NX-7100-D032-L measured (100 random test images, seed 0):

| model | tensors | min cosine | max MAE | max abs error | result |
|---|---|---|---|---|---|
| `yolo12n` | 1/1 | 0.999997057 | 0.011774890 | 44.204544 | PASS |
| `yolo12s` | 1/1 | 0.999997920 | 0.007417398 | 91.065369 | PASS |
| `yolo12m` | 1/1 | 0.999999381 | 0.008199282 | 17.817261 | PASS |
| `yolo12l` | 1/1 | 0.999999009 | 0.010337531 | 36.259598 | PASS |
| `yolo12x` | 1/1 | 0.999999239 | 0.007438748 | 24.096466 | PASS |

## 9. License

- **code/config/docs** (runtime, conversion, evaluator, tools): Apache-2.0, see [LICENSE](./LICENSE).
- **model weights** (packages under model/ and upstream .pt/.onnx): released by Ultralytics YOLOv12 under
  **AGPL-3.0**; commercial use needs an Ultralytics license.
