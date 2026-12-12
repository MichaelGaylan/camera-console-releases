AI model files for Camera Console add-ons. Not an app update: the console downloads these by itself when an add-on needs them, and checks each file's SHA-256.

**siglip_b16_vision_int8.onnx** — vehicle recognition (delivery vans, body type). The picture half of Google's SigLIP B/16-224 (big_vision checkpoint webli_en_b16_224_63724782), converted to ONNX and int8-quantized. Original weights © Google, licensed under the Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). Modified: text half removed, output normalized, weights quantized to 8 bits.

SHA-256: b1a8da5ee6591162bb8cdf6861c93ea81e37c057bf83741497445cf3da58280d

**yamnet_waveform.onnx** — sound alerts (glass breaking, dog barking, smoke alarms…). Google's YAMNet (from https://storage.googleapis.com/audioset/yamnet.h5, TensorFlow Models, Apache License 2.0), rebuilt as ONNX by us: takes 15600 samples of 16 kHz mono sound (0.975 s) and gives 521 AudioSet class scores. Modified: the log-mel feature steps are built into the graph (DFT as matrix multiply), batch-norm folded into the convolutions. Checked against a TensorFlow reference: largest score difference under 0.0001. Class names come from the AudioSet ontology (© Google, CC BY 4.0).
