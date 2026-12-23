# Scheduler/engine/serve protocol brief

Own: src/engine/** ; src/program/serve/** ; src/serve/** EXCEPT src/serve/dialects/** ; may add src/scheduler/** aliases required by CONTRACTS.

Read Basalt src/program/serve/**, include/basalt/program/**, docs/architecture/{serving,batching,continuous}.md, current Blood files in src/engine, src/program/serve, src/serve, and CONTRACTS.

Deliver:
- Real basalt.scheduler.Engine (src/scheduler or contract namespace): holds loaded model+session(s) via dispatch; slots, request queue; absolute-position prompt chunking with prefill_chunk, decode_window loop, sampling/grammar/logit bias/stop/EOS, draft_begin/draft_end speculative verification and accept/reject, persistent checkpoints save/restore of KV+cells+running state, conversation cache RAM/disk, swap preemption, continuous batching multi-slot windows and round planning, admission refusal BWAIT vs ERR, cancellation/stall, event queue token/done/error/progress; start/submit/cancel/drain APIs.
- Engine command protocol in src/program/serve/protocol.blood matching Basalt commands.cpp/protocol.cpp: GEN, BGEN/BSTOP/BT/BDONE, framed GENI/SGENI/BGENI/GENT/SGENT/BGENT etc; parse fields/options and reject malformed/trailing safely; lifecycle start/stop/reload.
- src/serve wire/config/routing: full OpenAI/Anthropic wire JSON schemas/serializers, request parsing/validation, config v2 model entries/engine/server precedence, route IDs for all endpoints, SSE/event formatting, usage/totals/costs, auth/CORS/host checks, image/document/video content parts; wired to scheduler events.

Tests: multi-request scheduling, cancellation atomicity, checkpoint restore at positions, batch isolation, protocol parse/serialize, config/wire validation.
Return APIs and remaining external dependency needs.
