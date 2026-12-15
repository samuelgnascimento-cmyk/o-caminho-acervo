# Vozes leves do Davarum (0.9.19)

Espelho dos arquivos que o app baixa para a voz leve de cada língua. A fonte primária é o Hugging Face
(rhasspy/piper-voices) e o jsDelivr (@diffusionstudio/piper-wasm@1.0.0); este espelho entra se elas falharem.

- `en_US-lessac-medium.onnx(.json)`, `pt_BR-faber-medium.onnx(.json)`: vozes Piper (VITS), FP32, 22 050 Hz.
  Motor Piper MIT; cada voz conforme o seu conjunto de gravações.
- `piper_phonemize.{js,wasm,data}`: espeak-ng (GPL-3.0) + piper-phonemize (MIT) compilados para WebAssembly,
  com os dados de todas as línguas do espeak-ng.
