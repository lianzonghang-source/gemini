# AGENTS.md

## Cursor Cloud specific instructions

This repo is a small, dependency-light OpenAI-compatible proxy for the Google Gemini API. The
proxy logic lives entirely in `src/worker.mjs`; the files at the repo root (`node.mjs`, `deno.mjs`,
`bun.mjs`) and under `api/`, `netlify/` are thin per-runtime/host adapters around that worker.

### Services

There is a single service: the HTTP proxy. It exposes OpenAI-style endpoints
(`/v1/chat/completions`, `/v1/embeddings`, `/v1/models`) and forwards them to
`https://generativelanguage.googleapis.com`.

- Run (dev, Node, watch mode): `npm run dev` (uses `nodemon`). Plain start: `npm run start`.
- Listens on port `8080` by default; override with the `PORT` env var.
- Deno/Bun variants exist (`npm run dev:deno`, `npm run dev:bun`) but require those runtimes to be
  installed; the Node path is the default and only one guaranteed to work out of the box.

### Non-obvious caveats

- The Gemini API key is NOT read from the environment. It is taken from the incoming request's
  `Authorization: Bearer <key>` header and forwarded to Google. To exercise a real completion you
  must pass a valid key on each request, e.g.
  `curl localhost:8080/v1/chat/completions -H "Authorization: Bearer $GEMINI_API_KEY" -H "Content-Type: application/json" -d '{"model":"gemini-2.5-flash","messages":[{"role":"user","content":"hi"}]}'`.
- Hitting `/` (root) returns `404 Not Found` by design — this is expected, not a failure.
- With an invalid/missing key the proxy relays Google's `400 API_KEY_INVALID` response. Reaching
  that error still proves the full path (request transform -> forward -> relay) works; only the
  third-party key is missing.
- There are no tests and no linter configured (no eslint/test dependencies or config despite
  `eslint-disable` comments in `src/worker.mjs`). "Build" is a no-op — deployment just ships the
  source to a serverless host.
