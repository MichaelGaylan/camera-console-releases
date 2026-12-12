AI model files for Camera Console add-ons. Not an app update: the console downloads these by itself when an add-on needs them, and checks each file's SHA-256.

**siglip_b16_vision_int8.onnx** — vehicle recognition (delivery vans, body type). The picture half of Google's SigLIP B/16-224 (big_vision checkpoint webli_en_b16_224_63724782), converted to ONNX and int8-quantized. Original weights © Google, licensed under the Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). Modified: text half removed, output normalized, weights quantized to 8 bits.

SHA-256: b1a8da5ee6591162bb8cdf6861c93ea81e37c057bf83741497445cf3da58280d
