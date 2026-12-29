# 01 — Auth & RBAC Foundation

## Goal
Engineers can log in via Better Auth, sessions resolve server-side, and every dashboard mutation is guarded by role (`OWNER`/`ADMIN`/`SALES`) before feature 02 adds workspace settings.

## Context Needed
- `context/architecture-context.md`
- `context/security-standards.md`
- `context/error-handling.md`
- `context/data-model.md`
- `context/testing-standards.md`
- `context/ui-context.md`
- `context/code-standards.md`

## Touches
- `src/core/auth/**`, `src/app/api/auth/**` (Better Auth handler), `src/app/(dashboard)/layout.tsx`, `src/app/(dashboard)/page.tsx` (shell home)
- `src/app/(public)/login/**` (or `(auth)/login` — pick one route group inside `src/app`, no other feature may invent another)
- `prisma/schema.prisma` (auth tables only), `prisma/migrations/*_init_auth*`
- `test/core/auth/*.test.ts` (integration), `e2e/auth.spec.ts`

## Depends-On
00

## Design
Login screen (email+password, error state, linkless minimal) + authenticated dashboard shell: sidebar/topbar with workspace name placeholder, nav items disabled-with-tooltip until their features land is NOT allowed — omit nav items whose features do not exist yet; shell shows user chip (name, role badge) + logout. Session-expired state routes to login with `?next=` return path sanitized to same-origin paths only.

## Implementation
1. Install `better-auth`; configure Prisma adapter with `User.role` enum `OWNER|ADMIN|SALES`; `BETTER_AUTH_SECRET`/`BETTER_AUTH_URL` from ENV. Mount handler at `src/app/api/auth/[...all]`. Cookies: HttpOnly, SameSite=Lax, Secure in production.
2. Migration `init_auth` per `data-model.md` (Better Auth tables + `role` default `SALES`).
3. `core/auth`: `getSession()` server resolver, `requireRole(...roles)` guard returning `unauthorized`/`forbidden` envelope errors, `requireSession` for pages (redirect to login).
4. Seed-admin source: `prisma/seed.ts` stub in this feature reads `SEED_ADMIN_EMAIL`/`SEED_ADMIN_PASSWORD`; if either missing → throw with a clear message naming both vars (never a default password); creates/updates one `OWNER` (idempotent upsert by email, never resets an existing changed password silently — skip password overwrite if user row exists). Full demo seed data is feature 09.
5. Login page + logout action; dashboard layout guard; role badge component in `core/auth/presentation` or app composition (not a module).
6. User management UI is OUT (feature 02 settings owns workspace; user CRUD deferred — see Scope Limits). This feature only proves roles via guard unit/integration tests with factory users.

## Dependencies
Better Auth current docs (check installed version's Prisma adapter API before coding). No other providers.

## Scope Limits
- No user-management screens, password reset email flow, social login, or MFA in v1.
- No workspace settings (02). Shell nav grows per feature.

## Design Reference
Screens: Login (#5), Dashboard shell (#6 partial). Build to `design/01-auth-rbac-foundation.md` + `design/01-auth-rbac-foundation-ref.html` (desktop 1360×900, mobile 390×844), produced by `/selcy-design full` and engineer-approved before implementation. Write the live-CSS compliance note to `docs/CHECK.md` before commit.

## Check When Done
- `npx prisma migrate dev` (against `creadra_test` in tests) creates auth tables; `npm test` integration: anonymous `requireRole` → `unauthorized`; `SALES` calling an `OWNER`-only guard → `forbidden`; `OWNER` passes.
- Seed: with `SEED_ADMIN_*` unset, `npx prisma seed` exits non-zero naming the missing vars; with test values set, creates exactly one OWNER; re-run is idempotent (one row, password unchanged).
- Browser/e2e: login with seeded test user lands on dashboard shell; logout returns to login; direct `/dashboard` visit while logged out redirects to login.
- `npm run lint && npm run typecheck && npm run build` exit 0.

## Commit and Push
1. Checks pass. 2. `npm test` green. 3. Lint+typecheck green.
4. Branch `feat/01-auth-rbac-foundation` from `milestone/<slug>` (orchestrator-created; locally: from `main` if no milestone branch exists yet). Commit: `feat(01): Better Auth foundation, RBAC guard, dashboard shell`.
5. Push branch. Never force. Tag `feat-01` on merge into milestone branch.

## Progress Tracker
- Move `01-auth-rbac-foundation` to In Progress → Completed.
- Open Questions: seed credentials value-setting still open until engineer fills `.env`.
- Architecture Decisions: record Better Auth route + guard API shape (`requireRole`) for all later features.
- Session Notes: one line — auth ready, next 02 ∥ 03 after design approval.
