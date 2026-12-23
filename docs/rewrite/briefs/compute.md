# Compute foundation brief

Own: src/kernels/** ; src/prefill/** ; src/dense/** ; src/spec/** ; src/model/** EXCEPT src/model/adapter.blood. Do not edit src/artifact, src/core, src/models, src/program, src/serve, src/engine, src/vision.

Read Basalt include/basalt/kernels/**, src/kernels/**, src/dense/**, src/spec/**, include/basalt/prefill/**, src/prefill/**, current Blood files in your dirs, and docs/rewrite/CONTRACTS.md.

Deliver:
1. Concrete CPU provider for basalt.kernels.Backend: bounded host buffer storage, allocate/release/upload/download/copy, stream ids, submit Launch executing every KernelKind (Matmul, QuantMatmul, Rope, Attention, Softmax, RmsNorm, Silu, Gelu, Gather, Scatter, Route, Sample), synchronize, available true for CPU-supported kinds. Expose a layer/provider (e.g. basalt.kernels.CpuBackend) plus pure function paths. Document provide/needs wiring; never leave an unprovided service requirement for CPU calls.
2. Complete dequantization/block decode for every DType in basalt.core.DType with correct block geometry and scale layouts: F32/F16/BF16, Q4_0/Q4_1/Q5_0/Q5_1/Q8_0/Q8_1, Q2_K..Q8_K, IQ1_S/IQ1_M/IQ2_XXS/IQ2_XS/IQ2_S/IQ3_XXS/IQ3_S/IQ4_NL/IQ4_XS, MXFP4/MXFP8/NVFP4/NVFP4_PLANES (matrix-plane row blocks/scales; not type-40 block geometry), Q1_0/Q2_0, TQ1_0/TQ2_0, F8_E4M3, EXL3 1..8 and EXL3R 1..8 bit-trellis/row formats. Match Basalt dequant/cpu kernels exactly; do not substitute approximate or silently reject.
3. Real numerical kernels in Blood: f32/f64 GEMM/GEMV and quantized GEMM/GEMV; RMSNorm/LayerNorm; softmax; SiLU/GELU/SwiGLU/clamp/SiTU-GLU; RoPE with interleaved M-RoPE axes and linear/YaRN scaling; causal/GQA/MQA/sliding-window/tree/ancestor-masked attention; MLA/DSA indexer top-k; GDN delta recurrence and short conv window; MoE router top-k/renormalize/lossy route flags; grouped expert FFN; sampler (temperature, top-k, top-p, min-p, typical, tfs, top-a, xtc, dynatemp, smoothing, repetition/presence/frequency penalties, logit bias, grammar mask, seeded RNG, stacked order, speculative rejection); logprobs.
4. Complete src/prefill planners and CPU prompt prefill routine; complete src/dense generic layer/session forward helpers; complete src/spec draft policy, suffix drafter, speculative verifier/controller including rollback hooks.
5. Tests with hand-computed golden values and roundtrips for every quant type and kernel family.

Return exact public APIs introduced and any genuine gaps.
