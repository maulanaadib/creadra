# Security Standards

Non-negotiable. Every spec inherits these; a spec may add, never relax. Spec conflicts here → this file wins.

## Auth and Session
- Dashboard (`/dashboard/*`, all internal Server Actions): Better Auth session required before any data access.
- Session cookie: `HttpOnly`, `SameSite=Lax`, `Secure` in production.
- Prospect surfaces need no login: access only by `sessionToken`/`publicToken`, each ≥21 chars from `crypto.randomBytes`/`nanoid`, stored server-side, never sequential IDs in URLs.

## Authorization
- Roles: `OWNER` (all incl. settings, user mgmt, delete), `ADMIN` (config, proposals, leads), `SALES` (leads/proposals read+comment, no workspace settings/billing-grade edits).
- Rule: authenticate before reading, authorize before mutating — checked in the use-case/server-action layer, not only in UI hiding.
- `SALES` cannot change rate cards, webhook secret, or another user's role; only `OWNER` can.

## Input Validation
- Zod at every trust boundary (Server Actions, Route Handlers, webhook receiver if any, form posts) before any business logic or DB write.
- Prospect free text and comments: length-capped, HTML-sanitized on render (React escaping default; never `dangerouslySetInnerHTML` with prospect text).
- Unknown fields rejected or stripped deterministically; money inputs are integers in minor units, range-checked server-side.

## Secrets and Environment
- Secrets only from ENV (see `architecture-context.md` table). Never hardcode, never log, never commit `.env`.
- AI key, DB URL, auth secret, webhook secret, seed password: redacted in logs/errors by default.
- Webhook signing: HMAC-SHA256 over raw body with workspace `webhookSecret`, header `X-Creadra-Signature`; verify with timing-safe compare where verification exists.

## Data Protection
- PII: prospect name/email/company/WhatsApp, signer name/role/company, IP + user-agent on approval/view events. Minimize collection (WhatsApp optional), never store payment data (none in v1).
- PII never appears in logs, error messages, AI prompts beyond what scoping needs (no email/WhatsApp in LLM prompt), or public proposal pages beyond prospect company/name the agency intends to show.
- Approval snapshot stores signer IP/UA + timestamp + SHA-256 — audit data, dashboard-only visibility (`OWNER`/`ADMIN`).

## Compliance
- UU PDP-aligned handling: purpose-bound PII, no sale/sharing except configured webhook/email the workspace owns.
- Basic privacy + terms pages (`/privacy`, terms from `agency-config.defaultTerms`) linked from intake and approval modal.
- No external analytics cookies in v1 → no cookie-consent banner needed; adding analytics later reopens this section.

## Attack Surfaces
- Public AI endpoints (`adaptive-questions`, scope generation): abuse = token-quota drain → PG rate limit per IP (5 adaptive / 2 generations per hour, ENV-tunable) + honeypot field + Zod caps.
- Public intake form: bot spam → honeypot + rate limit + server-side validation; intake persisted even when AI fails.
- `/p/[token]`: token guessing/enumeration → ≥21-char crypto tokens, generic 404 for unknown tokens, view-event logging.
- Dashboard mutations: privilege escalation → RBAC guard in use-case layer + session check on every Server Action.
- Outbound webhook: SSRF via workspace-configured URL → URL validated at save (https only outside dev), timeout + response-size cap on delivery.

## Security Checklist (per feature)
- [ ] Authenticate before reading? Authorize before mutating?
- [ ] All external input Zod-validated at the boundary?
- [ ] Secrets from ENV, never hardcoded/logged?
- [ ] Logs free of secrets/PII/tokens?
- [ ] Errors leak no internals (see `error-handling.md`)?
- [ ] Named attack surface has its guard standing?
- [ ] Exports (CSV/PDF) neutralized: CSV formula-injection keys stripped; PDF renders server-side from data, never user HTML.
- [ ] Defensive headers set (`nosniff`, frame/CSP policy), `Secure` cookies in prod, no demo credentials in served HTML.
