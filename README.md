# Retinia Models

On-device AI model weights for **Retenia** (com.engramapp) â€” the free, offline, ad-supported spaced-repetition learning app on Google Play.

The app downloads these files on first use and runs inference **fully on-device**. No cloud inference, no telemetry â€” audio and text never leave the phone.

## whisper-tiny-en-v1

Whisper `tiny.en` (OpenAI) converted to int8 ONNX, used by the app's on-device speech-to-text (Voice Tutor dictation).

| File | Purpose | Size |
|---|---|---|
| `tiny.en-encoder.int8.onnx` | Audio encoder (int8) | 12.9 MB |
| `tiny.en-decoder.int8.onnx` | Text decoder (int8) | 89.9 MB |
| `tiny.en-tokens.txt` | BPE token vocabulary | 835 KB |
| `mel_80.bin` | 80-band mel filterbank | 64 KB |

Download base URL:

```
https://github.com/phoenix-3636/retinia-models/releases/download/whisper-tiny-en-v1/<filename>
```

## Attribution & license

- **Whisper** architecture and original `tiny.en` weights: OpenAI â€” https://github.com/openai/whisper â€” MIT License.
- int8 ONNX conversion generated from the official `tiny.en` checkpoints.
- This repository, including the model files above, is licensed under the **MIT License** (see `LICENSE`).

The MIT copyright notice that applies to the Whisper weights is preserved in `LICENSE` and summarized here:

> Copyright (c) 2022 OpenAI
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software. THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
