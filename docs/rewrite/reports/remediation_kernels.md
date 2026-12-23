# Kernels / dense / speculative remediation (agent 21)

Static changes only; Blood is not installed, so no compiler or runtime validation was performed.

- `src/dense/forward.blood`: avoid empty-KV 0/0; apply decay before GDN delta prediction (the nonzero-state case); add validated, explicit rotary axis mapping for callers with Qwen3.5 interleaved sections. Existing `mrope` remains a contiguous-axis legacy helper; model forwards must call `mrope_with_axes` with `qwen35.rope_axes`.
- `src/kernels/sampler.blood`: reject empty or nonfinite sampling configuration and zero/nonfinite post-filter mass; add top-k/nucleus regressions. `src/kernels/backend.blood`: `cpu_capable` no longer falsely advertises a nonexistent Backend provider. Standalone pure helpers still work without the service.
- `src/model/multi_gpu.blood`: normalize positive explicit shares, fall back to equal shares for invalid bandwidth inputs, avoid division by zero for zero peers and constrain split cuts to leave one layer for every downstream card.
- `src/spec/controller.blood`: implement standalone linear speculative accept/reject via target/draft probability ratio, residual draw on rejection and target bonus draw after full acceptance, with row/count checks. This is a pure verifier, not connected to model rollback/checkpointing. Add acceptance/rejection regressions.

**Still blocking:** the Backend service has no CPU provider, GPU FFI is absent, most quant formats cannot be materialized, prefill has no layer execution, family forwards / tensor loading and `model/dispatch.blood` are absent or incomplete. The verifier cannot safely mutate or restore a model session until family save/restore and dispatch exist. No claim of complete inference or GPU capability. Work in `src/models/**`, `src/core/**`, `src/program/**` and scheduler/HTTP belongs to other agents. These are integration issues rather than silently successful operations.
