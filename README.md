# Grok Phone assets

Public downloads for [Grok Phone](https://github.com/bam72091-source/grok-phone). This repository holds only model files and license notices — no app code and no secrets.

The wake-word models are downloaded on first launch (or later if they go missing). They are not bundled in the APK.

## wakeword-v1

| File | Size | SHA-256 | License |
| --- | ---: | --- | --- |
| `embedding_model.tflite` | 1,330,312 | `c0aea21eb84a4ce90a08c870da41b7a7173b45269e6a3207c71d67c40f3a59d8` | Apache-2.0 |
| `hey_jarvis_v0.1.tflite` | 1,278,912 | `14bff778604985e1b5c19f0f7bbe477a69cf281d8db34b232b3b972411f710e2` | CC BY-NC-SA 4.0 |
| `oww_mel.bin` | 34,944 | `eaeb24c2579f0a83ce436d6d09d09a91320e5f8a3ac4ff7d4e9c6db1e5f2af4c` | Apache-2.0 (derived) |

Release: https://github.com/bam72091-source/grok-phone-assets/releases/tag/wakeword-v1

### Sources and licenses

These files come from [openWakeWord](https://github.com/dscripka/openWakeWord) v0.5.1 by David Scripka, used unmodified.

- **`hey_jarvis_v0.1.tflite`** is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/). It is free for personal, non-commercial use. Redistribution here keeps that license and includes this attribution.
- **`embedding_model.tflite`** is Google's [speech_embedding](https://tfhub.dev/google/speech_embedding/1) model (Apache-2.0), as re-implemented and distributed by openWakeWord v0.5.1.
- **`oww_mel.bin`** is a Hann window and mel filterbank extracted from openWakeWord's `melspectrogram.onnx` (Apache-2.0 code).

See `NOTICE.txt` in this folder and in the release.
