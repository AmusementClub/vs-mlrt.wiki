RDNA3, Navi 31, 12288 shaders, PCIe 4.0 x16

## Benchmark

### vsmlrt v14.test3
- processor clock @ 2399 MHz
- memory clock @ 1249 MHz
- driver 6.0.32831
- Linux 6.7.0-060700-generic
- Python 3.10.12
- vapourSynth-classic R57.A8

#### MIGX
1920x1080 rgbs, MIGraphX 2.8.0

measurements: fps / device memory (MB)

| model                  |     fp32    |     fp16     |
|:----------------------:|:-----------:|:------------:|
| dpir gray              | 2.33 / 2829 |  7.29 / 1702 |
| dpir color             | 2.27 / 2861 |  7.03 / 1734 |
| waifu2x upconv7        | 6.31 / 4540 | 12.90 / 2503 |
| waifu2x upresnet10     | 6.65 / 3077 | 13.63 / 1775 |
| waifu2x cunet / cugan  | 3.69 / 6711 |  8.36 / 3591 |
| waifu2x swin_unet [1]  | 2.19 / 9791 |  4.53 / 5236 |
| realesrgan [2]         | 5.75 / 1961 | 11.57 /  959 |
| rife [3]               |     N/A     |      N/A     |

[1] tested on [MIGraphX 2.10.0](https://github.com/ROCm/AMDMIGraphX/commit/ecd5adc68e46b33146e37ae8e3897b73a901cc92), requiers [MIGraphX 2.9.0](https://github.com/ROCm/AMDMIGraphX/commit/2d4a6507c3ad41f9d7ea36de1d7fb257cc788585s) and replacing edge padding by reflection padding

[2] tested on [MIGraphX 2.10.0](https://github.com/ROCm/AMDMIGraphX/commit/ecd5adc68e46b33146e37ae8e3897b73a901cc92), requiers [MIGraphX 2.9.0](https://github.com/ROCm/AMDMIGraphX/commit/2d4a6507c3ad41f9d7ea36de1d7fb257cc788585s)

[3] missing support for [`GridSample`](https://github.com/ROCm/AMDMIGraphX/tree/grid_sample) operation