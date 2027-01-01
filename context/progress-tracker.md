# Progress Tracker

Update this file whenever the current phase, active feature, or implementation state changes.

## Current Phase
- Specs generated, build not started

## Current Goal
- Implement feature 00: project-setup, per `context/feature-specs/00-project-setup.md`

## Completed
- None yet.

## In Progress
- None yet.

## Next Up
- Feature 00: project-setup
- Feature 01: auth-rbac-foundation
- Feature 02: agency-config
- Feature 03: discovery-intake
- Feature 04: ai-scope-engine
- Feature 05: proposal-studio-core
- Feature 06: proposal-interactions
- Feature 07: crm-pipeline
- Feature 08: notifications
- Feature 09: seed-demo-data
- Feature 10: deploy-readiness

## Open Questions
- Seed admin credentials: engineer to set `SEED_ADMIN_EMAIL`/`SEED_ADMIN_PASSWORD` in local `.env` before feature 09 seed runs (never committed). Specs read them from ENV and fail clearly when unset.
- Real AI provider/key and real email via Resend/SMTP: install at deploy time (features 04/08 build mock+console adapters first).
- Creadib brand primary color: seed placeholder `#c8400a`; replace via agency settings when brand hex is ready.

## Architecture Decisions
- Studio-editorial v3 (2027-01-01, engineer-directed): v2 archival document look rejected as unfit for an agency product; current identity = ink bands + signal orange `#c8400a` + oversized serif editorial type, ledger money retained. Default workspace primary `#c8400a`.
- Anti-slop redesign (2026-12-30, engineer-directed): all prototypes native static HTML, document identity (ink/paper/serif ledger, stamp red); default workspace primary initially `#191817`, superseded 2027-01-01 by signal orange `#c8400a` (studio-editorial v3). First open-design pass superseded.
- Modular monolith, 5 bounded modules + `core/` (PRD §3); cross-module via `index.ts`/event-bus only.
- Deterministic pricing only; LLM never computes totals. Money = `Int` minor units, percents in bps/`bufferPct` per field.
- Dev DB is the engineer's self-hosted PostgreSQL (db `creadra`, tests `creadra_test`); no per-dev Docker database.
- Design-first upfront-all via open-design; light-first dark-ready UI; ID default + EN toggle.
- Tracer Bullet slices, tier Beta; milestone-PR branching (`milestone/<slug>` + `feat/<NN>-<slug>`, human merges PR to `main`).

## Design
01-auth-rbac-foundation — _feature 01 designed (static-html-fallback, native), artifacts at `design/01-auth-rbac-foundation.md` + `design/01-auth-rbac-foundation-ref.html`_
02-agency-config — _feature 02 designed (static-html-fallback, native), artifacts at `design/02-agency-config.md` + `design/02-agency-config-ref.html`_
03-discovery-intake — _feature 03 designed (static-html-fallback, native), artifacts at `design/03-discovery-intake.md` + `design/03-discovery-intake-ref.html`_
04-ai-scope-engine — _feature 04 designed (static-html-fallback, native), artifacts at `design/04-ai-scope-engine.md` + `design/04-ai-scope-engine-ref.html`_
05-proposal-studio-core — _feature 05 designed (static-html-fallback, native), artifacts at `design/05-proposal-studio-core.md` + `design/05-proposal-studio-core-ref.html`_
06-proposal-interactions — _feature 06 designed (static-html-fallback, native), artifacts at `design/06-proposal-interactions.md` + `design/06-proposal-interactions-ref.html`_
07-crm-pipeline — _feature 07 designed (static-html-fallback, native), artifacts at `design/07-crm-pipeline.md` + `design/07-crm-pipeline-ref.html`_
_Designs complete, awaiting engineer approval (orchestrator state: awaiting_design_approval). No implementation before approval._

## Models
- build: omniroute/claude-code-v4.1-flash
- review: omniroute/claude-g5.3-flash
- test: omniroute/claude-code-v4.1-flash
_Pinned in orchestrator Phase A (engineer confirmed installed agent config; `review:` ≠ `build:`). Reviewer ID read dynamically from the installed `selcy-reviewer` agent config at review time must match `review:` above._

## Preview
- Fixed dev preview port: 3000 (LAN: `http://192.168.1.100:3000` once feature 00 builds the app; persisted to orchestrator state after first passing `probe-preview`).
- Auth surface not built yet — no login required until feature 01; seed credentials land with feature 09 (`SEED_ADMIN_*` in local `.env`).

## Session Notes
- `/selcy-sdd` generated the full context bundle + feature specs 00–10 from `docs/prd.md` (engineer-confirmed interview; plan approved). Start with feature 00 in a fresh chat/worker.

## Context Bundle State
_`context/product-context.md` — exists — /selcy-sdd_
_`context/project-overview.md` — exists — /selcy-sdd_
_`context/progress-tracker.md` — exists — /selcy-sdd_
_`context/architecture-context.md` — exists — /selcy-sdd_
_`context/architecture-standards.md` — exists — /selcy-sdd_
_`context/security-standards.md` — exists — /selcy-sdd_
_`context/error-handling.md` — exists — /selcy-sdd_
_`context/testing-standards.md` — exists — /selcy-sdd_
_`context/data-model.md` — exists — /selcy-sdd_
_`context/ui-context.md` — exists — /selcy-sdd_
_`context/code-standards.md` — exists — /selcy-sdd_
_`context/ai-workflow-rules.md` — exists — /selcy-sdd_
_`context/glossary.md` — exists — /selcy-sdd_
_`context/feature-specs/` — exists — /selcy-sdd_
_`context/debt.md` — will appear when used — /selcy-debt_
_`context/.reviews/` — will appear when used — /selcy-check review_
_`context/debug-log.md` — will appear when used — /selcy-debug_
_`context/status/` — will appear when used — /selcy-implement / /selcy-sync (team mode)_
_`docs/prd.md` — exists — engineer (sdd input, outside bundle — status: archived)_
