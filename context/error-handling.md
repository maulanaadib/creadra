# Error Handling and Observability

## Error Response Shape
Every API/Server-Action result uses one envelope:
```json
{ "ok": true, "data": { "id": "…" }, "error": null }
{ "ok": false, "data": null, "error": { "code": "E_VALIDATION", "message": "Problem statement is too short.", "category": "validation", "retryable": false } }
```
Invariants: `ok` always present; `ok:true` ⇒ `error:null`; `ok:false` ⇒ `data:null` + full `error`; `code` is stable `SCREAMING_SNAKE` clients may switch on; `message` is one plain user sentence (ID/EN per locale), no stack/module/DB text; `retryable` always present.
Domain code throws typed `AppError` subclasses from `core/errors`; boundary adapters map them to the envelope. Unexpected errors map to `internal` and are logged with `request_id`; the user sees a generic sentence.

## Error Categories
| Category | Meaning | HTTP | Retryable |
| --- | --- | --- | --- |
| `validation` | Input failed Zod/boundary rule | 400 | no |
| `unauthorized` | No/invalid credential or token | 401 | no |
| `forbidden` | Authenticated but role may not act | 403 | no |
| `not_found` | Resource/token does not exist (generic for tokens) | 404 | no |
| `conflict` | State transition rejected (e.g. edit approved proposal) | 409 | yes, after re-read |
| `rate_limit` | Per-IP AI/public cap exceeded | 429 | yes, after backoff |
| `unavailable` | AI provider/DB down or timed out | 503 | yes |
| `internal` | Unmatched server invariant | 500 | no |
No ninth category: a failure fitting no row is a spec gap → `/selcy-grill`, never a unilateral addition.

## Handling Rules
- AI generation: retry structured-output validation failure up to 2×; provider timeout/unavailable → `unavailable` envelope, intake/progress already persisted, user can retry without retyping.
- Idempotency: approval submit and lead creation are safe to retry (unique constraints on `ProposalApproval.proposalId` latest snapshot / `Lead.intakeSessionId`).
- Webhook delivery: timeout 5s, one immediate retry, then record `WebhookDeliveryLog` failure; never block the user request on webhook result.
- Rate-limit hits return `rate_limit` with human message; never reveal limiter internals.

## Logging
- Structured log per request/job: `ts`, `level`, `request_id`, `route`/job id, `duration_ms`, `status`/`error_code`. AI jobs also write `AiUsageLog` (model, prompt/completion tokens, latencyMs — never prompt bodies containing PII beyond scoping answers, never keys).
- Never log: secrets, tokens (`publicToken`/`sessionToken` full values), passwords, email/WhatsApp, webhook secret, raw DB errors.

## Observability
- v1: structured console logs (Coolify/Dokploy log capture), `/api/health` (DB ping, no secret leakage), `AiUsageLog` + `ProposalViewEvent` as product telemetry.
- Deferred: external error-tracking SaaS, metrics/tracing pipeline. Alert destination: workspace email via notification adapter once deployed (feature 08/10).

## User Facing Errors
- Plain language in the active locale (ID default/EN), one actionable sentence: what failed + what to do next.
- Forms keep entered data on validation/AI failure; errors attach to fields where the rule is field-scoped.
- Public token errors are generic ("This proposal link is invalid or expired.") — no existence oracle.
