# Core/artifact/vision remediation (agent 20)

Static changes only; Blood is not installed and no tests were executed. Read all three rewrite audits, integration contracts and Blood language/effects/testing/package/style references. Changes made in owned directories:

- `src/artifact/gguf.blood`: enforce Basalt's v3-only policy and reject malformed scalar, array and opaque metadata rather than silently coercing failures to zero/empty spans.
- `src/artifact/pack.blood`: reject zero/rank-invalid tensor dimensions, nonintegral contiguous GGML block rows, checked product overflow, and shape/byte mismatches for ordinary GGML tensors. EXL3 and NVFP4_PLANES need matrix-specific side-data layouts; their nonempty extent is checked but ordinary block geometry is deliberately **not** applied to them.
- `src/core/weights.blood`: route CPU materialization to the shared real dequantization implementation, check output element counts against tensor geometry; unsupported formats now fail explicitly via that decoder instead of incorrectly advertising materialization.
- `src/core/pooled_kv.blood`: refuse reservation beyond configured capacity without mutating pool/session; reject invalid trims. Existing test covers refusal atomicity.
- `src/vision/preprocess.blood`: fix P6 PPM header cursor propagation (width/height/maxval were previously all parsed from the same offset); add comment/unequal-dimension regression in `src/vision/preprocess_tests.blood`.
- `src/core/weights_tests.blood`: add Q4_1 scale/minimum block fixture.

Outstanding integration issues: `basalt.kernels.dequantize` still rejects IQ, EXL3, EXL3R, NVFP4_PLANES and several K-types; complete row/side-scale kernels must be supplied by kernel owner before loading these weights. EXL3/plane tensor extents require dedicated matrix-aware validation. JPEG/PNG decoding, video demux, vision encoder and session embedding hooks are not present; image session calls must not advertise support. Backend service implementation, complete tiered expert fetch, and end-to-end model forward/serving remain blocked at other ownership seams. No claim of runnable inference or complete remediation is made.
