# Architecture Standards

## Architecture Style
Modular monolith on Next.js 16: one deployable, one codebase, five bounded modules (`agency-config`, `discovery-intake`, `ai-scope-engine`, `proposal-studio`, `crm-pipeline`) plus `core/` infrastructure. One small team absorbs module boundaries by convention + lint, not by network failure modes.

## Module Boundaries
- `agency-config` owns workspace branding, rate cards, catalog, pricing policy, webhook config.
- `discovery-intake` owns `IntakeSession` + follow-up questions and the public wizard surfaces.
- `ai-scope-engine` owns generation jobs, structured output, deterministic pricing, AI usage log.
- `proposal-studio` owns proposals, versions, comments, approvals, view events, PDF rendering input.
- `crm-pipeline` owns leads, scores, stages, activity timeline, webhook delivery log.
- `core/` owns db, auth, ai client factory, event-bus, storage, notifications, rate-limit, errors — no business logic.

## When To Split
Extract a module/service only on measured evidence: a team boundary, a scaling bottleneck proven by metrics, or an independent deploy need. Never on anticipated scale. Record the trigger in `progress-tracker.md` `## Architecture Decisions` when it fires.

## Cross Module Contracts
- Synchronous calls only through `modules/<m>/index.ts` (the public API). Deep imports (`modules/B/domain|application|infrastructure`) are forbidden.
- Cross-domain reactions use typed events on `core/event-bus`: `intake.completed`, `proposal.approved`, `lead.created`, `proposal.commented`, `proposal.viewed` (payloads typed in `core/event-bus`).
- Each module queries only its own tables; cross-module references are stored IDs (e.g. `Lead.intakeSessionId`, `Proposal.leadId`). Aggregation happens in application/composition services.

## Dependency Direction
- `src/app/**` → `modules/*/index.ts` + `core/*` only. No Prisma in `src/app`.
- `modules/*` → `core/*` allowed; module → module only via `index.ts`/event-bus.
- `core/*` → never imports `modules/*`. No cycles.
- Pure domain logic (`domain/`, incl. `pricing-calculator.ts`, lead scoring, state machines) imports nothing from Prisma, Next, or providers.

## Scaling Posture
Scale the monolith vertically first (one Coolify/Dokploy app + one PG). AI/provider calls are the only external latency; everything else is in-process. Do not add Redis/queues until rate-limit or job-polling measurements demand them; the PG-backed limiter is the v1 design.
