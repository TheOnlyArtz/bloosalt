# Artifact/runtime/vision foundation brief

Own: src/artifact/** ; src/core/** EXCEPT types.blood/error.blood/log.blood (may add new core files; edit existing core files if needed for API consistency) ; src/platform/** ; src/ngram/** ; src/vision/**.

Read Basalt include/basalt/artifact/**, src/artifact/**, include/basalt/core/**, src/core/**, src/platform/**, src/ngram/**, src/vision/**, current Blood files, and docs/rewrite/CONTRACTS.md.

Deliver real implementations:
- GGUF v2/v3 reader: all KV scalar types, strings, nested arrays, architecture/geometry metadata, split.* shards, full validated tensor directory; .basalt v2 64KiB header, named sections, SHA-256 verification, section slicing, metadata JSON, tensor extraction; GGUF shard and pack section support for dense/gguf/experts/experts.layout/engram/vision/mmproj/mtp/dflash2/dspark/dense_i8/hc_fp8/head_i8/draft_vocab.
- WeightStore/Tensor materialization for every supported DType using basalt.kernels dequant/quant APIs; zero-copy views where possible; rank/shape/rows/bytes/row-geometry checks, side scales, expert blob slicing, file/RAM/pinned/VRAM tier backing, loader plans.
- Platform storage/file/memory/process/affinity/system primitives with std.sys services and typed FFI seams only where needed.
- ExpertTier full behavior: homes, slots, LRU/dynamic dormant, promotions/evictions, peer/RAM/file, adaptive profile, routing counters; KvPool/PooledKv/ElasticKv; exact slots; conversation cache/store/checkpoint transfer serialization of KV + recurrent state; PLE/Engram reader direct/ram, LRU row cache, inflight bound.
- Vision: image decode (PNG with zlib/inflate, baseline JPEG, PPM/PGM/PAM, alpha/compositing), EXIF orientation, resize bicubic/bilinear, color convert/normalize, model-specific preprocessing and patch grids (Qwen VL/FlashNext/27B, Gemma4, Qwen4, Inkling, Hy4, DeepSeek/ERNIE as applicable), M-RoPE 3D positions; video container probe/frame sampling/FFmpeg typed seam with raw/PPM fallback; mmproj loading and pure-Blood vision encoder forward (patch embed, 2D RoPE, attention, norms, gated MLP, pooling/projection) using kernels; image source handling.
- Tests for corrupt/truncated data, tensor geometry, tier behavior, checkpoint roundtrip, image decode/resize/patch/position and tiny encoder forward.

Return exact APIs and genuine seams.
