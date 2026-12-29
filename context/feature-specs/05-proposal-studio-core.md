# 05 — Proposal Studio Core (Versions, Editor, Public Page)

## Goal
A completed scope becomes a versioned proposal the agency can edit/publish and the prospect can open at `/p/[publicToken]` with scope, timeline, and deterministic pricing — the Flow A/B backbone (interactions/approval/PDF in 06).

## Context Needed
- `context/architecture-context.md`
- `context/architecture-standards.md`
- `context/security-standards.md`
- `context/data-model.md`
- `context/error-handling.md`
- `context/ui-context.md`
- `context/testing-standards.md`

## Touches
- `src/modules/proposal-studio/**` (domain: status machine + code generator; application: create-from-job, editor save/version, publish, public read; infrastructure Prisma; presentation editor + public page components; `index.ts`)
- `src/app/(public)/p/[proposalToken]/page.tsx`, `src/app/(dashboard)/proposals/**`, `src/app/(public)/scope/[sessionToken]/page.tsx` (post-generation routing wiring only)
- `prisma/migrations/*_proposal_studio_core*`, `test/modules/proposal-studio/*.test.ts`, `e2e/proposal-core.spec.ts`

## Depends-On
04

## Design
Public proposal (#3 core render): white-label header (logo, accent, client company, code `CRD-YYYY-NNN`, validity date, status badge), executive summary, architecture, feature list (phase/priority badges, per-feature price lines read-only here), timeline bars (Recharts or CSS bars — token colors), assumptions & risks, pricing summary (range/total, tax line, milestones), T&C block, CTA booking button (workspace `bookingUrl`). Dashboard editor (#8 core): field editors for summary/architecture/features (name/desc/man-days per role)/assumptions/terms, discount input, pricingMode toggle with live calculator preview, version history list, Publish button. Toggle simulator/comments/approval/PDF button are 06 — render slots absent here, not placeholders pretending to work.

## Implementation
1. Migration `proposal_studio_core`: `Proposal`, `ProposalVersion`, `ProposalViewEvent` per `data-model.md` (comments/approvals tables are 06's migration).
2. Code generator: `CRD-<yearUTC>-<seq3>` from a transactional counter (PG sequence or max+1 in transaction with retry on conflict); unique enforced.
3. Status machine (domain, pure): `DRAFT→INTERNAL_REVIEW→SENT`, `SENT↔REVISION_REQUESTED`, terminal `APPROVED|REJECTED|EXPIRED`; illegal transitions → `conflict`. Expiry: `expiresAt` set at creation = now+30d (workspace-editable later; constant `PROPOSAL_TTL_DAYS=30` in domain, tested).
4. Use-cases: `createFromScopeJob(intakeSessionId)` (reads job COMPLETED via ai-scope-engine `index.ts`, creates Proposal v1 status `autoPublish?SENT:DRAFT` per workspace, generates token ≥21 crypto chars, copies pricing summary RECOMPUTED through calculator — never trusts stored LLM-adjacent numbers without recompute), `getPublicProposal(token)` (generic `not_found` envelope on unknown token; records `ProposalViewEvent(VIEW)`; expired → status shown EXPIRED, still readable), `updateVersionContent(proposalId, versionId, patch, actor)` (only in DRAFT/INTERNAL_REVIEW/REVISION_REQUESTED; APPROVED immutable → `conflict`), `saveAsNewVersion` (copies active content, versionNumber+1), `publishNewVersion` (sets active, status SENT, emits `proposal.published`), `transitionStatus`.
5. Editor preview uses the same pricing calculator module function imported via `ai-scope-engine/index.ts` (re-exported pure function) — one math path for web/PDF/06.
6. Post-intake routing: wizard completion polls job (04) then calls `createFromScopeJob`; autoPublish → redirect `/p/[token]`; manual → thank-you state naming "agency will review" (no fake proposal link).
7. Dashboard list `proposals` (search by code/company, status filter) — full CRM pipeline is 07; this list is proposal-office only.

## Dependencies
Recharts only if timeline chart chosen in design; CSS bars acceptable and preferred for PDF parity later.

## Scope Limits
- No comments, toggle simulator, approval, PDF (06). No lead creation/scoring (07 listens to events, not this feature). No email on publish (08).

## Design Reference
Screens: Public proposal core (#3), Proposal editor (#8). Build to `design/05-proposal-studio-core.md` + `design/05-proposal-studio-core-ref.html` (desktop + mobile), `/selcy-design full`, engineer-approved. Compliance note to `docs/CHECK.md`.

## Check When Done
- Unit: status machine all legal/illegal transitions; code generator uniqueness under concurrent creates (integration); TTL expiry boundary (UTC).
- Integration/e2e: mock-AI intake → proposal v1 created `DRAFT` (autoPublish off) then publish flow → public token renders; unknown token → generic 404 body (no existence leak, asserted); editor man-day edit changes preview totals via calculator; editing a SENT→(test APPROVED seed) proposal → `conflict`.
- View event row written exactly once per public page load (e2e count check).
- `npm test && npm run lint && npm run typecheck && npm run build` exit 0.

## Commit and Push
1. Checks pass. 2. `npm test` green. 3. Lint+typecheck green.
4. Branch `feat/05-proposal-studio-core` from `milestone/<slug>`. Commit: `feat(05): proposal studio core — versions, editor, public page`.
5. Push; tag `feat-05` on merge. Never force.

## Progress Tracker
- Move 05 → In Progress → Completed. Architecture Decisions: token format, `PROPOSAL_TTL_DAYS`, recompute-on-create rule. Session Notes: one line — proposals publishable; interactions next.
