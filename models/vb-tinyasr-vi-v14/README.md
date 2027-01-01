# vb-tinyasr Vietnamese v14 Model Assets

Static model bundle for VBot's on-device and low-cost Vietnamese speech-to-text evaluation.
Shared runtime assets (`vi-base.tzf`, `silero_vad.onnx`, `tinypar.tpar`) are reused from tag `vb-tinyasr-vi-v10`.

## Contents

| File | Description | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| `vi-vbot-v14-int8.tzf` | Multi-tenant Southern-boosted Vietnamese Zapformer INT8 (PTQ v14, recommended) | ~68 MB | `6145ce1ca82b97428c770ccce0d224462ee1616d3fdce1066d72350604aa6341` |
| `vi-vbot-v14-qat.tzf` | Multi-tenant Southern-boosted Vietnamese Zapformer INT4 QAT (v14, compact) | ~39 MB | `ff1b3e0cc431901411ef530a56f2f977865d4908395aa89080b38e42153e276e` |

## Evaluation Summary (Internal Benchmarks)

- Pooled real-call benchmark (`30` held-out calls across `11` business call groups, `4,367` spoken-form words, `81` domain targets):
  - `vi-vbot-v14-int8.tzf`: `12.59%` WER (`12.62%` with `hw=1.3`), targets `70/81` (`86.4%`) raw / `75/81` (`92.6%`) with `hw=1.3`.
  - `vi-vbot-v14-qat.tzf`: `14.11%` WER (`14.29%` with `hw=1.3`), targets `68/81` (`84.0%`) raw / `74/81` (`91.4%`) with `hw=1.3`.
  - Previous `vi-vbot-v13` best (`INT8` / `QAT`): `14.17%` / `14.27%` on the exact same restored 30-call benchmark.
- Unseen multi-group set (`20` calls, `10` groups) - `vi-vbot-v14-int8.tzf` `12.33%` spoken-form (`12.74%` norm, `8k=14.0%`, `16k=11.1%`, CPU RTF `0.0210`); `vi-vbot-v14-qat.tzf` `13.99%` spoken-form (`14.47%` norm, CPU RTF `0.0209`).
- Held-out call set A (`10` calls) - `vi-vbot-v14-int8.tzf` `13.36%` spoken-form (`hw=1.3`: `12.65%`, targets `37/41`); `vi-vbot-v14-qat.tzf` `14.42%` (`hw=1.3`: `13.10%`).
- `FLEURS vi_vn` test (`80` clips: `40` clean `16 kHz` + `40` G.711 A-law `8 kHz`) - `vi-vbot-v14-int8.tzf` `6.16%` (`5.3%` clean `16 kHz`, CPU RTF `0.0271`); `vi-vbot-v14-qat.tzf` `6.16%` (`6.4%` G.711 `8 kHz`, CPU RTF `0.0280`).

## Training Recipe Highlights

- Clean initialization from upstream `float32/vi/model.safetensors`.
- `4,983` train / `132` valid real call segments (`34.6%` Southern Vietnamese share across `11` business call groups), `0` overlap with held-out evaluation calls.
- Replay mix: `50%` real calls / `40%` `FLEURS vi_vn` (with telephony codec + noise degradation) / `10%` domain booster (`450` clips).
- `2,600` float steps + weight-averaged soup (last 4 checkpoints) + `300` QAT INT4 steps.

## License

Base architecture and tokenizer derive from Apache-2.0 upstream artifacts (`dkaraush/tinyasr`, `TelegramMessenger/TinyASR`).
