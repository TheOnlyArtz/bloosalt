# Model family brief (arch is supplied in the agent prompt)

Own ONLY src/models/<arch>/**.

Read Basalt src/models/<arch>/**, its include headers, docs/model-file and docs/models pages for the family, current Blood files under src/models/<arch>, docs/rewrite/CONTRACTS.md and current src/core, src/kernels, src/dense, src/artifact, src/spec, src/grammar APIs.

Mandatory deliverables:
- pub struct Model, pub struct Session, and EVERY contract function from CONTRACTS.md in namespace basalt.models.<arch>: load, make_session, decode_window, prefill_chunk, draft_begin, draft_end, save_cells, restore_cells, running_state, running_restored, expert_counts, plus all capability/info/room/vision/batch/session functions listed there.
- REAL numerical forward passes over loaded tensor weights using pure-Blood kernels/backend: embeddings, per-layer attention/GDN/MLA/DSA/HCA/KDA/mHC/hyper-connections/RoPE/M-RoPE/norms, MoE router/shared+routed experts top-k/clamp, dense FFN, output head/logits, sampling and speculative drafting/verification, KV/recurrent cache updates and rollback, checkpoints.
- Match Basalt tensor names, geometry validation, pack section layouts, quant forms, state reset at pos 0, slots/batching, context limits and model flags for every variant in this family.
- If shared artifact/API is incomplete, adapt within your dir against CONTRACTS; do not fake success or leave contract functions absent.
- Tests using tiny synthetic tensors and hand-computed forward/state results.

Return summary of implemented functions and genuine dependencies.
