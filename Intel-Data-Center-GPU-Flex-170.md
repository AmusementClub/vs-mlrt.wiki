XE-HPG, DG2-512, 4096 shaders, PCIe x16 4.0

## Benchmark

### openvino 2022.3.1
- Linux 5.15.0-1034

#### FP16
1920x1080 rgbs

Measurements: FPS

| model                          | 1 stream | 2 streams |
|:------------------------------:|:--------:|:---------:|
| dpir                           |    5.01  |    4.98   |
| waifu2x upconv7                |   13.74  |   13.77   |
| waifu2x upresnet10             |   13.64  |   14.97   |
| waifu2x cunet / cugan          |    7.81  |    8.03   |
| RealESRGANv2 (animevideo_xsx2) |   16.59  |   16.54   |
| rife (v4.4, 1920x1088)         |   45.65  |   49.19   |
| rife (v4.6, 1920x1088)         |   39.04  |   40.78   |
