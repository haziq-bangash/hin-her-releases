# hin&her releases

Downloads for **hin&her**, an offline German ↔ English app for Android: https://hinher.dropboard.de

This repository only hosts release files (the beta APK and the language packs the app downloads).
The app's source code is not here.

## Language pack contents and licences

| Component | Source | Licence |
|---|---|---|
| Speech recognition: NVIDIA Parakeet-TDT 0.6B v3 (INT8, sherpa-onnx export) | https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3 | CC-BY-4.0 |
| Voice activity detection: Silero VAD | https://github.com/snakers4/silero-vad | MIT |
| Translation German → English: OPUS-MT de-en (Helsinki-NLP, converted to ONNX/ORT, INT8) | https://huggingface.co/Helsinki-NLP/opus-mt-de-en | CC-BY-4.0 |
| Translation English → German (reply pack): OPUS-MT en-de | https://huggingface.co/Helsinki-NLP/opus-mt-en-de | CC-BY-4.0 |

The models were converted and quantised for on-device use; they are otherwise unmodified.

Contact: support@dropboard.de
