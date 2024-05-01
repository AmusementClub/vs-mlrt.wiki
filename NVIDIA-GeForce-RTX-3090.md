Ampere, GA102, 10496 shaders, PCIe x16 4.0

## Benchmark

### vsmlrt v14
- processor clock @ 1695 MHz
- driver 552.22
- Windows Server 2022
- Python 3.11.9
- vapoursynth-classic R57.A8

#### TRT FP16
1920x1080 rgbs, CUDA graphs enabled, `max_aux_streams=0`

Measurements: FPS / Device Memory (MB)

| model                                         |         1 stream |         2 streams |         3 streams |
|:---------------------------------------------:|:----------------:|:-----------------:|:-----------------:|
| dpir color                                    | 10.99 / 1715.172 | 11.62 /  3048.540 | 11.64 /  4381.912 |
| waifu2x upconv_7_{anime_style_art_rgb, photo} | 22.38 / 2016.352 | 32.66 /  3734.880 | 32.54 /  5453.404 |
| waifu2x cunet / cugan                         | 12.41 / 4359.284 | 15.53 /  8363.392 | 15.47 / 12367.504 |
| waifu2x swin_unet                             |  3.80 / 7304.332 |  4.06 / 14392.408 |  4.06 / 21276.380 |
| real-esrgan (v2/v3, xsx2)                     | 16.65 /  955.480 | 22.53 /  1645.904 | 22.49 /  2336.324 |
| scunet color                                  |  4.20 / 2847.708 |  4.33 /  6646.884 |  4.33 /  9792.736 |

### vsmlrt v14.test4
- processor clock @ 1695 MHz
- driver 552.22
- Windows Server 2022
- Python 3.11.9
- vapoursynth-classic R57.A8

#### FP16
1920x1080 rgbs

Measurements: FPS / Device Memory (MB)

| model                             |     ORT_CUDA     |  ORT_CUDA NHWC  |     ORT_DML    |
|:---------------------------------:|:----------------:|:---------------:|:--------------:|
| dpir color                        |   4.54 /  2573.3 |  5.98 /  2470.9 |  8.45 / 2364.5 |
| dpir color (2 streams)            |   4.66 /  4854.9 |  6.30 /  4680.8 |  9.48 / 4630.9 |
| waifu2x upconv7                   |  10.98 /  5432.5 |  3.18 /  3017.8 | 12.48 / 4493.0 |
| waifu2x upconv7 (2 streams)       |  14.96 / 10397.1 |  3.25 /  5780.9 | 21.72 / 8891.7 |
| waifu2x cunet / cugan             |   4.70 /  7955.6 |  4.49 /  6290.6 |       OOM      |
| waifu2x cunet / cugan (2 streams) |   5.11 / 15721.9 |  4.78 / 12312.0 |       OOM      |
| waifu2x swin_unet_art             |   2.98 / 23518.5 |  3.05 / 22812.0 |       N/A      |
| realesrgan                        |   8.99 /  1647.7 | 11.20 /  1127.5 | 11.99 / 1346.6 |
| realesrgan (2 streams)            |  10.69 /  3034.5 | 13.58 /  1994.1 | 17.34 / 2601.6 |
| rife v4.4 (1920x1088)             |  61.42 /  1100.9 | 56.02 /  1162.3 | 44.73 /  882.4 |
| rife v4.4 (1920x1088, 2 streams)  | 106.48 /  1953.4 | 92.88 /  2071.9 | 68.80 / 1670.7 |
| scunet color                      |        N/A       |       N/A       |       N/A      |

### vsmlrt v13.2
- processor clock @ 1695 MHz
- driver 532.03
- Windows 10 21H2 LTSC (19044.1415)
- Python 3.11.3
- vapoursynth-classic R57.A8

#### FP16
1920x1080 rgbs

| model                             |    ORT_CUDA    |     ORT_DML     |
|:---------------------------------:|:--------------:|:---------------:|
| dpir                              |  4.25 / 2573.3 |  7.01 /  2371.0 |
| dpir (2 streams)                  |  4.58 / 5506.2 |  8.85 /  4643.1 |
| waifu2x upconv7                   |  9.10 / 5248.1 |  9.65 /  4503.1 |
| waifu2x upconv7 (2 streams)       | 11.15 / 2966.9 | 18.52 /  8911.2 |
| waifu2x cunet / cugan             |  4.06 / 7875.7 |  6.36 /  8973.7 |
| waifu2x cunet / cugan (2 streams) |       N/A      |  9.51 / 17849.1 |
| waifu2x swin_unet_art             |       N/A      |       N/A       |
| realesrgan                        |  7.52 / 1901.7 |  8.54 /  1352.4 |
| realesrgan (2 streams)            | 11.15 / 2966.9 | 15.58 /  2608.7 |
| rife v4.4                         | 34.30 / 1109.1 |  2.12 /  1417.8 |
| rife v4.4 (2 streams)             | 61.45 / 2051.4 |  4.27 /  2740.9 |