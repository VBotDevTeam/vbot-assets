# vb-tinyasr Vietnamese v12 Model Assets

Static model bundle for VBot's on-device and low-cost Vietnamese speech-to-text evaluation.
Shared runtime assets (`vi-base.tzf`, `silero_vad.onnx`, `tinypar.tpar`) are reused from tag `vb-tinyasr-vi-v10`.

## Contents

| File | Description | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| `vi-vbot-v12-int8.tzf` | Multi-tenant fine-tuned Vietnamese Zapformer INT8 (PTQ v12) | ~68 MB | `6f8c01e68dce3265d31e3a4477dad0144e5f089b26336675d5d3451108dfb572` |
| `vi-vbot-v12-int4.tzf` | Multi-tenant fine-tuned Vietnamese Zapformer INT4 (PTQ v12, compact) | ~39 MB | `49223190e2d52a6714e66e9ee75f64bf11930ce5d23a3a0867998da6a36cf962` |

## Evaluation Summary (Internal Benchmarks)

- Pooled real-call benchmark (`30` calls across `11` tenants, `4,268` words, `79` domain targets):
  - `vi-vbot-v12-int8.tzf`: `15.32%` raw normalized WER (`15.18%` with `hw=1.3`), targets `69/79` (`87.3%`) raw / `72/79` (`91.1%`) with `hw=1.3`.
  - `vi-vbot-v12-int4.tzf`: `16.45%` normalized WER, targets `67/79` (`84.8%`).
  - Baseline `vi-base.tzf`: `28.75%` normalized WER, targets `42/79` (`53.2%`).
- Multi-tenant unseen set (`20` calls, `10` tenants) - `vi-vbot-v12-int8.tzf` `15.62%` (`hw=1.3`: `15.59%`), `vi-vbot-v12-int4.tzf` `16.32%`.
- Held-out call set A (`10` calls) - `vi-vbot-v12-int8.tzf` `14.47%` (`hw=1.3`: `14.01%`), `vi-vbot-v12-int4.tzf` `16.82%`.
- `FLEURS vi_vn` test (`80` clips) - `vi-vbot-v12-int8.tzf` `5.40%` (`4.8%` clean `16 kHz`, CPU RTF `0.0323`); `vi-vbot-v12-int4.tzf` `6.16%` (CPU RTF `0.0360`).

## License

Base architecture and tokenizer derive from Apache-2.0 upstream artifacts (`dkaraush/tinyasr`, `TelegramMessenger/TinyASR`).
