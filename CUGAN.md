[Real-CUGAN](https://github.com/bilibili/ailab/tree/main/Real-CUGAN) is a super-resolution neural network for anime-style arts, based on the waifu2x-cunet network and trained by [bilibili](https://en.wikipedia.org/wiki/Bilibili) on millions of anime images with a [RealESRGANv2](RealESRGANv2)-like approach.

Link:
 - (stable) https://github.com/AmusementClub/vs-mlrt/releases/download/model-20211209/cugan_v2.7z

# Models
The models support upscaling by 2x/3x/4x and also denoising.
- `scale`: 2 or 3 or 4
- `noise`: -1, 0, 1, 2, 3 (like waifu2x), 1/2 is only supported by `scale=2`.

# `vsmlrt.py` wrapper Usage
In order to simplify usage, we provided a Python wrapper module [vsmlrt](https://github.com/AmusementClub/vs-mlrt/blob/master/scripts/vsmlrt.py) (release [v7](https://github.com/AmusementClub/vs-mlrt/releases/tag/v7) or above).
```python
from vsmlrt import CUGAN, Backend

src = core.std.BlankClip(format=vs.RGBS) # only supports RGBS input formats

# backend could be:
#  - CPU Backend.OV_CPU(): the recommended CPU backend; generally faster than ORT-CPU.
#  - CPU Backend.ORT_CPU(num_streams=1, verbosity=2): vs-ort cpu backend.
#  - GPU Backend.ORT_CUDA(device_id=0, cudnn_benchmark=True, num_streams=1, verbosity=2)
#     - use device_id to select device
#     - set cudnn_benchmark=False to reduce script reload latency when debugging, but with slight throughput performance penalty.
#  - GPU Backend.TRT(fp16=True, device_id=0, num_streams=1): TensorRT runtime, the fastest NV GPU runtime.
flt = CUGAN(src, noise=-1, scale=2, backend=Backend.ORT_CUDA())
```


# Notes
Due to issues in TensorRT, Turing/Ampere cards can't use the vs-trt backend. vs-ort cuda is fine.

# Benchmarking
Measurements: FPS / Device Memory (GB)

Device memory:
- CPU: private memory including VapourSynth
- GPU: device memory including context

## RTX 3090
Software: VapourSynth R57, Windows 10 LTSC 2021, Graphics Driver 511.23.

Input size: 1920x1080

### Backends
1. vs-mlrt v7
2. Real-CUGAN [`7e77b85`](https://github.com/bilibili/ailab/tree/7e77bd850a4e389348c3f166ef142598b333d952/Real-CUGAN)

### Performance

#### FP32
| Model | [1] ort-cuda             | [2] pytorch  |
|:-----:|:------------------------:|:------------:|
| 2x    | 3.30 / 10445             | 1.26 / 12932 |
| 3x    | 1.52 / 9978 (540p patch) | 0.51 / 22464 |
| 4x    | 1.96 / 18377             | 0.82 / 18200 |

#### FP16
| Model | [1] ort-cuda | [2] pytorch  |
|:-----:|:------------:|:------------:|
| 2x    | 4.27 / 10185 | 1.81 / 8338  |
| 3x    | 1.61 / 19007 | 0.90 / 15690 |
| 4x    | 2.30 / 10181 | 1.03 / 9820  |


## EPYC Milan
Hardware: EPYC Milan 32C64T @2.55 GHz

Software: VapourSynth R57, Windows Server 2019.

Input size: 1920x1080

### Backends
1. vs-mlrt v7

### Performance

#### FP32
| Model | [1] ov-cpu    |
|:-----:|:-------------:|
| 2x    | 0.20 / 22627  |
| 3x    | 0.094 / 40358 |
| 4x    | 0.18 / 53174  |