# 04 — AI Scope Engine (Adaptive Questions, Structured Generation, Deterministic Pricing)

## Goal
Real AI (or dev mock) turns a completed intake + catalog + rate cards into a Zod-validated structured scope, and a pure deterministic calculator — never the LLM — produces every money/timeline number proposals display.

## Context Needed
- `context/architecture-context.md`
- `context/architecture-standards.md`
- `context/security-standards.md`
- `context/error-handling.md`
- `context/data-model.md`
- `context/testing-standards.md`
- `context/code-standards.md`

## Touches
- `src/modules/ai-scope-engine/**` (`domain/pricing-calculator.ts`, `domain/schemas.ts` Zod contracts, application use-cases, infrastructure Prisma + provider adapter, `index.ts`)
- `src/core/ai/**` (OpenAI-compatible client factory via Vercel AI SDK, retry/timeout, usage tracking; MockProvider for empty key)
- `src/app/api/intake/**` (adaptive-questions + scope-generation routes replace 03 fixture route)
- `prisma/migrations/*_ai_scope_engine*`, `test/modules/ai-scope-engine/*.test.ts`, `test/core/ai/*.test.ts`

## Depends-On
02, 03

## Design
No new pages. Wizard Step 3 consumes the real adaptive-questions source (same UI as 03). Generation progress (#2) is a stepped status component in the wizard completion surface: "Analyzing business needs…" → "Mapping feature modules…" → "Calculating estimate…" driven by `ScopeGenerationJob.status` polling (2s interval, stops on COMPLETED/FAILED). FAILED shows retry button preserving all intake data.

## Implementation
1. Migration `ai_scope_engine`: `ScopeGenerationJob`, `AiUsageLog` per `data-model.md`.
2. `core/ai`: factory reads `AI_BASE_URL`/`AI_API_KEY`/`AI_MODEL`; empty key → `MockProvider` with deterministic structured fixtures (same Zod outputs an LLM would return; clearly logged `providerUsed:"mock"`, zero tokens). Real provider: Vercel AI SDK `generateObject`/equivalent structured output with the shared Zod schema, timeout 30s, retry ≤2 on schema-validation failure only (not on auth errors).
3. Zod contracts in `domain/schemas.ts` exactly per PRD §4: `AdaptiveQuestionsOutput{questions[3..5]{id,prompt,quickOptions[2..5],allowFreeText}}`; `ScopeOutput{executiveSummary, recommendedArchitecture{coreModules[],integrations[],assumptions[]}, featureModules[]{id,name,description,phase MVP|ENHANCEMENT,priority MUST_HAVE|SHOULD_HAVE|NICE_TO_HAVE,isOptional,estimatedManDaysByRole{roleName:manDays}}, timelinePhases[]{name,deliverables[],durationWeeksHint}, assumptionsAndRisks[]}`. Man-days bounded 0.5–120 per role line (Zod refine); server also clamps/validates mandatory features ≥1.
4. Prompt grounding: system+user content built in `application/` from intake answers + catalog features (name/desc/baseManDaysTenths/complexity) + rate-card role names (rates NOT needed for generation — pricing is deterministic; do not send daily rates to the LLM). PII minimization: exclude prospect email/WhatsApp/company legal name from prompts.
5. `domain/pricing-calculator.ts` — pure, no imports beyond types:
   `priceScope({featureModules, rateCards, policy{bufferPct, rangeMinPct, rangeMaxPct, taxBps, paymentTerms}, enabledIds, discountMinor, pricingMode}) → {perFeature[{id, lines[{role,manDays,rateMinor,amountMinor}], amountMinor}], subtotalMinor, afterDiscountMinor, bufferMinor, recommendedMinor, minMinor, maxMinor, taxMinor, totalRecommendedMinor, milestones[{label,pct,amountMinor}], estimatedWeeks}`.
   Rules: line amount = roundHalfUp(manDaysTenths/10 × dailyRateMinor) using integer math on tenths; unknown role in manDays → validation error (never 0-price silently); range mode applies min/max pct to recommended; FIXED mode min=max=recommended; milestones in given order, last absorbs rounding remainder so Σ = total; `estimatedWeeks` = ceil(totalManDays / teamParallelism) with parallelism = Σ distinct roles capped at 4 (documented constant `PARALLEL_ROLE_CAP=4`) — fixture-tested.
6. Use-cases: `generateAdaptiveQuestions(intakeSessionId)` (rate limit 5/IP/h then provider; writes `IntakeFollowUpQuestion` rows replacing fixture rows for that session), `generateScope(intakeSessionId)` (creates job PROCESSING→COMPLETED/FAILED, stores `structuredOutputJson` + `pricingSummaryJson` from calculator with all features enabled, writes `AiUsageLog` every attempt incl. retries). Trigger: explicit `POST` from wizard completion (route handler) — NOT an event-bus listener (keeps 03's bus free; 05/07 listen to later domain events). Idempotency: completing twice returns the existing COMPLETED job unless `force:true` (dashboard-only later).
7. Replace 03's fixture adapter: discovery-intake's `AdaptiveQuestionSource` port now backed by this module's `generateAdaptiveQuestions` via `index.ts` (adapter lives in 04's infrastructure or intake's — pick `ai-scope-engine` exposing the port implementation; no deep imports either way).
8. Failure contract: provider/schema failure after retries → job FAILED with `errorMessage` (sanitized, no key/prompt echo), envelope category `unavailable`, wizard keeps data + retry.

## Dependencies
Packages: `ai` (Vercel AI SDK) + provider for OpenAI-compatible endpoints per installed docs; verify API against installed version before coding. Mock provider needs no key.

## Scope Limits
- No proposal persistence/rendering (05), no notifications (08), no real-key requirement in dev/CI (mock path fully tested).
- LLM never sees rates and never computes totals; no streaming tokens to the browser (polling only).

## Design Reference
Screen: Generation progress states (#2). Build to `design/04-ai-scope-engine.md` + `design/04-ai-scope-engine-ref.html` (desktop + mobile), `/selcy-design full`, engineer-approved. Compliance note to `docs/CHECK.md`.

## Check When Done
- Unit (hand-computed fixtures): pricing calculator matches manual math for: 2 features × 2 roles with tenths man-days, buffer+range+tax, discount, milestone remainder rounding, FIXED mode, unknown-role rejection, ENHANCEMENT/optional excluded when disabled. A fixture deliberately feeding LLM-style "prices" in structured output proves they are ignored.
- Integration with MockProvider: `generateAdaptiveQuestions` returns 3–5 questions and persists rows; `generateScope` COMPLETED with both JSONs + `AiUsageLog` rows (retry path: provider stub failing schema once → second attempt succeeds, usage logged twice). Rate limit: 6th adaptive call in window → `rate_limit`.
- Live-provider path is NOT required green in CI; with a dummy key set it fails as `unavailable` (never hangs >30s, never leaks key in error/log — asserted by test grepping outputs).
- `npm test && npm run lint && npm run typecheck && npm run build` exit 0.

## Commit and Push
1. Checks pass. 2. `npm test` green. 3. Lint+typecheck green.
4. Branch `feat/04-ai-scope-engine` from `milestone/<slug>`. Commit: `feat(04): AI scope engine with deterministic pricing calculator`.
5. Push; tag `feat-04` on merge. Never force.

## Progress Tracker
- Move 04 → In Progress → Completed. Architecture Decisions: pricing formula constants (`PARALLEL_ROLE_CAP`), prompt PII exclusion list, polling contract. Open Questions: real provider/model choice at deploy. Session Notes: one line — engine prices deterministically; proposals next.
