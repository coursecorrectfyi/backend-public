# Agent guide: CourseCorrect API (`backend-public`)

For AI coding agents working in this repo (Claude Code reads it through `CLAUDE.md`). Humans: start at
[README.md](README.md).

## What this is

The CourseCorrect API: Hono on Node.js, TypeScript (`"type": "module"`, so imports use `.js` extensions), Drizzle ORM
on Postgres 18 with pgvector, pg_trgm and fuzzystrmatch. It serves:
- hybrid course search;
- the Cora chat (Gemini 2.5 Flash, SSE);
- AI insights (Gemini or Groq);
- Firebase-based auth and saved courses.

Batch jobs (embeddings, insights, search vocabulary, chat-usage retention) share the code and run as Cloud Run Jobs.

## Read before changing things

| Area | Doc |
|---|---|
| API contract, errors, rate limits, changelog | [docs/api.md](docs/api.md) |
| Search: how it works, knobs, tests, tuning | [docs/search.md](docs/search.md); the why: [docs/search-decisions.md](docs/search-decisions.md) (D1–D20) |
| Deploy, migrations, abuse limits, client IP | [docs/deployment-gcp.md](docs/deployment-gcp.md) |
| Running it in production | [docs/operations.md](docs/operations.md), [docs/monitoring.md](docs/monitoring.md) |
| Insights on demand | [docs/insights-on-demand.md](docs/insights-on-demand.md) |
| Open work | [docs/backlog.md](docs/backlog.md), README "To do" |
| Search evaluation harness | [eval/search/README.md](eval/search/README.md) |

## Commands

```sh
npm test            # whole suite; no database, credentials or network needed
npm run typecheck   # src/, test/ and eval/ (Vitest doesn't type-check)
npm run build       # what CI also runs
```

CI (`.github/workflows/ci.yml`) runs `npm ci`, build, typecheck, tests and a gitleaks scan of the full history.
Run build, typecheck and tests before saying a change is done.

## How the tests work

- Every production dependency is faked in-process (`test/setup.ts`):
  - Postgres is **PGlite** with the real migrations, so SQL, triggers and pgvector really run;
  - Vertex AI, Gemini, Groq and Firebase have fakes in `test/fakes/`;
  - global `fetch` throws.
- **Known bugs** are written as `it.fails(...)` with a `KNOWN BUG` comment; when fixed, change them to `it(...)`.
  List them with `grep -rn "KNOWN BUG" test/`.
- Tests must be deterministic: fixed ids where ties matter, `ef_search` above the row count when forcing HNSW
  ([docs/search.md, Tests](docs/search.md#tests)).
- Search behaviour is pinned by golden queries (`test/api/search-golden.test.ts`), which assert positions, not exact
  orders.

## Invariants: don't break these

- Every user-facing query on `learning_resources` includes `is_active = true`. Soft-deleted resources never appear in
  search, details or chat.
- Every paid AI call has a ceiling: input caps, an output and thinking budget, daily limits, and the `CHAT_MODE`
  switch. A new AI feature needs the same before it ships.
- Logs never contain search text, chat text or visitor identity. IPs are stored only as daily keyed hashes.
- Vector parameters are passed **uncast** (D2): a `::halfvec` or `::vector` literal can silently skip the index.
- HNSW queries that need more than 40 rows set `hnsw.ef_search` (`SET LOCAL`) at least as high as the row count.
- Client IP comes from `TRUST_PROXY_HOPS` rules and the trusted relay (`src/lib/client-ip.ts`, `src/lib/relay.ts`).
  Don't read `X-Forwarded-For` directly.
- Schema changes: edit `src/db/schema.ts`, run `npx drizzle-kit generate`, review the SQL. Migrations are applied by
  hand before the release that needs them, and must work with the version still running.

## Rules for agents

- **This repo is public.** No deploy values (real URLs, project ids beyond the docs' placeholders, emails), secrets or
  business data. Production values live in a private ops repo and are injected at deploy.
- Update the docs in the same change when behaviour changes (API changelog in `docs/api.md`).
- Docs state the current behaviour. History belongs in the changelog or git.
- Don't run deploys, migrations against real databases, or cloud CLIs. Hand those to the maintainer.
