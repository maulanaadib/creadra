# 04 — AI Scope Engine (design note)

design backend: static-html-fallback
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #2 Generating (big serif %, meter, stepped ledger) | desktop 1360×900, mobile 390×844 | `04-ai-scope-engine-ref.html` keadaan 1 |
| #2 Done (success rule banner + priced ledger + timeline) | desktop 1360×900, mobile 390×844 | same artifact, keadaan 2 |
| #2 FAILED (stamp-red banner, frozen steps, retry) | desktop 1360×900, mobile 390×844 | same artifact, keadaan 3 |

artifactCount: 1 — artifactPaths: `design/04-ai-scope-engine-ref.html`. Polling contract (2s, stops COMPLETED/FAILED) is the build behavior; three drawn states are its UI contract.

## Tokens used

Percent is an oversized Georgia numeral; step states are mono tags (SELESAI/···/—/GAGAL) on ruled rows; timeline fills are ink bars on accent track. Ratified document identity (`context/ui-context.md`, redesigned 2026-12-30; studio-editorial v3 2027-01-01): paper `#fdfcfa`, sheet `#ffffff`, ink `#191817`, muted `#f3f1ec`/`#6f6a61`, accent `#f7e8dd`, rules `#e3e0d8`, signal orange `#c8400a` primary + stamp red `#c0271b`, success `#19663f`, warning `#a85b12`; Georgia serif display + Inter body + JetBrains Mono tabular figures; radii 2–4px (near-square), circles only for dots. Zero off-token hexes.

## Intentional cross-breakpoint differences

- Desktop: % numeral left, stepped ledger right; done-state ledger table with double-rule total.
- ≤700px: % stacks above steps, timeline compresses. No content dropped.

## Ready-made components

shadcn/ui: `button`, `alert`→ruled banners, `progress`→ink meter, `table`. Magic UI: `npx shadcn@latest add "https://magicui.design/r/number-ticker"`.

## References used

- **Statement-of-work progress pattern**: oversized serif figure + ruled step ledger — verified: `.bigpct`, `.steps` rows with mono state tags, FAILED banner with stamp-red left rule and preserved-data note.
- Deterministic-pricing trust line drawn in generating state ("bukan tebakan AI" spirit, document wording).

## Undrawn states

Mid-poll skeleton for summary card, provider-timeout variant (same FAILED surface, `unavailable` envelope copy), retry-busy button state. Data-preservation on failure is drawn as copy + frozen steps.

## Artifact locations

- projectId: `creadra` (existing Open Design project unused for this pass — native backend per engineer decision 2026-12-30)
- Physical artifact: `design/04-ai-scope-engine-ref.html` (in-place, authored natively in repo)
- Linked contract: `design/04-ai-scope-engine-ref.html`
- Screenshots: `design/04-ai-scope-engine.png` (1360×900), `design/04-ai-scope-engine-mobile.png` (390×844)
- Ephemeral previewUrl: none (local file)
