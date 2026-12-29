# 06 — Proposal Interactions (Scope Simulator, Comments, E-Sign Approval, PDF)

## Goal
Prospects toggle optional features with live repricing, comment per section, download a PDF whose numbers match the web exactly, and approve with an immutable SHA-256 snapshot that locks the proposal.

## Context Needed
- `context/architecture-context.md`
- `context/security-standards.md`
- `context/data-model.md`
- `context/error-handling.md`
- `context/ui-context.md`
- `context/testing-standards.md`
- `context/code-standards.md`

## Touches
- `src/modules/proposal-studio/**` (additive: comments/approval domain+use-cases, `presentation/` simulator+comment threads+approval modal, `pdf/` react-pdf document, `index.ts` additions)
- `src/app/(public)/p/[proposalToken]/page.tsx` (interaction slots), `src/app/(dashboard)/proposals/[id]/comments/**` (agency reply surface composition)
- `src/app/api/proposals/[token]/**` (toggle-save, comments, approve, pdf download route handlers)
- `prisma/migrations/*_proposal_interactions*`, `test/modules/proposal-studio/*interactions*.test.ts`, `e2e/proposal-interactions.spec.ts`

## Depends-On
05

## Design
Public page (#3) gains: optional-feature checkboxes (only `isOptional` and workspace `allowProspectToggle`; disabled with lock note when off) with sticky summary bar (total, range, milestones, weeks updating live via the same calculator code running client-side on version data — server revalidates on save), "Save scope adjustment" + optional note, per-section comment threads (Summary/Features/Timeline/Pricing/General), approval modal (#4: signer name, role, company, T&C checkbox — submit disabled until valid), Download PDF button, booking CTA. Approved state: banner + locked UI (no toggles/inputs), approval meta (signer, date ID/EN formats). Dashboard comments (#9): thread list with unread badge, reply, resolve toggle.

## Implementation
1. Migration `proposal_interactions`: `ProposalComment`, `ProposalApproval` per `data-model.md` (+`payloadJson Json?` on `ProposalViewEvent` for toggle saves — additive column, nullable).
2. Simulator math: ship the pure calculator (already dependency-free pure TS from 04) to the client via `ai-scope-engine/index.ts` re-export; client recomputes preview only. Save endpoint recomputes server-side, stores `ProposalViewEvent(TOGGLE_SAVED, payload{enabledIds,totalMinor})` and, if a note is included, a FEATURES comment. Saving does NOT create a version or change active pricing (agency publishes vNext — Flow B).
3. Comments: `addComment(token, {section, body, authorName}, parentId?)` prospect-side (name from intake identity prefilled, editable display name validated ≤80 chars, body ≤2000, sanitized render); agency reply via dashboard (authorKind AGENCY, actor role any authenticated). Threading: one level (parentId→root only; deeper rejected `validation`). Resolve: agency only. Emits `proposal.commented`.
4. Approval: `approve(token, {signerName, signerRole, signerCompany, termsAccepted:true})` — Zod + terms must be true; builds snapshot = canonical JSON of {proposal code, activeVersion content, pricingSummary, enabledIds at approval (from last toggle-save if any else all-enabled), workspace termsText}; `snapshotHash = sha256(canonicalJson)` (Node `createHash`, keys sorted, no whitespace variance); stores IP (from `x-forwarded-for` first hop only behind known proxy config — else socket IP; document assumption), UA, UTC now. Sets status `APPROVED` (terminal), emits `proposal.approved{proposalId, approvalId, snapshotHash}`. Idempotent race: unique `snapshotHash` + status check in transaction; second approve on APPROVED → `conflict` returning existing approval meta (no duplicate row).
5. PDF: `@react-pdf/renderer` server document rendering the ACTIVE version + stored/recomputed pricing (recompute via calculator, assert equals public totals in test); includes code/status/validity, feature table with per-feature amounts, milestones, terms, footer page numbers. Route `GET /api/proposals/[token]/pdf` streams `%PDF` attachment named `<code>.pdf`; records `ProposalViewEvent(PDF_DOWNLOAD)`. Approved proposals render the approved snapshot pricing (frozen), others the active version.
6. Immutability: APPROVED/REJECTED proposals reject toggle-save/comment/approve edits with `conflict` (comments on APPROVED also closed — negotiation over; assert in tests).

## Dependencies
`@react-pdf/renderer` (server-only import; never in client bundle).

## Scope Limits
- No CRM side-effects beyond emitting events (07 consumes), no email (08), no agency-side version creation (05), no qualified e-signature provider (lite only).

## Design Reference
Screens: Public proposal interactions (#3), Approval modal (#4), Dashboard comments (#9). Build to `design/06-proposal-interactions.md` + `design/06-proposal-interactions-ref.html` (desktop + mobile), `/selcy-design full`, engineer-approved. Compliance note to `docs/CHECK.md`.

## Check When Done
- Unit/integration: toggle repricing fixture equals server recompute; approval hash recomputes from stored snapshot (tamper test fails); double-approve race yields one row + `conflict`; comment on APPROVED → `conflict`; nested reply depth-2 → `validation`.
- PDF test: generated bytes start `%PDF`; extracted total line equals web pricing summary for the same fixture (calculator parity — the §8.4 gate).
- E2E: prospect toggles optional off → sticky total drops → save → dashboard sees TOGGLE_SAVED activity data via API; comment round-trip prospect↔agency; approve flow → banner + locked UI + DB row has hash/IP/UA.
- `npm test && npm run lint && npm run typecheck && npm run build` exit 0; client bundle contains no `@react-pdf` (build output check).

## Commit and Push
1. Checks pass. 2. `npm test` green. 3. Lint+typecheck green.
4. Branch `feat/06-proposal-interactions` from `milestone/<slug>`. Commit: `feat(06): scope simulator, comments, e-sign approval, PDF export`.
5. Push; tag `feat-06` on merge. Never force.

## Progress Tracker
- Move 06 → In Progress → Completed. Architecture Decisions: canonical-JSON hashing rule + client-ip assumption. Open Questions: proxy IP trust at deploy (10). Session Notes: one line — proposals approvable; CRM next.
