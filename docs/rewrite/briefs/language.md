# Tokenizer/grammar/dialects brief

Own: src/program/tokenizer/** ; src/program/grammar/** ; src/program/forms/** ; src/serve/dialects/**.

Read Basalt src/program/tokenizer/**, src/program/grammar/**, src/program/{glm_forms,qwen_forms}.*, serve/models/*.py, serve/chat_template.jinja, current Blood files, docs/rewrite/CONTRACTS.md.

Deliver:
- Tokenizer load from pack/GGUF metadata: vocab, merges, token types, special tokens, draft vocab; GPT-2 byte encoder/decoder; BPE; SentencePiece/byte fallback; model pretokenizers for Qwen/Qwen4, Gemma4, DeepSeek/Llama, GLM, ERNIE55, Hy4, Inkling o200k; encode(text)->Vec<i32>, decode(ids)->str, special-token handling, stop/EOS detection, segment-aware encode, incremental detokenization; Unicode category/pretoken splitting with real tables/rules from Basalt (no silent ASCII-only fallback).
- Grammar: full GBNF parser (alternation, concatenation, quantifiers * + ?, optional, char classes/ranges, escapes, rule refs, recursion guards, literals, groups), stateful pushdown matcher over token ids, mask(guard, tokenizer)->Vec<f32>/logit mask per vocab, incremental accept/rollback, JSON object/array/string/number/bool/null grammar, JSON Schema -> GBNF conversion (types, properties, required, additionalProperties, enum, const, oneOf/anyOf, arrays, refs, limits), tool schema grammar; tests valid/invalid sequences.
- Chat dialects for all families: prompt rendering and reply parsing for Qwen/Qwen4/Qwen3.8, DeepSeek, Gemma4, GLM, Hy4, Inkling2, ERNIE55: system/user/assistant/tool roles, thinking/reasoning effort, tool call/result forms, stop strings, final answer extraction, JSON/XML tool call variants, streaming partial parse. Follow Basalt serve/models/*.py and forms.

Return APIs.
