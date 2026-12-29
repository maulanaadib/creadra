# 03 — Discovery Intake (Public Guided Wizard)

## Goal
A prospect with no login completes the 5-step guided wizard, progress survives a refresh/close (localStorage + server `sessionToken` from Step 3), and a completed intake is persisted ready for AI generation (04) and CRM (07).

## Context Needed
- `context/architecture-context.md`
- `context/architecture-standards.md`
- `context/security-standards.md`
- `context/error-handling.md`
- `context/data-model.md`
- `context/ui-context.md`
- `context/testing-standards.md`

## Touches
- `src/modules/discovery-intake/**` (domain schemas, application use-cases, infrastructure Prisma repo, presentation wizard, `index.ts`)
- `src/core/rate-limit/**` (PG-backed limiter realization), `src/core/event-bus/**` (real in-process bus: typed payloads, sync/async listeners)
- `src/app/(public)/page.tsx`, `src/app/(public)/scope/[sessionToken]/page.tsx`, `src/app/api/intake/**` (adaptive-questions placeholder route is 04 — this feature's route returns fixture questions, see Scope Limits)
- `prisma/migrations/*_discovery_intake*`, `test/modules/discovery-intake/*.test.ts`, `e2e/intake.spec.ts`

## Depends-On
01

## Design
Wizard (#1): progress indicator (Step n of 5), visual project-type cards (SaaS Web App, AI Agent/Automation, Internal ERP/Dashboard, Client Portal, E-Commerce/Marketplace, Custom), industry input; Step 2 problem textarea (min 30 chars counter), target users, current tools; Step 3 adaptive questions (chip quick-pick + free text, skip ≤2, skip counter visible); Step 4 budget tier chips (ranges rendered from workspace currency — display-only presets, stored as tier key), target launch, priority trade-off; Step 5 identity (name, business email, company, WhatsApp optional). Honeypot field invisible to humans. Resume banner when localStorage draft exists.

## Implementation
1. Migration `discovery_intake` + `rate_limit_windows` per `data-model.md`. Enums: `projectType` as named in Design, `priorityMode FAST|CHEAP|COMPLETE`.
2. Wizard state machine in presentation (client): autosave draft to `localStorage` key `creadra.intake.draft.v1` on every change; at entry to Step 3 POST creates `IntakeSession` (returns `sessionToken`), subsequent steps PATCH by token; refresh at any later step restores from server by token in URL `/scope/[token]`.
3. Server use-cases (Zod): `startSession`, `saveStep(token, stepInput)`, `completeIntake(token, identity)` → status `COMPLETED`, emits `intake.completed` on event-bus (typed payload: intakeSessionId + snapshot fields). Validation: problem ≥30 chars trimmed; email format; WhatsApp optional loose format; budget tier must be a known key.
4. Rate limiter (`core/rate-limit`): `consume(key, limit, windowSec)` PG-backed; applied to session-create (generous: 30/min/IP) — the strict AI caps (5/2 per hour) are enforced in 04 at provider-calling routes. Honeypot: hidden field `website_url`; non-empty → silent drop with `ok:true` fake success, no session created.
5. Adaptive questions in THIS feature: deterministic fixture generator (3 questions derived from projectType templates, labeled internally as fixture) behind `discovery-intake` application port `AdaptiveQuestionSource`; feature 04 replaces the adapter with the AI engine without changing wizard UI/state. (Honest placeholder: dev fixture, clearly marked in code + spec; never presented to prospects as AI.)
6. Locale: wizard strings via dictionary (ID default, EN toggle persisted in draft); resume works across locales.

## Dependencies
None beyond 01. Event-bus has no business listeners yet (04 listens for generation trigger choice — see its spec; 07 listens for lead creation).

## Scope Limits
- No real AI calls, no proposal creation (04/05), no CRM lead (07). `intake.completed` emitted but only test listeners consume it here.
- No file uploads, no account creation, no email sending (08).

## Design Reference
Screens: Intake wizard (#1), Generating/done states consumed from 04 (#2 partial — wizard-side Step-3 loading). Build to `design/03-discovery-intake.md` + `design/03-discovery-intake-ref.html` (desktop + mobile), `/selcy-design full`, engineer-approved. Compliance note to `docs/CHECK.md`.

## Check When Done
- Integration: create session → save steps → complete emits `intake.completed` once (test listener); problem <30 chars → `validation`; honeypot filled → fake-ok, zero rows; rate limit exceeded → `rate_limit` envelope.
- E2E: full wizard with one skip; mid-flow browser refresh restores Step 4 answers; close/reopen via `/scope/[token]` from localStorage draft resumes; 390px no overflow; EN toggle switches wizard strings.
- `npm test && npm run lint && npm run typecheck && npm run build` exit 0.

## Commit and Push
1. Checks pass. 2. `npm test` green. 3. Lint+typecheck green.
4. Branch `feat/03-discovery-intake` from `milestone/<slug>`. Commit: `feat(03): public guided intake wizard with resumable session`.
5. Push; tag `feat-03` on merge. Never force.

## Progress Tracker
- Move 03 → In Progress → Completed. Architecture Decisions: event-bus payload shapes v1; fixture-question port boundary for 04. Session Notes: one line — intake persists; AI wiring is next.
