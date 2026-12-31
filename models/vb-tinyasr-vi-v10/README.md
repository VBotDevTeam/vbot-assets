# vb-tinyasr Vietnamese v10 Model Assets

Static model bundle for VBot's on-device and low-cost Vietnamese speech-to-text evaluation.

## Contents

| File | Description | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| `vi-vbot-v10.tzf` | Fine-tuned Vietnamese Zapformer INT4 (QAT v10) | ~39 MB | `5d8893700e9d172a5d7d613d7e929fb7fb032513e8cc730f47155d6db5308271` |
| `vi-base.tzf` | Base Vietnamese Zapformer INT4 (`TelegramMessenger/TinyASR`) | ~39 MB | `6c4f2ad58ad6444bae8c636c98d0ed6ef8305f266bac5769d948dcb366ade31f` |
| `silero_vad.onnx` | Silero VAD runtime model (MIT) | ~2.1 MB | `f6f4407b41e05e277e7f5cfd9b9ae957b1dfe763c6076a934734c0b448e09b31` |
| `tinypar.tpar` | Paragraph boundary model (`dkaraush/tinyasr`, Apache-2.0) | ~790 KB | `0a1d94dd4580a67ba3a38946ff66681e2640bf02e411604410a12b6103896ac9` |

## Evaluation Summary (Internal Benchmarks)

- Held-out Vietnamese real-call Golden set (`10` calls, `1,105` words, `41` domain targets) - Raw WER dropped from `29.14%` (`vi-base.tzf`) to `13.76%` (`vi-vbot-v10.tzf`), targets improved from `21/41` (`51.2%`) to `36/41` (`87.8%`).
- `FLEURS vi_vn` test (`80` clips, `2,239` words) - `5.81%` WER (`clean_16k` `5.2%`, `g711a_8k` `6.4%`, CPU RTF `0.0394`).

## License

Base architecture, tokenizer, and helper models derive from Apache-2.0 / MIT upstream artifacts (`dkaraush/tinyasr`, `TelegramMessenger/TinyASR`, Silero VAD).
