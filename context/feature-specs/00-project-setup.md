# 00 — Project Setup

## Goal
Stand up the Next.js 16 scaffold, tooling, folder contract, Docker/health/CI foundations, and DB wiring so feature 01 builds into a real project instead of a template. No product behavior lives here.

## Context Needed
- `context/architecture-context.md`
- `context/architecture-standards.md`
- `context/code-standards.md`
- `context/testing-standards.md`
- `context/data-model.md`
- `context/ai-workflow-rules.md`

## Touches
- `package.json`, `package-lock.json`, `next.config.*`, `tsconfig.json`, `postcss.config.*`, `eslint.config.*`, `vitest.config.*`, `playwright.config.*`
- `src/app/**` (root layout, globals.css, placeholder page, `api/health/route.ts`)
- `src/core/**` (empty barrel modules: db, errors/AppError envelope helpers, event-bus types stub, storage/rate-limit/notifications interfaces only — no behavior beyond health)
- `src/modules/*/index.ts` (empty public-API barrels for the 5 modules)
- `src/components/ui/**` (shadcn/ui init primitives only)
- `prisma/schema.prisma` (datasource only, no models yet), `Dockerfile`, `.dockerignore`, `.github/workflows/ci.yml`
- `test/helpers.*`, `e2e/smoke.spec.ts` (placeholder renders + health)

## Depends-On
none

## Design
Placeholder page only: centered "Creadra" wordmark + one line "Interactive AI Scope & Proposal Builder" using Inter token, light theme. No product screens (design-first prototypes land in feature 01+ via `/selcy-design full` gate).

## Implementation
1. Confirm seed commit exists (`AGENTS.md`, `context/`, `docs/prd.md` in git HEAD); if missing, commit `chore: seed SELCy context bundle` first. Never run an initializer against the root with overwrite/force.
2. Scaffold Next.js 16 + TS strict into `./.scaffold-tmp`, delete its nested `.git/`, copy app files into root merging `README.md`/`.gitignore`, never clobbering `AGENTS.md`, `context/`, `design/`, `docs/`, `.git/`. Delete `.scaffold-tmp`; verify protected paths intact.
3. Remove framework boilerplate (sample pages/assets/demo styles). Wire Tailwind + shadcn/ui init, CSS variables from `ui-context.md` (light values, `--primary: #191817`), Inter + JetBrains Mono via `next/font/google`.
4. Create PRD folder contract: `src/app/{(public),(dashboard),api}`, `src/core/{db,auth,ai,event-bus,storage,notifications,rate-limit,errors}`, `src/modules/{agency-config,discovery-intake,ai-scope-engine,proposal-studio,crm-pipeline}/{domain,application,infrastructure,presentation,index.ts}` (barrels only).
5. Prisma datasource from `DATABASE_URL`; `src/core/db` singleton client + transaction helper. Ensure db `creadra` reachable; test DB `creadra_test` via `DATABASE_URL_TEST` (create-if-absent is an ops note in README dev section, not app code).
6. `core/errors`: `AppError` hierarchy + envelope mapper per `error-handling.md`, with one unit test proving shape invariants.
7. `/api/health` route handler: pings DB (`SELECT 1`), returns envelope `{status:"ok"|"degraded", db:bool}`; never leaks connection strings.
8. Tooling: ESLint, `npm run lint`, `npm run typecheck` (`tsc --noEmit`), Vitest (`npm test` runs `test/`), Playwright smoke config. ESLint boundary rule (or documented manual check) flagging deep cross-module imports and Prisma imports under `src/app/**`.
9. Multi-stage `Dockerfile` (`node:22-alpine`, `output:"standalone"`, non-root runner, `HEALTHCHECK` hitting `/api/health`) + `.dockerignore`. CI `.github/workflows/ci.yml`: on push/PR to `main` + milestone branches — install, lint, typecheck, unit tests (test-DB-backed steps only if `DATABASE_URL_TEST` secret exists; otherwise unit-only with a named skip comment). README CI badge.
10. `.env.example` already exists: reconcile with `architecture-context.md` table (add `DATABASE_URL_TEST`, `STORAGE_LOCAL_DIR`); local `.env` stays gitignored. `README.md`: dev setup (PostgreSQL dev server, `npx prisma generate`, `npm run dev`), seed-admin env note.

## Dependencies
Framework initializer output per `node_modules/next/dist/docs/` (Next.js 16 APIs may differ from training data — read before coding). Packages installed only as needed for this slice: next, react, tailwindcss, @tailwindcss/postcss (per current shadcn init), prisma/@prisma/client, zod, lucide-react, vitest, @playwright/test, eslint stack. No AI/auth/PDF packages yet (features 01/04/06 add theirs).

## Scope Limits
- No product features, data models, auth, routes beyond placeholder + health — those are features 01+.
- No live deploy in this feature (Stage 5c: Dockerfile+health only; first live deploy deferred until demo-ready, engineer-triggered).

## Design Reference
None.

## Check When Done
- `npm run lint && npm run typecheck && npm test` exit 0; smoke unit test proves envelope invariants.
- `npm run build` exit 0; `npm run dev` serves placeholder at `http://localhost:3000` (curl 200, contains "Creadra").
- `curl -s localhost:3000/api/health` returns `ok:true` with db reachable against dev PG; with a deliberately broken `DATABASE_URL` in a subshell env it returns degraded/`ok:false` category `unavailable`, no connection string in body.
- `docker build -t creadra:00 .` succeeds; container run responds on `/api/health`.
- `git status` clean of `.env`; `git diff --name-status --diff-filter=D HEAD~1..HEAD -- AGENTS.md context/ design/ docs/prd.md` empty (protected paths untouched).
- Playwright smoke: `npx playwright test e2e/smoke.spec.ts` passes (placeholder visible at 390px width, no horizontal overflow).

## Commit and Push
1. All `Check When Done` passes. 2. `npm test` green. 3. `npm run lint && npm run typecheck` green.
4. Commit scaffold+cleanup as ONE commit on `main`: `feat(00): scaffold Next.js 16 project, tooling, Docker healthcheck`.
5. Push `main`. Never force push. (Repo: https://github.com/maulanaadib/creadra.git — already created/pushed; do not re-init or replace `.git/`.)

Rollback: tag `feat-00`; revert the single scaffold commit if the milestone branch must restart from seed.

## Progress Tracker
- Move `00-project-setup` Next Up → In Progress at start → Completed when checks pass.
- Open Questions: resolve seed-admin-credentials item partially (env names pinned); leave value-setting open.
- Architecture Decisions: record scaffold/tooling choices (Tailwind/shadcn wiring, test layout under `test/`).
- Session Notes: one line — scaffold done, next feature 01 (auth), design gate pending `/selcy-design full`.
