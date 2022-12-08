RDNA, Navi 12, 2304 shaders, MxGPU, PCIe x16 4.0

## Benchmark

### vsmlrt v12
- Adrenalin 20.10.25.04 (vulkan 2.0.137)
- Windows Server 2019
- Python 3.11.0, vapoursynth-classic R57.A6

#### NCNN_VK FP16
1920x1080 rgbs

Measurements: FPS / Device Memory (MB)

| model                                   |       1 stream |      2 streams |
|:---------------------------------------:|:--------------:|:--------------:|
| dpir                                    |  0.76 / 3248.4 |  0.77 / 6061.8 |
| waifu2x upconv7                         |  2.43 / 6836.7 |            OOM |
| waifu2x upresnet10                      |  0.58 / 3318.8 |  0.60 / 6627.2 |
| waifu2x cunet / cugan (tiles=2)         |  0.61 / 3124.4 |                |
| realesrgan                              |  2.09 / 2631.4 |  2.22 / 5252.3 |
| rife                                    |            N/A |            N/A |
| anime-segmentation/isnet_is (1920x1088) |  7.12 / 1353.6 |  7.89 / 2321.3 |
| oidn/oidn (1920x1088)                   |  7.78 / 2669.0 |  8.69 / 5319.3 |
| ppocr/ml_PP-OCRv3_det (1920x1088)       | 12.87 /  206.1 | 15.06 /  401.8 |