# Cylvince Models

Public model repository for **Cylvince Voice**, the on-device Persian
dictation app.

## v1 downloads

| File | Model | Size | SHA-256 |
| --- | --- | --- | --- |
| [`shenava-koochik-v1.5-Q8_0.gguf`](https://github.com/smrjj/Cylvince-Models/releases/download/v1/shenava-koochik-v1.5-Q8_0.gguf) | Shenava Koochik v1.5, 114M FastConformer RNN-T, Q8_0 | 129 MB | `dbd8c775b9c525f519095c5337e8af47c2a2efffb3c0a1bc41622068d7c78642` |
| [`nemotron-asr-streaming-farsi-Q4_K_M.gguf`](https://github.com/smrjj/Cylvince-Models/releases/download/v1/nemotron-asr-streaming-farsi-Q4_K_M.gguf) | Nemotron Streaming Farsi 0.6B, Q4_K_M | 457 MB | `d2a32e5b54d342ea8fa58b094af3a1186ea0a512c24c64aa813a30dbf0aef703` |

VPS mirror (used by the app, faster from Iran):

```text
https://app.cylvince.com/voice/models/shenava-koochik-v1.5-Q8_0.gguf
https://app.cylvince.com/voice/models/nemotron-asr-streaming-farsi-Q4_K_M.gguf
```

The app verifies each file's SHA-256 after download.

## Licenses

- Shenava Koochik v1.5: Apache-2.0, (c) Reza Sayar / VisualEars.
- Nemotron Streaming Farsi 0.6B: OpenMDW-1.1, NVIDIA.