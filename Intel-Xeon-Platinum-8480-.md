Golden Cove, 56 cores, hyper-threading and amx enabled

## Benchmark

### vsmlrt v13.1
- openvino 2023.0.0.dev20230119
- linux 5.15

**Measured using openvino's `benchmark_app`**.

#### OV_CPU
1920x1080 rgbs

Measurements: FPS / Device Memory (MB)

| model           |     FP32    |     BF16     |
|:---------------:|:-----------:|:------------:|
| dpir color      | 0.69 / 2083 |  4.65 / 1476 |
| waifu2x upconv7 | 2.31 / 3438 |  5.52 / 3428 |
| cugan           | 1.30 / 6721 |  2.60 / 3616 |
| realesrgan      | 2.41 / 1957 | 11.34 / 1211 |
