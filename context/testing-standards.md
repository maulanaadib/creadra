# Testing Standards

## Strategy
Tracer Bullet slices, tier Beta: every feature ships the tests its invariants need in the same feature — money, auth, permissions, and token access are never deferred. Pure domain logic is unit-tested without DB; use-cases/routes are integration-tested against the `creadra_test` database on the dev PG server; the golden paths (intake → proposal → approval; login → publish) are Playwright e2e. AI provider is mocked in tests (structured fixtures); one optional manual smoke with a real key is a deploy-time check, not CI.

## Test Pyramid
| Level | What it covers | Runner | Required from |
| --- | --- | --- | --- |
| Unit | Pricing calculator, lead scoring, state machines, Zod schemas, snapshot hash | Vitest | 00 (harness), 04 first |
| Integration | Use-cases, Server Actions/Routes, RBAC, token access, event wiring, webhook signing | Vitest + test DB | 01 |
| E2E | Prospect golden path, dashboard publish flow, approval → WON | Playwright | 05 core path, complete 07 |

## What Must Be Tested First
- `pricing-calculator.ts`: per-feature cost, enabled-only subtotal, buffer, range min/recommended/max, tax bps, discount, milestone split, fixed mode — hand-computed fixtures.
- Lead scoring weights/boundaries (35/25/15/25, HOT ≥75, WARM 45–74).
- RBAC matrix per role on mutations; coupon of token access (valid/unknown/expired token, approved-proposal immutability).
- Approval snapshot: SHA-256 recomputes from stored snapshot; mismatch test fails closed.

## Naming and Location
- Unit/integration: `test/<module>/<name>.test.ts` (or colocation `*.test.ts` next to code — pick one in 00 and keep it; default: `test/` mirroring `src/modules`).
- E2E: `e2e/<flow>.spec.ts`. Fixtures in `test/fixtures/`.
- Commands (fixed in 00): `npm test` (unit+integration), `npm run test:e2e`, `npm run lint`, `npm run typecheck`, `npm run build`.

## Definition of Done
Standing bar in addition to each spec's `## Check When Done`; `/selcy-check` answers every item per feature, `verify-gate.py` fails unanswered items:
- [ ] Every `Check When Done` item proven by observed behavior (command/browser output), not code reading
- [ ] New behavior covered by tests that fail without the change and pass with it
- [ ] Full test suite, typecheck, lint pass
- [ ] Error, empty, and loading states in the spec handled
- [ ] No secrets, debug output, or dead code committed
- [ ] Boundary validation + auth-before-read/mutate verified
- [ ] Schema/config changes ship with migration + stated rollback
- [ ] Critical paths log enough to diagnose failure (no PII/secrets)
- [ ] Public-interface changes documented in the owning context file
- [ ] Money-affecting features: pricing fixtures pass and web totals equal PDF totals (06/07)
- [ ] UI features: WCAG 2.1 AA checks (labels, focus, contrast) + 390px layout verified
