# mempalace-server — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| real API | OpenAI (OpenAI-compatible API) | optional embedding API (`EMBED_API_URL` pointed at OpenAI) or optional chat extractor (`LLM_API_URL` pointed at OpenAI) | unclear | unclear | optional (not the default) | `EMBED_API_KEY` or `LLM_API_KEY` (env names; key kind: an OpenAI API key; vault item unclear) | unclear (the route needs a key; the token-less default is the Ollama row) |
| real API | Ollama (`http://localhost:11434/v1`) | default embedding API (`embeddinggemma`); also the `ollama` chat provider | unclear (self-run local server, no account named) | unclear | live (default route) | none (`LLM_API_KEY` is empty for local servers) | the default route itself: localhost, no key |
| real API | LM Studio, LocalAI (OpenAI-compatible) | named as supported embedding and chat endpoints | unclear | unclear | optional (not the default) | unclear (depends on the server) | unclear |

## Where this came from

- OpenAI named as a supported provider: `README.md:43-44` ("works with any OpenAI-compatible API (Ollama, LM Studio, LocalAI, OpenAI, …)"); `README.md:324` (`openai` option, "OpenAI, LM Studio, LocalAI, Ollama's compat layer")
- OpenAI as the embedding example: `core/config/config.go:21` (`EMBED_API_KEY`, "optional, e.g. for OpenAI")
- Embedding default (local Ollama): `core/config/config.go:20` (`EMBED_API_URL` default `http://localhost:11434/v1`); `README.md:72` ("The default config expects Ollama with the `embeddinggemma` model"); `README.md:288`
- Chat key and URL: `core/config/config.go:61` (`LLM_API_URL`, no default), `core/config/config.go:62` (`LLM_API_KEY`, "optional (empty for local servers)"); `README.md:299-300`
- Chat protocol default: `core/config/config.go:60` (`LLM_PROVIDER` default `openai`). Note: the protocol defaults to `openai`, but `LLM_API_URL` has no default, so no outside host is reached by default.
- LM Studio and LocalAI: `README.md:44`; `README.md:325`; `core/config/config.go:19`

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
