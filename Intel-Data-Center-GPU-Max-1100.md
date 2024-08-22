XE-HPC, 7168 shaders, PCIe x16 5.0

## Benchmark

### openvino 2024.3.0
- Linux 5.15.0-73
- cpu: Intel Xeon Platinum 8468V
- driver: 23.35.27191.42

#### FP16
1920x1080 rgbs

Measurements: FPS

| model                  | 1 stream |
|:----------------------:|---------:|
| dpir color             |   13.86  |
| waifu2x upconv7        |   27.92  |
| waifu2x upresnet10     |   23.48  |
| waifu2x cunet / cugan  |   12.66  |
| waifu2x swin_unet      |    2.55  |
| artcnn c16f64          |   44.34  |
| artcnn r8f64           |   28.86  |
| artcnn r16f96          |    6.37  |
| rife (v4.4, 1920x1088) |   44.11  |
| rife (v4.6, 1920x1088) |   36.47  |
| scunet                 |    1.98  |
| swinir-s               |    0.04  |
