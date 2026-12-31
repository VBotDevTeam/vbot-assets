# vb-tinyasr Vietnamese v12 Model Assets

Static model bundle for VBot's on-device and low-cost Vietnamese speech-to-text evaluation.
Shared runtime assets (`vi-base.tzf`, `silero_vad.onnx`, `tinypar.tpar`) are reused from tag `vb-tinyasr-vi-v10`.

## Contents

| File | Description | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| `vi-vbot-v12-int8.tzf` | Multi-tenant fine-tuned Vietnamese Zapformer INT8 (PTQ v12) | ~68 MB | `6f8c01e68dce3265d31e3a4477dad0144e5f089b26336675d5d3451108dfb572` |

## Evaluation Summary (Internal Benchmarks)

- Pooled real-call benchmark (`30` calls across `11` tenants, `4,268` words, `79` domain targets) - `15.32%` raw normalized WER (`15.18%` with light hotword boost `hw=1.3`), down from `28.75%` base (`16.66%` v11 INT8, `17.39%` v10 INT4 QAT).
- Domain target recall - `69/79` (`87.3%`) raw, `72/79` (`91.1%`) with `hw=1.3`.
- Multi-tenant unseen set (`20` calls, `10` tenants) - `15.62%` normalized WER (`15.59%` with `hw=1.3`).
- Held-out call set A (`10` calls) - `14.47%` normalized WER (`14.01%` with `hw=1.3`).
- `FLEURS vi_vn` test (`80` clips) - `5.40%` WER (`4.8%` clean `16 kHz`, CPU RTF `0.0323`).

## License

Base architecture and tokenizer derive from Apache-2.0 upstream artifacts (`dkaraush/tinyasr`, `TelegramMessenger/TinyASR`).
