[DPIR](https://github.com/cszn/DPIR), or Plug-and-Play Image Restoration with Deep Denoiser Prior is a denoise and deblocking neural network. See also https://github.com/HolyWu/vs-dpir.

DPIR requires a strength parameter, you need to pass it in the form of a GRAYS clip.

Link: https://github.com/AmusementClub/vs-mlrt/releases/download/model-20211203/dpir_v2.7z
Includes these models:
- drunet_gray: GRAY denoise
- drunet_deblocking_grayscale: GRAY deblocking
- drunet_color: RGB denoise
- drunet_deblocking_color.onnx: RGB deblocking

Usage:
```python
src = core.std.BlankClip(width=640, height=360, format=vs.GRAYS)
sigma = 2.0
flt = core.ov.Model([src, core.std.BlankClip(src, color=sigma/255.0)], "drunet_gray.onnx")
```

Note: DPIR is a huge network and it is extremely slow when running on CPU (e.g. for 360p input, you might see 0.05fps/cpu).