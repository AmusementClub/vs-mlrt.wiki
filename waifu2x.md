[Waifu2x](https://github.com/nagadomi/waifu2x) is a well-known image super-resolution for anime-style arts.

Link: https://github.com/AmusementClub/vs-mlrt/releases/download/model-20211203/waifu2x_v2.7z
Includes all known publicly available waifu2x models:
- anime_style_art: noise1 noise2 noise3 scale2.0x
- anime_style_art_rgb: noise0 noise1 noise2 noise3 scale2.0x
- upconv_7_anime_style_art_rgb: scale2.0x noise3_scale2.0x noise2_scale2.0x noise1_scale2.0x noise0_scale2.0x
- photo: noise0 noise1 noise2 noise3 scale2.0x
- ukbench: scale2.0x
- upconv_7_photo: scale2.0x noise0_scale2.0x noise1_scale2.0x noise2_scale2.0x noise3_scale2.0x
- cunet: noise0 noise1 noise2 noise3 scale2.0x noise0_scale2.0x noise1_scale2.0x noise2_scale2.0x noise3_scale2.0x
- upresnet10: scale2.0x noise0_scale2.0x noise1_scale2.0x noise2_scale2.0x noise3_scale2.0x

Usage:
```python
src = core.std.BlankClip(width=1920, height=1080, format=vs.RGBS)
flt = core.ov.Model(src, "anime_style_art_rgb_scale2.0x.onnx")
```

Notes:
- cunet networks work best when the tile size (`block_w`/`block_h`) is in range 60 - 150.

