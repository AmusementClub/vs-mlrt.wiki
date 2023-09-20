XE-HPG, DG2-512 (8GB), 4096 shaders, PCIe x16 4.0

## Benchmark

### openvino 2022.3.1
- Linux 6.2.8-060208-generic

#### FP16
1920x1080 rgbs

Measurements: FPS

| model                          | 1 stream | 2 streams |
|:------------------------------:|:--------:|:---------:|
| dpir                           |    7.25  |    7.45   |
| waifu2x upconv7                |   17.98  |   18.65   |
| waifu2x upresnet10             |   15.63  |   17.51   |
| waifu2x cunet / cugan          |    9.76  |   10.44   |
| RealESRGANv2 (animevideo_xsx2) |   20.20  |   21.07   |
| rife (v4.4, 1920x1088)         |   47.81  |   52.90   |
| rife (v4.6, 1920x1088)         |   40.89  |   42.44   |
