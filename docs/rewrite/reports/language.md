# Language-area integration and correctness report

Files implemented under `src/program/{tokenizer,grammar,forms}` and `src/serve/dialects` (the requested ownership paths; namespaces match CONTRACTS). No Blood compiler is installed or run.

**Not complete / do not advertise as production-ready:**
- Tokenizer currently merges entire ordinary segments instead of applying model-specific Unicode pre-tokenizer patterns. Consequently Qwen3.5, GLM, o200k, JOYAI, DeepSeek and Gemma token IDs can differ from Basalt. SentencePiece character initialization and U+2581 normalizer are partial. GGUF metadata-only tokenizer loading (without pack sections), draft-vocabulary loading, escaped JSON vocabulary keys, cuts within a segment, and incremental detokenization remain absent. Pack section location/naming must be verified against the artifact agent's pack parser. A pack's `tokenizer.json` uses `pre` but does not record `ignore_merges`; it must be derived from GGUF tokenizer metadata or architecture.
- Grammar guard handles exact literal alternations only. It rejects all other GBNF rather than enabling unsafe masks; no general GBNF productions, repetitions, character classes, JSON-schema lowering, tool-schema rules, Unicode incremental validation, or refusal rules. `Guard.accept` retains a tokenizer by value because the CONTRACTS signature does not supply one; callers must pass a mutable guard and initialize it with the same tokenizer used by `mask`.
- Dialect renderer and Qwen completed-reply parser cover only basic text. Real Qwen4 encoder, original family templates, tool call variants, streaming parsing and reasoning effort mapping are not yet ported. Stop strings for some families need comparing with checkpoint/config values.
- Tests are reading-only fixtures; neither compilation nor runtime validation was possible. The parent `package.blood` must include these source paths and std JSON dependencies; only its owner may edit it.

Integration should refuse grammar forms outside the supported literal subset, and must not claim tokenizer parity, reliable sampling, or model-compatible HTTP serving until these issues are resolved.
