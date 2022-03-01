[ONNX](https://onnx.ai/) is an open format built to represent machine learning models. Existing vs-mlrt runtimes only support this format for inference.

Given any PyTorch model loaded in Python with type `torch.nn.Module` (different models may have to be loaded in different ways), the conversion to the ONNX format is sometimes as easy as follows:
```python3
# https://github.com/onnx/onnx/issues/654
dynamic_axes = {'input': {0:'batch_size', 2:'width', 3:'height'}, 'output': {0:'batch_size' , 2:'width', 3:'height'}}

channels = 3
input = torch.ones(1, channels, 64, 64)

torch.export(model, input, "output.onnx", input_names=["input"], dynamic_axes=dynamic_axes, opset_version=14)
```

However, sometimes errors may be raised, and the code defining the network structure has to be modified.

Common fixes includes:
- `torch.nn.functional.pad(x, -4, -4, -4, -4)` => `x[..., 4:-4, 4:-4]`
- remove `x.shape` / `x.size()`

Sometimes it is hard to convert. This may occur due to the lack of support (e.g. [GridSample](https://github.com/onnx/onnx/blob/main/docs/Operators.md#GridSample) in common video models, [deformable convolution](https://github.com/HolyWu/vs-basicvsrpp/blob/00761587db4f2c755c979a87e1be188531263841/vsbasicvsrpp/basicvsr_pp.py#L8) in basicvsr++). Sometimes the backend may be erroneous (e.g. TensorRT in dealing with slicing).