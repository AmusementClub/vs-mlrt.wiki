Welcome to the vs-mlrt wiki!

The goal of the project to provide highly-optimized AI inference runtime for VapourSynth.

# Runtimes
- [vs-ov](vsov): OpenVINO Pure CPU AI Inference Runtime
- [vs-ort](vsort): ONNX Runtime based CPU/CUDA AI Inference Runtime
- [vs-trt](vstrt): TensorRT based CUDA AI Inference Runtime

# Models

The following models are available:
- [waifu2x](waifu2x)
- [DPIR](DPIR)

# Benchmarking

## DPIR

| Model        | Input Size | Speed(fps) | VRAM Usage(MB) | Backend                 |
|------------  |------------|------------|----------------|-------------------------|
| drunet_gray  | 1920x1080  | 2.45       | 5188           | ort-cuda[1]             |
| drunet_gray  | 1920x1080  | 5.20       | 3018           | ort-cuda[1], fp16       |
| drunet_gray  | 1920x1080  | 2.55       | 3791           | trt[1]                  |
| drunet_gray  | 1920x1080  | 7.33       | 2429           | trt[1], fp16            |
| drunet_gray  | 1920x1080  | 2.57       | 6795           | trt[1], fp16, 2 streams |
| drunet_gray  | 1920x1080  | 7.74       | 4075           | trt[1], fp16, 2 streams |
| drunet_gray  | 1920x1080  | 2.27       | 11552          | pytorch[2]              |
| drunet_gray  | 1920x1080  | 5.10       | 11024          | pytorch[2], fp16        |
| drunet_gray  | 1920x1080  | 2.45       | 14853          | pytorch[2], trt         |
| drunet_gray  | 1920x1080  | 6.90       | 13565          | pytorch[2], trt, fp16   |
| drunet_color | 1920x1080  | 2.39       | 5220           | ort-cuda[2]             |
| drunet_color | 1920x1080  | 4.95       | 3058           | ort-cuda[2], fp16       |
| drunet_color | 1920x1080  | 2.48       | 3983           | trt[1]                  |
| drunet_color | 1920x1080  | 6.95       | 2457           | trt[1], fp16            |
| drunet_color | 1920x1080  | 2.56       | 7187           | trt[1], fp16, 2 streams |
| drunet_color | 1920x1080  | 7.70       | 4135           | trt[1], fp16, 2 streams |
| drunet_color | 1920x1080  | 2.12       | 11558          | pytorch[2]              |
| drunet_color | 1920x1080  | 4.29       | 11302          | pytorch[2], fp16        |
| drunet_color | 1920x1080  | 2.26       | 14879          | pytorch[2], trt         |
| drunet_color | 1920x1080  | 5.60       | 13575          | pytorch[2], trt, fp16   |

1. VapourSynth R57, Tesla V100, Windows Server 2019, Graphics Driver 511.23, vs-mlrt v5
2. VapourSynth R57, Tesla V100, Windows Server 2019, Graphics Driver 511.23, vs-dpir v1.7.1, PyTorch 1.10.1+cu113, TensorRT 8.2.2, torch2trt [`2732b35`](https://github.com/NVIDIA-AI-IOT/torch2trt/tree/2732b35ac4dbe3d6e93cd74910af4e4729f1d93b)