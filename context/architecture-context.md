# Architecture Context

## Stack
| Layer | Technology | Role |
| --- | --- | --- |
| Framework | Next.js 16 (App Router) + TypeScript `strict` | Server Components default; Server Actions/Route Handlers for mutations; `output: "standalone"` |
| UI | Tailwind CSS + shadcn/ui + Lucide + Recharts | Responsive UI; dynamic primary color from `agency-config` |
| Database | PostgreSQL 16 + Prisma ORM | Dev: self-hosted server (`.env` `DATABASE_URL`); prod: self-hosted PG. Tests: `creadra_test` DB on same server |
| Auth | Better Auth (Prisma adapter) | `/dashboard/*` RBAC `OWNER`/`ADMIN`/`SALES`; prospects via unguessable tokens |
| AI | Vercel AI SDK (`ai`) + OpenAI-compatible provider | `AI_BASE_URL`/`AI_API_KEY`/`AI_MODEL` via ENV; output Zod-validated; dev: mock provider when key empty |
| PDF | `@react-pdf/renderer` (server-side) | No headless Chromium |
| Storage | Pluggable adapter (`STORAGE_DRIVER=local\|s3`) | Local volume default; S3-compatible optional |
| Email | Adapter interface; `console` in dev, Resend/SMTP in prod | Proposal-ready/comment/approval notifications |
| Rate limit | PostgreSQL-backed limiter adapter | All public AI endpoints |
| Deploy | Multi-stage Dockerfile (`node:22-alpine`), Coolify/Dokploy primary | `GET /api/health` checks PG connectivity |
| Test | Vitest (unit/integration), Playwright (e2e) | See `testing-standards.md` |

## System Boundaries
- **Public web**: `/` wizard, `/scope/[sessionToken]`, `/p/[proposalToken]` — unauthenticated, token-gated, rate-limited, honeypot-guarded.
- **Dashboard**: `/dashboard/*` — Better Auth session + RBAC guard on every read/mutation.
- **AI boundary**: only `core/ai` calls the LLM provider; only `ai-scope-engine` consumes its structured output.
- **Outbound**: email adapter + HMAC-signed webhooks (`X-Creadra-Signature`) to configurable URL.
- **Storage boundary**: uploads only via `core/storage`; public URLs only for agency logo assets.

## Storage Model
- PostgreSQL is the system of record; Prisma migrations own schema (`prisma/migrations`).
- Module DB ownership: each module queries only its own tables; cross-module links are foreign-reference IDs, no cross-repository joins (composition layer aggregates).
- Money: `Int` minor units (IDR = rupiah, USD = cents) + `Int` basis points for percentages. Never float.
- Files: local volume under `STORAGE_LOCAL_DIR` (default `./uploads`, gitignored) or S3-compatible bucket; DB stores key/URL only.

## Auth and Collaboration Model
- Better Auth owns `User`/`Session`/`Account`/`Verification`; `role` ∈ `OWNER`/`ADMIN`/`SALES` on `User`.
- Prospects never log in: `sessionToken` (intake) and `publicToken` (proposal), ≥21 chars from `crypto.randomBytes`/`nanoid`.
- Collaboration is async via proposal comments + lead activity timeline; no realtime transport in v1 (polling for AI job status).

## Invariants
1. LLM output never sets a final price; only `pricing-calculator.ts` (pure function) computes money.
2. No deep cross-module imports; cross-module access only via `modules/<m>/index.ts` or `core/event-bus` (lint-enforced where feasible).
3. No Prisma queries in `src/app/**`; app layer only validates session, calls use-cases, renders.
4. Approved proposals are immutable; approval stores full JSON snapshot + SHA-256 + UTC timestamp + IP + user-agent.
5. Every public AI endpoint is rate-limited per IP and honeypot-guarded; intake data survives AI failure.
6. Secrets come from ENV only; `.env` is gitignored and never logged.

## Environment Variables
Dev values live in local `.env` (gitignored). Production values live on the Coolify/Dokploy dashboard, never in the repo. Missing prod value = `not provisioned yet`, never blank.
| Variable | Purpose | Dev value | Production value |
| --- | --- | --- | --- |
| `DATABASE_URL` | Prisma PG connection | self-hosted dev server, db `creadra` | self-hosted PG, db `creadra` |
| `DATABASE_URL_TEST` | Integration/e2e test DB | same server, db `creadra_test` | n/a (CI secret if CI DB used) |
| `BETTER_AUTH_SECRET` | Session signing | generated locally | dashboard secret |
| `BETTER_AUTH_URL` | Public base URL | `http://localhost:3000` | deployed origin |
| `AI_BASE_URL` | OpenAI-compatible endpoint | `https://api.openai.com/v1` (unused while mock) | provider endpoint |
| `AI_API_KEY` | LLM key | empty → mock provider | dashboard secret |
| `AI_MODEL` | Model name | `gpt-4o-mini` (mock ignores) | chosen model |
| `EMAIL_PROVIDER` | `console\|resend\|smtp` | `console` | `resend` or `smtp` |
| `RESEND_API_KEY` | Resend key | not provisioned yet | dashboard secret |
| `SMTP_URL` | SMTP endpoint | not provisioned yet | dashboard secret |
| `EMAIL_FROM` | Sender identity | `Creadra <noreply@creadra.app>` | verified sender |
| `AI_ADAPTIVE_QUESTIONS_PER_IP_PER_HOUR` | Public AI abuse cap | `5` | same unless tuned |
| `AI_SCOPE_GENERATIONS_PER_IP_PER_HOUR` | Public AI abuse cap | `2` | same unless tuned |
| `STORAGE_DRIVER` | `local\|s3` | `local` | `local` (Coolify volume) or `s3` |
| `STORAGE_LOCAL_DIR` | Local upload root | `./uploads` | persistent volume path |
| `SEED_ADMIN_EMAIL` | Seed OWNER email | engineer-set in `.env` | set once at first seed, then rotate |
| `SEED_ADMIN_PASSWORD` | Seed OWNER password | engineer-set in `.env` (never committed) | dashboard secret at first seed |

## Service level targets
| Service | SLO | Window | Error budget | Who spends it |
| --- | --- | --- | --- | --- |
| Web app (non-AI pages) | 99% of requests succeed within 800 ms (p95) | 28 days, once deployed live | ~7 h downtime-equivalent per window | Feature deploys |
| AI generation job | none yet (tier: Beta, pre-launch) — measure p50/p95 latency + failure rate in `AiUsageLog` first, set number before public launch | — | — | Provider/key changes |
Rules: one number per service; budget is permission to ship — spent budget means reliability work next, not features.

## Production Readiness Targets
| Surface | Target / Policy | How verified |
| --- | --- | --- |
| Observability | Structured logs (no PII/secrets), `/api/health` DB check, console email in dev | `/selcy-check verify`, `/selcy-deploy` |
| Performance budget | Public LCP ≤2.5s target; list pagination capped; AI progress shown <5s (stepped status) | `/selcy-check verify` |
| Accessibility | WCAG 2.1 AA: keyboard, labels, focus, contrast ≥4.5:1, usable at 390px | `/selcy-check verify` |
| DB migrations | Expand/contract additive-first; down script or forward-fix plan per migration | `/selcy-deploy` rollback audit |
| Feature flags | Kill switches via ENV for `allowProspectToggle` (workspace-level) and AI mock/provider; tested OFF path where built | Feature specs 04/05 |
