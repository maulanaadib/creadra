# 02 — Agency Config (White-Label, Rate Cards, Catalog)

## Goal
An `OWNER`/`ADMIN` can configure the single active workspace — brand, currency, tax/buffer/payment terms, booking/webhook, role rate cards, and the service catalog — so later AI generation and pricing ground in real agency data.

## Context Needed
- `context/architecture-context.md`
- `context/architecture-standards.md`
- `context/security-standards.md`
- `context/data-model.md`
- `context/error-handling.md`
- `context/ui-context.md`
- `context/testing-standards.md`

## Touches
- `src/modules/agency-config/**` (all layers + `index.ts` public API: workspace get/update, rate-card CRUD, catalog CRUD, pricing-policy read)
- `src/core/storage/**` (local driver realization + types; S3 driver stub throwing `unavailable` naming the missing config)
- `src/app/(dashboard)/settings/**`, `…/settings/rate-cards/**`, `…/settings/catalog/**` (page composition only)
- `prisma/migrations/*_agency_config*`, `test/modules/agency-config/*.test.ts`, `e2e/agency-config.spec.ts`

## Depends-On
01

## Design
Settings screens (#10 brand/policy/webhook form incl. logo upload with preview, #11 rate-card table add/edit/delete, #12 catalog table add/edit/delete with complexity select). Primary-color picker shows live preview swatch + contrast warning when chosen foreground fails 4.5:1. Tax/buffer/range inputs are percents in UI, stored bps/`bufferPct` per `data-model.md`.

## Implementation
1. Migration `agency_config`: `AgencyWorkspace` (singleton-active: partial unique or app-enforced single row — app-enforced `getActiveWorkspace()` creating the default row on first read with PRD defaults: currency `IDR`, `primaryColor #4f46e5`, tax 0 bps, buffer 15, range −10/+20, payment terms 40/40/20, `autoPublish=false`, `allowProspectToggle=true`), `RoleRateCard`, `CatalogFeature` (+`baseManDaysTenths Int`).
2. `core/storage`: `put(key, bytes, contentType)`, `urlFor(key)`, `delete(key)`; local driver stores under `STORAGE_LOCAL_DIR` (server-generated keys `workspace/<uuid>.<ext>`, ext allowlist png/jpg/svg/webp, ≤2MB); validates content-type server-side.
3. Public API `agency-config/index.ts`: `getActiveWorkspace()`, `updateWorkspace(input, actor)`, `listRateCards()`, `upsertRateCard()`, `deleteRateCard()`, `listCatalog()`, `upsertCatalogFeature()`, `deleteCatalogFeature()`, `getPricingPolicy()` (workspace subset pricing needs). Zod schemas in `domain/`; role guard OWNER/ADMIN for mutations (SALES read-only where pages allow).
4. Webhook URL validation at save: https required except `localhost`/private dev hosts; secret stored, shown once masked thereafter (`••••` + last-4), never returned in full after save.
5. Dashboard settings pages composing module presentation components; every mutation revalidates and reflects immediately (primary color updates root CSS var on next navigation — no rebuild).

## Dependencies
None beyond 01. Storage uses Node fs (local driver).

## Scope Limits
- No multi-workspace switching UI (v1 single active workspace; schema tenant-ready).
- No S3 live driver (interface + local only), no FX rates, no user management.

## Design Reference
Screens: Agency settings (#10), Rate cards (#11), Catalog (#12). Build to `design/02-agency-config.md` + `design/02-agency-config-ref.html` (desktop + mobile), `/selcy-design full`, engineer-approved. Compliance note to `docs/CHECK.md` before commit.

## Check When Done
- Integration tests: first `getActiveWorkspace()` creates defaults exactly as specified; SALES mutation attempt → `forbidden`; invalid webhook URL → `validation`; logo upload rejects >2MB and disallowed type, accepts PNG and serves it back.
- E2E: admin changes primary color + a rate card daily rate; reload shows new values; proposal-affecting policy (`bufferPct`) reads back via `getPricingPolicy()`.
- `npm test && npm run lint && npm run typecheck && npm run build` exit 0; migration applies cleanly on `creadra_test`.

## Commit and Push
1. Checks pass. 2. `npm test` green. 3. Lint+typecheck green.
4. Branch `feat/02-agency-config` from `milestone/<slug>`. Commit: `feat(02): agency workspace config, rate cards, catalog, local storage`.
5. Push; tag `feat-02` on milestone merge. Never force.

## Progress Tracker
- Move 02 → In Progress → Completed. Architecture Decisions: workspace singleton rule + storage adapter surface. Session Notes: one line — config ready; AI grounding data editable.
