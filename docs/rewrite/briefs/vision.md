# Vision/video/media pipeline brief

Own: src/vision/** (may add encoder/decoder/mmproj files). Do not edit model dirs; expose clean functions for model/dispatch/server.

Read Basalt src/vision/**, include/basalt/vision/**, docs/running.md image/video, current Blood vision files.

Deliver real pure-Blood:
- Image decode: PNG (zlib inflate), baseline JPEG, PPM/PGM/PAM, RGB/RGBA/gray, EXIF orientation, bicubic/bilinear resize, normalize, alpha compositing (checkerboard/white), model-specific preprocessing for Qwen VL/FlashNext/27B, Gemma4, Qwen4, Inkling/Hy4/DeepSeek/ERNIE; patch rows and merged grids, M-RoPE 3D positions.
- Video: pure-Blood container probe (MP4/MKV/WebM boxes/EBML), frame extraction seam; FFmpeg ABI extern service typed errors and raw/PPM fallback; 2fps/default frame sampling, temporal patch rows (2-frame groups), budgets.
- mmproj loading from pack/GGUF, vision encoder forward (patch embed/conv, 2D RoPE/position tables, attention, norms, gated MLP, pooling/merger/projector) in pure Blood using kernels/dense; model-specific output rows/grid; dynamic staging hooks.
- Image source manager if upstream, cache/loan.
- Tests: tiny PNG/JPEG/PPM decode, resize/color/patch counts, position grid, tiny encoder forward, malformed media rejection, video frame selection.

Return APIs for model/dispatch/server.
