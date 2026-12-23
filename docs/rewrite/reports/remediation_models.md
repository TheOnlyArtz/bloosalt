# Model remediation (agent 22)

Static review only; Blood is not installed and was not executed. Read the language/traps/errors/style/effects/testing/packages references and all three audits plus CONTRACTS.md.

## Changed

- Added `src/models/{qwen4exp,qwen35,hy4flash,inkling2}/model.blood`: public `Model`/`Session` types now satisfy the adapter's type references; loads validate architecture, model geometry, matching embedding/output tensor shapes and slot bounds before retaining an artifact. Qwen4Exp selects compiled Flash/MoE/A3B shapes from metadata, Inkling validates visit schedule and BF16 heads, and Hy4 validates its four-stream MLA layout.
- Added Qwen35 GGUF and pack JSON integer-array reading for M-RoPE sections/recurrent flags, with truncation/noninteger rejection and fallback when the recurrent mask is absent. Added `src/models/qwen35/model_tests.blood` fixtures for both representations and malformed arrays.
- DeepSeek41 now validates its embedding and output tensor dimensions before accepting a pack.

## Unresolved contract blockers — do not advertise inference

These loaders and sessions are **not a working forward pass**. No architecture in `src/models/**` currently implements the contract's `decode_window`, `prefill_chunk`, draft reconciliation, persistence/checkpoint serialization, expert tiering or vision embeddings. The new session vectors are storage declarations, not populated KV/recurrent caches. All eight architectures still need numerical layer loops and tensor materialization against real artifacts; the `src/model/dispatch.blood` dispatcher and scheduler must not assume these operations exist. GPU kernels remain outside this area. No successful generation or model parity is claimed.

Qwen35's metadata reader handles GGUF unsigned/positive integer arrays and pack JSON integer arrays; signed negative array entries are rejected. GGUF boolean arrays are validated; JSON boolean arrays currently need conversion before use. Several original pack variants omit `output.weight` when heads are tied: these loaders currently fail closed rather than synthesizing tied logits. The four preexisting family loaders still do not validate their complete per-layer tensor inventory. Qwen4Exp shape identification uses static geometry and needs verification against the original per-model variant metadata (a 40-layer, 2048-width artifact is disambiguated by indexer width). Hy4's pack geometry must be published using the `hy4flash.` prefix by the artifact seam. No tests were run; Blood toolchain unavailable by requirement.
