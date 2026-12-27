# medyakit-modeller

Model files downloaded by the Medyakit app. They run on the phone.

## lama-512-v1.onnx

Image inpainting model used by "Erase from photo". Input: `image` (1×3×512×512, 0–1) and `mask` (1×1×512×512, 1 = fill). Output: 1×3×512×512, 0–255.

- Original: [LaMa: Resolution-robust Large Mask Inpainting with Fourier Convolutions](https://github.com/advimman/lama), Copyright 2021 Samsung Research, Apache License 2.0
- ONNX export: [Carve/LaMa-ONNX](https://huggingface.co/Carve/LaMa-ONNX) (`lama_fp32.onnx`), Apache License 2.0
- **Changes:** graph constants folded, batch size fixed to 1, weights stored as int8 (the `convl2l` layers as fp16). 208 MB → 63 MB.
- SHA-256: `6f52de83d5eeda67124bd9e6508fe1172931b2a471003d14ed599cebad3e254d`

License: Apache 2.0, see `LICENSE`.
