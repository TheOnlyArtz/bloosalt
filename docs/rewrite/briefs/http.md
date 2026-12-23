# HTTP API server brief

Own: src/http/** ; src/serve/api/** ; src/serve/server.blood and new src/serve files except dialects; may extend existing wire/config/routing.

Read C:/Users/User 1/Downloads/blood/pkg/http/README.md, examples/llm-gateway, current src/serve files, Basalt serve/*.py and docs.

Deliver:
- basalt.http.serve / server layer bound to host:port via pkg/http: config host/port, loopback default, listen/render routes, body limits, API key, CORS, allowed hosts, error status JSON; handlers wired to scheduler Engine events and SSE streaming.
- OpenAI: POST /v1/chat/completions, /v1/completions, /v1/responses, GET /v1/models; Anthropic POST /v1/messages; /health, /api/health, /metrics, /v1/status, /v1/vram, /v1/load, /v1/unload, /v1/reload, /v1/lend, /slots, /api/pricing, /api/totals, tokenizer endpoints if upstream; minimal frontend/status page.
- Full validation and response serialization: messages/content parts (text/image_url/video/document), tools/tool_choice, response_format json_schema/json_object, grammar, sampling params incl optional samplers, max_tokens, stop, seed, logprobs/top_logprobs, stream chunks + [DONE]/SSE events, reasoning/thinking, tool_calls deltas, finish_reason, usage/cost/totals, session headers and slots. Map typed errors to correct HTTP 400/401/403/404/413/422/429/500/503. Cancellation on disconnect/timeout.
- Tests for request/response/stream/error/auth/config.
No stubs; unsupported upstream features return explicit typed 400/501 with reason. Return APIs.
