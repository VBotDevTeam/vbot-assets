# vb-tinyasr Vietnamese v11 Model Assets

Static model bundle for VBot's on-device and low-cost Vietnamese speech-to-text evaluation.
Shared runtime assets (`vi-base.tzf`, `silero_vad.onnx`, `tinypar.tpar`) are reused from tag `vb-tinyasr-vi-v10`.

## Contents

| File | Description | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| `vi-vbot-v11-int8.tzf` | Fine-tuned Vietnamese Zapformer INT8 (PTQ v11) | ~68 MB | `dbf27177c60cdd8dc70bae3ab71befd15014ae3581aa48baf1431e132ca28298` |
| `vi-vbot-v11-qat.tzf` | Fine-tuned Vietnamese Zapformer INT4 (QAT v11) | ~39 MB | `a2fd22ac3939139480ab34b070c71e3b4fbb2b0cb41266d9a7b378617b238f49` |

## Evaluation Summary (Internal Benchmarks)

- Held-out real-call set A (`10` calls, `1,105` words) - `vi-vbot-v11-qat.tzf` reached `13.30%` raw / `13.02%` normalized WER; `vi-vbot-v11-int8.tzf` reached `13.76%` raw / `13.47%` normalized WER (vs `vi-base.tzf` `31.76%` raw / `31.56%` normalized).
- Unseen multi-tenant real-call set B (`20` calls, `3,162` words) - `vi-vbot-v11-int8.tzf` reached `17.77%` normalized WER; `vi-vbot-v11-qat.tzf` reached `18.53%` normalized WER (vs `vi-base.tzf` `27.77%`).
- `FLEURS vi_vn` test (`80` clips) - `vi-vbot-v11-int8.tzf` matched base at `5.27%` WER (`4.9%` clean, `5.7%` G.711, CPU RTF `0.0334`); `vi-vbot-v11-qat.tzf` reached `5.98%` WER (`5.3%` clean, `6.7%` G.711, CPU RTF `0.0376`).

## License

Base architecture and tokenizer derive from Apache-2.0 upstream artifacts (`dkaraush/tinyasr`, `TelegramMessenger/TinyASR`).
