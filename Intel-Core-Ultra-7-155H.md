## Benchmark

### openvino 2024.1.0
- Linux 6.8.10-060810-generic

#### FP16
640x360 rgbs

(CPU: FP32, GPU and NPU: fp16)

Measurements: FPS

|         model        |  CPU  |   GPU  |  NPU  |
|:--------------------:|------:|-------:|------:|
| dpir color           |  0.74 |   6.44 |  2.75 |
| waifu2x upconv7      |  2.70 |  16.76 |  3.89 |
| waifu2x upresnet10   |  3.20 |  19.34 |  7.23 |
| waifu2x cunet        |  1.62 |   9.51 |  3.18 |
| realesrgan           |  2.62 |  22.69 |  4.17 |
| rife v4.4 640x384    | 27.96 |  50.96 |  1.30 |
| artcnn c4f32         | 29.96 | 144.54 | 92.05 |
| artcnn c4f32 chroma  | 29.80 | 142.23 | 97.43 |
| artcnn c16f64        |  2.53 |  23.38 |  8.21 |
| artcnn c16f64 chroma |  2.52 |  21.76 |  7.98 |
| artcnn r8f64         |  1.71 |  15.22 |  5.38 |
| artcnn r16f96        |  0.39 |   3.64 |  1.87 |
