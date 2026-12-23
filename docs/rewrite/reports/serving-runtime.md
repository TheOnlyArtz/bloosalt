# Serving runtime coordination / gaps

Implemented in owned paths: `src/engine/round_plan.blood`, `slots.blood`, `checkpoints.blood`, `src/program/serve/{lifecycle,protocol}.blood` and sibling tests. These are pure scheduling/checkpoint/protocol primitives, **not a complete runnable server**. Blood is unavailable, so none were executed or compiler-checked.

## Interface mismatches / outstanding integration

- CONTRACTS.md assigns `basalt.scheduler.Engine` to `src/scheduler` and `basalt.serve` to `src/serve`, whereas this phase explicitly assigns only `src/engine` and `src/program/serve` and forbids editing `src/serve`. Consequently these files use `basalt.engine` and `basalt.program.serve`; integrator must connect these to `basalt.scheduler` and HTTP's engine without introducing duplicate scheduler ownership.
- At writing, `src/model/dispatch.blood` did not exist. Thus model loading, running-state transfer, KV admission, draft/verify, image embeddings, grammar, and GPU tier hooks cannot be wired against confirmed dispatch signatures. The pure slot state transitions are not yet hooked into a model session; no claims of active continuous batching or speculative correctness.
- Protocol parser handles integer-token GEN/BGEN/SGEN plus simple control commands; Basalt's GENI/GENT, all sampling key-value fields, BWAIT/BYIELD, PROBE arguments, stats, disk cache, idle engine, and full DONE accounting still require implementation. Do not route HTTP requests through this parser until those contracts are complete.
- Checkpoint matching here matches only token prefixes and does not account for image keys, pending async saves or disk tiers; callers must not reuse checkpoints for prompts containing media until an image-aware key is integrated.
- `SamplingParams` in `basalt.core` has only eight fields; Basalt's richer sampler keys (tfs/typical/top_a/xtc/dynatemp/smoothing, bias and per-request grammar) require an extended per-request type or an agreed extra payload. `basalt.core.Result` does not carry logprob rows, which prevents faithful P-line reporting.
- This area does not own `src/scheduler`, `src/serve`, `src/model`, `src/http`, `src/vision` or `src/main`; these seams must be implemented by their respective owners, not silently claimed complete here.
