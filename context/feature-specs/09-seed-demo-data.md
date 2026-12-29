# 09 — Seed Demo Data (Creadib Workspace + Samples)

## Goal
One `prisma seed` run makes a fresh database demoable: OWNER admin from ENV, Creadib workspace with rate cards + 12-item catalog, and 3 sample leads/proposals spanning pipeline stages.

## Context Needed
- `context/architecture-context.md`
- `context/data-model.md`
- `context/testing-standards.md`
- `context/security-standards.md`

## Touches
- `prisma/seed.ts` (replaces 01 stub; keeps its env-guard behavior), `prisma/seed-data.ts` (pure data constants), `test/seed/*.test.ts`
- No UI, no schema changes (uses existing tables via Prisma client directly in seed script only — seed is ops tooling, exempt from module-boundary rule; still import nothing from `src/app`)

## Depends-On
02, 07

## Design
None.

## Implementation
1. Guard (from 01, preserved): missing `SEED_ADMIN_EMAIL`/`SEED_ADMIN_PASSWORD` → non-zero exit naming vars, no partial writes (validate first, then transact).
2. Workspace (idempotent upsert by singleton-active rule): name `Creadib`, tagline "Interactive AI Scope & Proposal Builder", `primaryColor #4f46e5`, currency `IDR`, tax 1100 bps (PPN 11%), buffer 15, range −10/+20, payment terms 40 DP / 40 UAT / 20 Go-Live, contact email from `SEED_ADMIN_EMAIL` domain fallback `hello@creadib.com` (constant in seed-data, editable in settings), booking URL `https://cal.com/` placeholder string constant, `defaultTerms` ID text (short Indonesian T&C paragraphs in seed-data), `autoPublish=false`.
3. Rate cards (upsert by roleName): UI/UX Designer 2_500_000, Frontend/Next.js Engineer 3_500_000, Backend/AI Engineer 4_500_000, QA Engineer 2_000_000, Product Manager 3_000_000 IDR/day (Int minor).
4. Catalog (upsert by key, 12): `auth-rbac`(Auth & RBAC, 8d, MEDIUM), `multi-tenancy`(10d, HIGH), `admin-dashboard`(12d, MEDIUM), `payment-gateway`(10d, HIGH), `ai-rag`(15d, HIGH), `ai-agent-automation`(12d, HIGH), `whatsapp-notification`(4d, LOW), `email-notification`(3d, LOW), `pdf-reporting`(5d, MEDIUM), `client-portal`(14d, HIGH), `third-party-api-integration`(6d, MEDIUM), `analytics-dashboard`(7d, MEDIUM) — man-days stored tenths.
5. Samples (only when `SEED_DEMO_DATA=1`, default ON for dev seed; production first-seed sets it explicitly): 3 intakes → leads → proposals created through the same Prisma writes the app would make (tokens generated crypto, codes via the app's generator logic duplicated as a small local helper in seed — must match `CRD-YYYY-NNN` format; one `DRAFT`, one `SENT` with 2 views + 1 comment, one `APPROVED` with approval snapshot+hash computed exactly like 06). Leads at `NEW_LEAD` (score computed by importing crm scoring? Seed may import domain functions from `src/modules/crm-pipeline/domain` — seed is ops tooling, allowed; if import friction, recompute via same formula constants copied with a keep-in-sync comment + test asserting equality against domain function).
6. Idempotency: natural keys upsert; sample proposals keyed by fixed tokens derived from constants in seed-data (clearly demo-only tokens, NOT random — documented as demo credentials in README output, never seeded when `NODE_ENV=production && SEED_DEMO_DATA!=1`).
7. Output: prints workspace name, admin email, sample proposal links (localhost base from `BETTER_AUTH_URL`), counts. Never prints password. Package script `prisma.seed` wired (`"prisma": {"seed": "tsx prisma/seed.ts"}` — add `tsx` devDep if absent).

## Dependencies
`tsx` devDependency for seed execution (check 00 tooling first; use what's installed).

## Scope Limits
- No demo data beyond the 3 samples; no logo binary asset (settings upload covers it); seed never runs automatically in app startup (10 wires migrate only; seeding stays an explicit ops step).

## Design Reference
None.

## Check When Done
- Against `creadra_test`: `npm run prisma:seed` (or `npx prisma db seed`) twice → identical counts (1 workspace, 5 rate cards, 12 catalog, 3 leads/proposals, 1 owner); missing-env run exits non-zero with zero rows written.
- Approved sample's `snapshotHash` verifies with the 06 recompute helper (shared test); demo links from output return 200 on public proposal routes (API-level check in test, no browser needed).
- `npm test && npm run lint && npm run typecheck` exit 0 (seed files linted/typesafe).

## Commit and Push
1. Checks pass. 2. `npm test` green. 3. Lint+typecheck green.
4. Branch `feat/09-seed-demo-data` from `milestone/<slug>`. Commit: `feat(09): Creadib demo seed (workspace, rate cards, catalog, samples)`.
5. Push; tag `feat-09` on merge. Never force.

## Progress Tracker
- Move 09 → In Progress → Completed. Open Questions: engineer sets real seed credentials in `.env` (then this feature fully unblocks). Session Notes: one line — demo-ready data; deploy readiness next.
