# Runtime caches and n-gram integration status

Implemented pure Blood policy homes, placement, bounded admission counters, pool byte accounting, grouped cell backing admission/trim and a validated in-memory PLE row reader with zero fill and page/row hit counters. Tests are seeded deterministic fixtures. Blood is unavailable: none were compiled or executed.

## Unresolved contracts and fidelity gaps

- The `basalt.core` contract does not publish an allocation/stream mapping interface for device virtual memory. `PooledKv` currently accounts CPU-side mapped bytes and does not map GPU pages, zero new pages, maintain stable device pointers, or save/restore cells. CUDA mapping requires the Backend's typed command seam and integration with scheduler state. Do not wire this as a functional GPU KV cache yet.
- The PLE reader currently takes validated pack bytes, and therefore direct mode is logical 4-KiB page accounting rather than genuine OS direct I/O or asynchronous tickets; the original worker, max-inflight enforcement, hold/lock and keepalive are not ported. An artifact-backed ranged read API with async completion is needed; do not report this as true direct-file reading.
- Tier policy and counters are implemented, but ExpertTier currently has no allocated copy slots or transfer hooks. Its promotion requires an existing evictable resident copy, and will not work on a fresh tier. Expert rank loading, file reads, shared CPU pool, peer assignment, adaptive routing, layer weights, bus timing, and device placement are outstanding.
- Conversation RAM/disk serialization, atomic writes, checkpoint transfers, graph metadata, and other assigned modules remain outstanding. These files were not fabricated as placeholders. This area cannot be considered a complete Basalt rewrite.
- PooledKv uses synchronized mutable references to the pool at call sites; the serving scheduler must supply the lock for concurrent admission. Check `KvPool`'s scope and avoid racing admission.
