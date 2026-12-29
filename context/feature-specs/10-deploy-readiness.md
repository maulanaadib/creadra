# 10 — Deploy Readiness (Coolify/Dokploy Runbook + Startup Migrations)

## Goal
The milestone is deployable by an engineer on Coolify/Dokploy from the repo alone: container migrates on startup, health proves DB, docs state every ENV value and the way back.

## Context Needed
- `context/architecture-context.md`
- `context/architecture-standards.md`
- `context/security-standards.md`
- `context/error-handling.md`
- `context/data-model.md`
- `context/ai-workflow-rules.md`

## Touches
- `Dockerfile`, `.dockerignore`, `docker-entrypoint.sh`
- `docs/DEPLOY.md` (runbook), `README.md` (deploy section + CI badge already from 00)
- `.env.example` (final reconciliation), `.github/workflows/ci.yml` (if migrate/test-db steps need adjusting)
- `test/deploy/*.test.ts` (config assertions only — no live deploy in CI)

## Depends-On
09

## Design
None. (Deploy is engineer-triggered; no live deploy in this feature per Stage 5c.)

## Implementation
1. Entrypoint: `prisma migrate deploy` then `exec node server.js` (standalone output); migration failure → container exits non-zero with migration error visible (never serves half-migrated schema). Graceful shutdown: standalone Next handles SIGTERM; entrypoint uses `exec` so signals reach Node.
2. Dockerfile final check: builder runs `prisma generate` + `next build`; runner copies standalone + static + `prisma/` (migrations + schema needed by migrate deploy) + entrypoint; non-root user; `EXPOSE 3000`; `HEALTHCHECK` curl/wget `/api/health`; `.dockerignore` excludes `.env*` (except example), `.git`, `node_modules`, `test`, `e2e`, `design` ref HTML bloat allowed? Keep `design/` excluded from image (not served) — document.
3. `docs/DEPLOY.md` runbook: Coolify + Dokploy paths — create app from git repo/branch `main`, build pack Dockerfile, persistent volume for `STORAGE_LOCAL_DIR`, every ENV var from `architecture-context.md` with where to get it (generate `BETTER_AUTH_SECRET` via `openssl rand -base64 32`), set `BETTER_AUTH_URL` to final origin, run `prisma migrate deploy` (automatic) + one-off `prisma db seed` job with `SEED_ADMIN_*` + `SEED_DEMO_DATA=1` for demo, verify `/api/health`, custom-domain/TLS notes, rollback: redeploy previous `feat-<NN>`/git tag (image retains prior build), migration forward-fix rule (no down in prod without backup — expand/contract policy from `data-model.md`), backup PG before major migrations.
4. Production hardening checklist executed in config: `NODE_ENV=production`, Secure cookies automatic, console email warning awareness, AI key optional (mock) warning — DEPLOY.md states mock mode is dev-only behavior (banner-level: health endpoint reports `aiProvider:"mock"|"configured"` boolean only, no key data).
5. CI final: lint+typecheck+unit tests (Beta) on push/PR; integration/e2e remain local/dev-server runs documented (CI test-DB provisioning deferred — say so in DEPLOY.md Known Limitations; do not fake green).

## Dependencies
Docker locally for verification. No hosting API access required.

## Scope Limits
- No live deploy performed, no DNS/TLS provisioning, no registry publishing, no Vercel config (Docker primary per PRD).

## Design Reference
None.

## Check When Done
- `docker build -t creadra:10 .` and run with dev `DATABASE_URL` (subshell env, never baked): container logs show migrate deploy applied/nothing-pending, `GET /api/health` → `ok:true`, `aiProvider` field present and truthful for unset key (`mock`).
- Kill/restart container: same health green, data persists (external PG), entrypoint re-run is no-op-safe.
- Config tests: `.env.example` keys exactly match `architecture-context.md` table keys (test greps both); Dockerfile contains no `DATABASE_URL` default value / secret (security-scan clean).
- `docs/DEPLOY.md` exists and names every ENV var + rollback steps (grep check in test).
- `npm test && npm run lint && npm run typecheck` exit 0.

## Commit and Push
1. Checks pass. 2. `npm test` green. 3. Lint+typecheck green.
4. Branch `feat/10-deploy-readiness` from `milestone/<slug>`. Commit: `feat(10): deploy readiness — startup migrations, Docker hardening, runbook`.
5. Push; tag `feat-10` on merge. Never force.

## Progress Tracker
- Move 10 → In Progress → Completed. Architecture Decisions: migrate-on-startup + health contract. Open Questions: live deploy trigger/credentials when engineer schedules it. Session Notes: one line — milestone deployable; PR to main is next (orchestrator Stage 5).
