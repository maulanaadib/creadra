# Development Workflow

## Approach
Tracer Bullet, tier Beta: each numbered feature is a vertical slice (UI → use-case → DB → tests) built in its own chat/worker, verified against its spec, then merged. One feature per chat — never two.

## Scoping Rules
- Implement only the target spec; standards files are contracts it inherits.
- Value with no named source (field, column, derivation, decision) = owed decision: stop, record in `progress-tracker.md` Open Questions, route to `/selcy-grill` (new rule) or `/selcy-sdd change` (changing an implemented rule). Never invent mid-build.
- Contract bugs (code vs written spec) → `/selcy-debug`, max 2 rounds per feature, then block.

## When To Split Work
Split if a spec combines: >1 module, >1 stateful surface, or >8 `## Check When Done` items. Lettered splits (`04a-*`) get disjoint `## Touches` + explicit `## Depends-On`; never renumber shipped features.

## Handling Missing Requirements
- Silent contract on a load-bearing value → block with the verbatim question; do not paraphrase specs into prompts.
- Bug in existing code vs spec → fix code, never edit `context/` to match buggy code.

## Protected Foundation Components
Do not modify without an explicit spec instruction: shadcn/ui primitives in `src/components/ui/`, Better Auth generated schema sections, `AGENTS.md`, everything under `context/` (except the spec's named tracker updates), `design/`, `docs/prd.md`. Project styling/logic lives in module `presentation/` and app composition.

## Keeping Docs In Sync
- Schema change → `data-model.md` + migration in the same feature.
- New env var → `architecture-context.md` table row first.
- New module/event → `architecture-standards.md`; new screen → `ui-context.md` Screens table.
- Progress state (`progress-tracker.md`) reflects reality, updated per each spec's `## Progress Tracker` section before the chat closes.

## Before Moving To The Next Unit
`Check When Done` passes by observed behavior, tests+lint+typecheck green, tracker updated, commit+push per the spec. A red test is a stop, not a commit-around (deliberate red tests are reported/named, never silently greened).

## Commit and Push
Fixed order in every spec: (1) Check When Done passes, (2) tests (`npm test`), (3) lint+typecheck (`npm run lint`, `npm run typecheck`), (4) commit on the bundle's branch, (5) message names the feature, (6) push, never force.
Branch strategy (settled at planning): **milestone integration branches** — `milestone/<slug>` created off `main` by the orchestrator; features commit on `feat/<NN>-<slug>` branched from the milestone branch; verified features merge into `milestone/<slug>`; one human-reviewed PR `milestone/<slug>` → `main`. The orchestrator never auto-merges into `main`. Feature 00 commits to `main` (green scaffold baseline) unless the orchestrator names the first milestone branch at planning time.
Commit cadence: one commit per feature spec (plus its migration). Tag `feat-<NN>` on merge per orchestrator flow.
