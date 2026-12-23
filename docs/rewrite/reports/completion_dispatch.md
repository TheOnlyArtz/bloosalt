# Dispatch integration (static review; Blood not installed or run)

Added `src/model/dispatch.blood`: architecture metadata/alias resolution; typed load admission; paired-model/session decode and prefill (mismatch is `InvalidConfig`); session checkpoint and recurrent-state transfer; draft hooks; real per-family window queries, counters, and cache byte queries where implemented. Scheduler's existing `basalt.model.*` references now have callable dispatch definitions. Added sibling alias/admission tests.

Public API: `load`, `make_session`, `decode_window`, `prefill_chunk`, `save_cells`, `restore_cells`, `running_state`, `running_restored`, `draft_begin`, `draft_end`, `draft_capacity`, `max_window`, `max_verify_window`, `window_limit`, `own_window`, `expert_counts`, `kv_bytes`.

Blocking gaps: Hy4Flash and Ernie55 have no session forward, Qwen4Exp has no checkpoint and is refused at load; none are represented as runnable. Family APIs still lack most contracted batch, KV room, image, low-memory and scheduling hooks. Draft capacity is zero pending an attached verifier. `src/http` does not exist, CLI still declines to generate, and sampler/quant/vision constraints remain. CPU Backend provider exists in `src/kernels/cpu_backend.blood`, but end-to-end model-pack generation and HTTP transport cannot be verified without completing those areas. Tests and compilation were not run.
