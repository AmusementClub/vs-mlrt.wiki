Pascal, GP102, 3840 shaders, PCIe x16 3.0, ECC disabled

## Benchmark

### vsmlrt v13.2
- Driver 535.98 (WDDM)
- Windows Server 2022
- Python 3.11.4
- VapourSynth-Classic R57.A8

#### FP32
1920x1080 rgbs (rife: 1920x1088)

Measurements: FPS / Device Memory (MB)

| model                        | ORT_DML      | ORT_CUDA     | NCNN_VK      | TRT          |
|:----------------------------:|:------------:|:------------:|:------------:|:------------:|
| waifu2x upconv7              | 2.09 /  8670 | 3.40 /  5486 | 2.74 / 13832 | 2.13 /  4619 |
| waifu2x upconv7 2 streams    | 2.35 / 17270 | 3.85 / 10817 |          OOM | 2.25 /  9004 |
| waifu2x upresnet10           | 2.53 /  4475 | 2.56 /  2506 | 0.67 /  6745 | 2.85 /  2559 |
| waifu2x upresnet10 2 streams | 2.85 /  8881 | 2.82 /  4849 | 0.70 / 13393 | 3.09 /  4898 |
| waifu2x cunet                | 1.35 / 17083 | 1.38 / 12015 |          OOM | 1.41 /  8294 |
| waifu2x cunet 2 streams      |          OOM | 1.45 / 23980 |          OOM | 1.48 / 16181 |
| dpir color                   | 1.41 /  4893 | 1.40 /  4380 | 0.85 /  7866 | 1.45 /  3048 |
| dpir color 2 streams         | 1.45 /  9717 | 1.41 /  8913 | 0.85 / 14773 | 1.46 /  5682 |
| realesrgan v2                | 3.17 /  2378 | 2.92 /  1476 | 1.84 /  5521 | 2.65 /  1355 |
| realesrgan v2 2 streams      | 3.71 /  4686 | 2.98 /  2803 | 2.03 / 10782 | 4.06 /  2537 |
| rife (model=44)              | 1.43 /  1582 | 24.6 /  1150 |          N/A | 27.4 /   677 |
| rife (model=44) 2 streams    | 1.58 /  3094 | 33.8 /  2137 |          N/A | 47.4 /  1152 |