XE-HPG, DG2-128, 1024 shaders, PCIe x16 4.0

Thanks to [@MIRIMIRIM](https://github.com/MIRIMIRIM)

## Benchmark

### vsmlrt v13.1
- 31.0.101.4032
- Windows 11 22H2 22621.1194
- Python 3.11.1, vapoursynth-classic R57.A7

#### OV_GPU FP16
1920x1080 rgbs

Measurements: FPS / Device Memory (MB)

| model                                   |         1 stream |       2 streams |
|:---------------------------------------:|:----------------:|:---------------:|
| dpir                                    |  1.75 /     1586 |  1.76 /    2872 |
| waifu2x upconv7                         |  4.24 /     2532 |  4.24 /    4074 |
| waifu2x upresnet10                      |  4.18 /     2355 |  4.18 /    3654 |
| waifu2x cunet / cugan                   |  2.52 /     4805 |             N/A |
| RealESRGANv2 (animevideo_xsx2)          |  5.29 /      864 |  5.29 /    1425 |
| rife (v4.6, 1920x1088)                  | 19.83 /      660 | 20.32 /     995 |
