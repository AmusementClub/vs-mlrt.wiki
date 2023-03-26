Sapphire Rapids XCC, Golden Cove, 32C64T @2.7 GHz, amx enabled

## Benchmark

### vsmlrt v13.1
- Windows Server 2022
- Python 3.11.0, vapoursynth-classic R57.A8

#### OV_CPU
1920x1080 rgbs

`num_streams=1, num_threads=64`

Measurements: FPS

| model                                    |  FP32 |  BF16 |
|:----------------------------------------:|:-----:|:-----:|
| dpir                                     |  0.48 |  1.88 |
| waifu2x upconv7                          |  1.72 |  3.68 |
| waifu2x cunet / cugan                    |  0.98 |  2.06 |
| waifu2x swin_unet_art                    |  0.23 |  0.73 |
| realesrgan v2                            |  1.73 |  5.01 |
| rife (v4.4, implementation=1, 1920x1088) | 18.95 | 29.45 |
