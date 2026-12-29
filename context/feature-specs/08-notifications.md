# 08 — Notifications (Email Adapter + Templates)

## Goal
The right people hear about proposal-ready, new comments, approvals, and hot leads via a swappable email adapter — console-logged in dev, Resend/SMTP-ready in production — without coupling modules to a provider.

## Context Needed
- `context/architecture-context.md`
- `context/architecture-standards.md`
- `context/security-standards.md`
- `context/error-handling.md`
- `context/testing-standards.md`

## Touches
- `src/core/notifications/**` (adapter interface + console/resend/smtp drivers, template renderer, listeners registration)
- `src/modules/proposal-studio/index.ts` / `src/modules/crm-pipeline/index.ts` (ONLY listener-registration call sites if composition requires — prefer app-level composition in `src/app/(dashboard)/layout`… no: registration lives in a new `src/core/notifications/register.ts` imported once by root layout server-side; zero module-internal edits)
- `test/core/notifications/*.test.ts`

## Depends-On
05, 06, 07

## Design
No screens. Dev visibility: console driver prints `to/subject/text` (redacted: no tokens in subject lines; body links contain tokens — console is dev-only and this is documented, never enabled when `NODE_ENV=production` without explicit `EMAIL_PROVIDER=console` override warning log).

## Implementation
1. `core/notifications` interface: `send({to, subject, text, html?, template, locale})`. Drivers: `console` (structured log), `resend` (fetch API `https://api.resend.com/emails` with `RESEND_API_KEY`, no SDK dependency), `smtp` (minimal SMTP via `nodemailer` ONLY if SMTP chosen at deploy — do not install now; driver throws `unavailable` "SMTP driver not installed" until a deploy feature adds it). Factory by `EMAIL_PROVIDER`; unknown value → throw at boot with named var.
2. Templates (ID + EN, plain-text-first, simple HTML table-free markup): `proposalReady` (to prospect: link), `proposalPublished` (new version notice), `commentReceived` (to agency contact email + assignee if set), `proposalApproved` (to prospect + agency contact; includes code + total + PDF link), `hotLead` (score ≥75 first crossing only, to workspace contact email). Locale from intake/proposal locale; URLs built from `BETTER_AUTH_URL` origin.
3. Listeners (fail-open): `proposal.published`→prospect ready/published; `proposal.commented`→ counterparty (prospect comment→agency; agency reply→prospect); `lead.created` with HOT→hotLead; `proposal.approved`→both-sides mail. Every send wrapped: failure logs `notification.failed` structured line, never throws into event dispatch; dedupe key = event+proposalId+template (in-process Set is enough v1; note restart-loss risk in code comment).
4. Boot registration: root layout (server) imports `registerNotifications(bus)` once (guard against double-register in dev HMR via `globalThis` flag).

## Dependencies
None new (Resend via fetch). `nodemailer` explicitly deferred.

## Scope Limits
- No in-app notification inbox, no WhatsApp/Slack delivery (webhook in 07 covers downstream), no marketing/broadcast mail, no email-change flows (auth out of scope).

## Design Reference
None.

## Check When Done
- Unit/integration: with `EMAIL_PROVIDER=console`, publish/comment/approve fixture events produce exactly the expected template subjects per locale (ID default, EN when intake locale=en); hot-lead crossing sends once (second rescore at HOT does not re-send); prospect email never appears in logs at info level beyond structured `to` (assert token not in subject).
- Driver failure stub (resend driver with fake failing fetch injected) → event dispatch completes, failure logged, no throw.
- Production guard: `NODE_ENV=production` + console provider → boot warning line present in output (asserted in test capturing logger).
- `npm test && npm run lint && npm run typecheck && npm run build` exit 0.

## Commit and Push
1. Checks pass. 2. `npm test` green. 3. Lint+typecheck green.
4. Branch `feat/08-notifications` from `milestone/<slug>`. Commit: `feat(08): email notification adapter (console dev) + ID/EN templates`.
5. Push; tag `feat-08` on merge. Never force.

## Progress Tracker
- Move 08 → In Progress → Completed. Architecture Decisions: no-SDK Resend fetch decision; dedupe limits. Session Notes: one line — notifications wired; seed demo next.
