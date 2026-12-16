Receipt reader files

- ONNX Runtime Web 1.31.1 (Microsoft), MIT License: https://github.com/microsoft/onnxruntime
- PaddleOCR PP-OCRv4 detection and recognition models (PaddlePaddle), Apache License 2.0: https://github.com/PaddlePaddle/PaddleOCR
  ONNX copies from @gutenye/ocr-models (MIT). The detection model was made smaller with 8-bit quantization.
- The model and runtime files are stored gzip-compressed and split into parts (*.gz.bin) and joined again on the phone.
