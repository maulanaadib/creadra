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
- Creadib brand primary color: seed placeholder `#4f46e5`; replace via agency settings when brand hex is ready.

## Architecture Decisions
- Modular monolith, 5 bounded modules + `core/` (PRD §3); cross-module via `index.ts`/event-bus only.
- Deterministic pricing only; LLM never computes totals. Money = `Int` minor units, percents in bps/`bufferPct` per field.
- Dev DB is the engineer's self-hosted PostgreSQL (db `creadra`, tests `creadra_test`); no per-dev Docker database.
- Design-first upfront-all via open-design; light-first dark-ready UI; ID default + EN toggle.
- Tracer Bullet slices, tier Beta; milestone-PR branching (`milestone/<slug>` + `feat/<NN>-<slug>`, human merges PR to `main`).

## Design
_No feature designed yet. `/selcy-design full` runs upfront-all before implementation; one line per feature lands here on approval._

## Models
- build:
- review:
- test:
_Asked once by the orchestrator in Phase A and pinned to exact model IDs before the first delegation (`review:` must differ from `build:`). Blank = not asked yet._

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
