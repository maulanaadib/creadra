# 07 — CRM Pipeline (Kanban/Table, Lead Scoring, Activity, Webhooks)

## Goal
Every completed intake becomes a scored lead the team works in kanban/table; engagement (opens, PDF, comments) raises the score, approval moves it to `WON`, and downstream systems receive HMAC-signed webhooks.

## Context Needed
- `context/architecture-context.md`
- `context/architecture-standards.md`
- `context/security-standards.md`
- `context/data-model.md`
- `context/error-handling.md`
- `context/ui-context.md`
- `context/testing-standards.md`

## Touches
- `src/modules/crm-pipeline/**` (domain scoring + stage machine, application listeners/use-cases, infrastructure Prisma + webhook dispatcher, presentation kanban/table/detail, `index.ts`)
- `src/app/(dashboard)/leads/**`, `src/app/(dashboard)/leads/[id]/page.tsx`
- `prisma/migrations/*_crm_pipeline*`, `test/modules/crm-pipeline/*.test.ts`, `e2e/crm.spec.ts`
- Event wiring edits in `proposal-studio`/`discovery-intake` listener registrations are OUT — listeners register inside `crm-pipeline` composition called from its own module init (app composition imports `crm-pipeline/index.ts` `registerListeners(bus)`); no edits to other modules' internals.

## Depends-On
03, 05, 06

## Design
Leads home (#6): view toggle Kanban/Table. Kanban columns `NEW_LEAD→SCOPED→PROPOSAL_SENT→NEGOTIATING`, terminal `WON/LOST` rail; drag-and-drop between stages (keyboard alternative: stage select on card — WCAG), cards show name/company, score badge (HOT destructive tint/WARM warning/COLD muted), temperature, est. value, updated-at, unread-comment dot. Table: search (name/email/company), filter stage/temperature, sort date/score, pagination ≤50. Lead detail (#7): profile, score breakdown bars (4 components with points), proposal link, activity timeline, stage controls, assignee select (dashboard users list), lost-reason when LOST.

## Implementation
1. Migration `crm_pipeline`: `Lead`, `LeadActivity`, `WebhookDeliveryLog` per `data-model.md`.
2. Scoring (domain pure): `scoreLead({budgetFitMinor?, estimatedMinMinor?, completeness01, timelineRealism01, engagement{opens,pdfDownloads,commentCount}})`:
   - Budget (0–35): no budget tier → 10; ratio budgetTierMid/estimatedMin ≥1 → 35; ≥0.7 → 25; ≥0.4 → 15; else 5. (Budget tiers are keys; tier→minor mapping is workspace display presets stored in `answersJson.budgetTierMidMinor` captured at intake from settings defaults — 03 stores the key; if mid missing treat as no-budget 10.)
   - Completeness (0–25): problem length ≥200 chars 10, targetUsers set 5, currentTools set 5, follow-ups answered ratio ×5 rounded.
   - Timeline (0–15): targetLaunch ≥ estimatedWeeks away → 15; ≥ half → 10; set but sooner → 5; unset → 5.
   - Engagement (0–25): opens>2 → 10 (1–2 opens → 5); PDF downloaded → 8; any comment → 7. Cap-engagement sum at 25.
   `temperatureOf(score)`: HOT ≥75, WARM 45–74, COLD <45. Every input change recomputes + `LeadActivity(LEAD_SCORED)` only when score/temperature actually changes.
3. Listeners (registered via `index.ts`): `intake.completed` → create Lead (`NEW_LEAD`, unique `intakeSessionId`), score v1, emit `lead.created` + webhook dispatch; `proposal.published` → stage `PROPOSAL_SENT` (if proposal.leadId known via stored ref set at proposal create from intake), activity; `proposal.viewed`/`proposal.commented`/`pdf.downloaded` (map ViewEvent kinds) → engagement rescore + activity; `proposal.approved` → stage `WON`, activity, webhook `proposal.approved`. All handlers idempotent (replay-safe via unique refs + activity-type dedupe keys where applicable).
4. Stage machine (domain): forward any-step sane transitions allowed except out of `WON` (only OWNER reopen → `NEGOTIATING`) and `LOST` requires reason text ≥3 chars; illegal → `conflict`.
5. Webhooks: `dispatch(eventType, payload)` reads workspace `webhookUrl/Secret` via agency-config `index.ts`; body = canonical JSON `{event,id,occurredAt,data}`; header `X-Creadra-Signature: sha256=<hmac>`; timeout 5s, 1 retry after 1s; every attempt logged `WebhookDeliveryLog`; URL revalidated (https/private rules from 02) at dispatch; failures never throw into request path. No URL configured → skip silently (no log row).
6. Kanban/table use-cases behind RBAC (all authenticated roles read; stage/assignee mutations OWNER/ADMIN/SALES allowed except reopen-WON OWNER-only — matches `security-standards.md` matrix).

## Dependencies
DnD: use native HTML5 drag or a small existing-feeling implementation — no new DnD library without amending this spec (keyboard fallback mandatory either way). Hex/chromium none.

## Scope Limits
- No email notifications (08), no lead import/export CSV (formula-injection surface deferred; table on-screen only), no realtime updates (refresh/poll 30s on leads page acceptable).

## Design Reference
Screens: Leads kanban/table (#6), Lead detail (#7). Build to `design/07-crm-pipeline.md` + `design/07-crm-pipeline-ref.html` (desktop + mobile), `/selcy-design full`, engineer-approved. Compliance note to `docs/CHECK.md`.

## Check When Done
- Unit: score fixtures hit boundaries 44/45/74/75 temperatures; each component cap respected; budget-ratio tiers exact.
- Integration: replaying `intake.completed` twice creates one Lead; publish→view×3→comment→approve sequence lands stage `WON` with activity rows per event; webhook to local test server receives `proposal.approved` with verifiable HMAC (test recomputes) and a `WebhookDeliveryLog` success row; failing endpoint → logged failure, request still succeeds.
- E2E: drag (and keyboard-select) a card NEW_LEAD→NEGOTIATING persists after reload; table search/filter works; LOST without reason rejected.
- `npm test && npm run lint && npm run typecheck && npm run build` exit 0.

## Commit and Push
1. Checks pass. 2. `npm test` green. 3. Lint+typecheck green.
4. Branch `feat/07-crm-pipeline` from `milestone/<slug>`. Commit: `feat(07): CRM pipeline, lead scoring, HMAC webhooks`.
5. Push; tag `feat-07` on merge. Never force.

## Progress Tracker
- Move 07 → In Progress → Completed. Architecture Decisions: scoring weights as constants in domain; webhook canonical body format. Session Notes: one line — pipeline live; notifications next.
