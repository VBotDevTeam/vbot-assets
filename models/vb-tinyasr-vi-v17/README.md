# vb-tinyasr Vietnamese v17 Model Assets (Clean)

Commercially permissive model bundle for VBot's on-device and low-cost Vietnamese speech-to-text.
Shared runtime assets (`vi-base.tzf`, `silero_vad.onnx`, `tinypar.tpar`) are reused from tag `vb-tinyasr-vi-v10`, and speaker separation (`campplus_zh_en.onnx`) from tag `vb-tinyasr-diarization-v1`.

## Contents

| File | Description | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| `vi-vbot-v17-int8.tzf` | Multi-region Vietnamese Zapformer INT8 (v17-clean, recommended) | ~68 MB | `bc7eb9848c60284d8cbbe49bafb7a8000ba559bf8a890a8a9940eec52784c7bb` |
| `vi-vbot-v17-qat.tzf` | Multi-region Vietnamese Zapformer INT4 QAT1200 (v17-clean, compact) | ~39 MB | `696d72d02556594662ac4e4d59ffb7abba5550eb3144d7b073df03ad2bdc2486` |

## Evaluation Summary (Internal Benchmarks, Spoken-Form `norm`)

- Pooled real-call benchmark (`30` held-out calls across `11` business call groups, `4,237` words, `81` domain targets):
  - `vi-vbot-v17-int8.tzf` (`hw=1.0`): **`12.77%`** WER (`541/4237`), targets **`75/81` (`92.6%`)** - Beats `v14-ptq-int8` (`13.00%`, `551/4237`, `70/81`) and `v14-ptq-int8-hw` (`13.03%`, `75/81`).
  - `vi-vbot-v17-int8.tzf` (no hotwords): `13.22%` WER (`560/4237`), targets `71/81` (`87.7%`).
  - `vi-vbot-v17-qat.tzf` (`1,200` QAT steps, no hotwords): **`13.45%`** WER (`570/4237`), targets `71/81` (`87.7%`) - Down `-1.09%` from `v14-qat` (`14.54%`, `616/4237`).
- Unseen multi-group set (`20` calls, `10` groups): `vi-vbot-v17-int8.tzf` `13.09%` (`hw=1.0`, `38/40` targets, `8k=15.3%`, `16k=11.6%`, CPU RTF `0.0216`).
- Held-out call set A (`10` calls): `vi-vbot-v17-int8.tzf` `11.84%` (`hw=1.0`, `37/41` targets, `8k=13.3%`, `16k=10.3%`, CPU RTF `0.0205`).
- `FLEURS vi_vn` test (`80` clips: clean `16 kHz` + telephony `8 kHz`): `vi-vbot-v17-int8.tzf` **`5.85%`** (`131/2239`, `-0.31%` vs `v14` `6.16%`); `vi-vbot-v17-qat.tzf` **`5.72%`** (`128/2239`, `-0.44%` vs `v14`).

## Training Recipe & Data Provenance

- Clean initialization from upstream `float32/vi/model.safetensors` (`TelegramMessenger/TinyASR`).
- `7,291` train / `210` valid real call segments (`0` overlap with held-out evaluation calls, `0` dot-money leaks).
- Replay mix: `55%` real calls / `22%` `FLEURS vi_vn` / `9%` `LSVSC` Central (`CC-BY-4.0`) / `6%` domain booster (`450` clips) / `5%` `VietMed` (`MIT`) / `3%` `LSVSC` North + South (`CC-BY-4.0`).
- Rich multi-domain audio augmentation (`G.711 A-law/mu-law`, `Opus`, `MP3 8k/16k bandpass 280-3450Hz`, room reverb, VTLP pitch/formant shift), deterministic tokenization, encoder MSE self-distillation (`v5-distill=0.05`), `4,000` float steps + last-4 weight soup + `1,200` QAT INT4 steps.

## License

100% commercially permissive: base architecture/tokenizer (`Apache-2.0`), `LSVSC` (`CC-BY-4.0`), `VietMed` (`MIT`), `FLEURS` (`CC-BY-4.0`), plus internal VBot training data. Contains NO non-commercial research datasets.
