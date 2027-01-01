# 03 — Discovery Intake (design note)

design backend: static-html-fallback
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #1 Wizard Bab 02 (problem & users, resume notice, char counter, drawn failure example) | desktop 1360×900, mobile 390×844 | `03-discovery-intake-ref.html` (atas) |
| #1 Step 3 adaptive questions (chips + free text, skip counter) + stepped generating strip | desktop 1360×900, mobile 390×844 | `03-discovery-intake-ref.html` (bawah) |

artifactCount: 1 — artifactPaths: `design/03-discovery-intake-ref.html`. Step-1 type cards and steps 4–5 reuse the same drawn components (documented trade-off, as in first pass).

## Tokens used

Filled progress segments are ink bars; valid counter in success green, invalid in stamp red; resume notice is a ruled callout with ink left rule, not a tinted box. Ratified document identity (`context/ui-context.md`, redesigned 2026-12-30; studio-editorial v3 2027-01-01): paper `#fdfcfa`, sheet `#ffffff`, ink `#191817`, muted `#f3f1ec`/`#6f6a61`, accent `#f7e8dd`, rules `#e3e0d8`, signal orange `#c8400a` primary + stamp red `#c0271b`, success `#19663f`, warning `#a85b12`; Georgia serif display + Inter body + JetBrains Mono tabular figures; radii 2–4px (near-square), circles only for dots. Zero off-token hexes.

## Intentional cross-breakpoint differences

- Desktop: 920px document column, chapter grid (serif numeral + heading), 92px field indent aligning under heading text.
- ≤700px: indent collapses to 0, numeral shrinks; chips wrap full-width; no horizontal scroll.

## Ready-made components

shadcn/ui: `textarea`, `input`, `label`, `button`, `radio-group` (step-1 cards). Magic UI: `npx shadcn@latest add "https://magicui.design/r/typing-animation"`, `npx shadcn@latest add "https://magicui.design/r/blur-fade"`.

## References used

- **Chaptered questionnaire pattern**: serif chapter numerals, ruled progress segments, underlined answers — verified: `.chapter` with `.no`, `.progress` ink segments, `.q` question blocks with square chips.
- Failure state drawn honestly (red-ruled example block), not hidden.

## Undrawn states

Rate-limit error copy state, per-step skeleton, EN-locale variant (strings swap, layout unchanged). Honeypot deliberately not drawn (invisible by design).

## Artifact locations

- projectId: `creadra` (existing Open Design project unused for this pass — native backend per engineer decision 2026-12-30)
- Physical artifact: `design/03-discovery-intake-ref.html` (in-place, authored natively in repo)
- Linked contract: `design/03-discovery-intake-ref.html`
- Screenshots: `design/03-discovery-intake.png` (1360×900), `design/03-discovery-intake-mobile.png` (390×844)
- Ephemeral previewUrl: none (local file)
