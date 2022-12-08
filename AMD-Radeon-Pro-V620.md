RDNA2, Navi 21, 4608 shaders @2390 MHz, MxGPU, PCIe x16 4.0, PCI device id 73ae

## Benchmark

### vsmlrt v12
- Adrenalin 21.20.02.13 (vulkan 2.0.193)
- Windows Server 2019
- Python 3.11.0, vapoursynth-classic R57.A6

#### NCNN_VK FP16
1920x1080 rgbs

Measurements: FPS / Device Memory (MB)

| model                                   |         1 stream |       2 streams |
|:---------------------------------------:|:----------------:|:---------------:|
| dpir                                    |  1.75 /  3248.4  |  1.76 /  6099.5 |
| waifu2x upconv7                         |  5.55 /  6872.3  |  6.29 / 13701   |
| waifu2x upresnet10                      |  0.93 /  3354.2  |  0.95 /  6664.9 |
| waifu2x cunet / cugan                   |  0.92 / 12047    |  0.96 / 24044   |
| realesrgan                              |  4.03 /  2666.8  |  4.44 /  5290.0 |
| rife                                    |              N/A |             N/A |
| anime-segmentation/isnet_is (1920x1088) | 16.89 /  1389.0  | 20.23 /  2359.0 |
| oidn/oidn (1920x1088)                   | 16.02 /  2704.4  | 18.66 /  5357.0 |
| ppocr/ml_PP-OCRv3_det (1920x1088)       | 25.37 /   241.5  | 31.55 /   439.5 |