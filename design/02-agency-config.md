# 02 — Agency Config (design note)

design backend: static-html-fallback
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #10 Agency settings (numbered sections 01 Identitas, 02 Kebijakan Harga, 03 Booking & Webhook) | desktop 1360×900, mobile 390×844 | `02-agency-config-ref.html` |
| #11 Rate cards (ledger table, Rp/day mono) | desktop 1360×900, mobile 390×844 | same artifact, section 04 |
| #12 Catalog (ledger table, complexity as square markers) | desktop 1360×900, mobile 390×844 | same artifact, section 05 |

artifactCount: 1 — artifactPaths: `design/02-agency-config-ref.html`. Native redo of the first pass (2026-12-30).

## Tokens used

Complexity is a colored square + word (green/amber/red) instead of pills; color-picker contrast verdict in success/warning text; webhook secret masked mono. Ratified document identity (`context/ui-context.md`, redesigned 2026-12-30; studio-editorial v3 2027-01-01): paper `#fdfcfa`, sheet `#ffffff`, ink `#191817`, muted `#f3f1ec`/`#6f6a61`, accent `#f7e8dd`, rules `#e3e0d8`, signal orange `#c8400a` primary + stamp red `#c0271b`, success `#19663f`, warning `#a85b12`; Georgia serif display + Inter body + JetBrains Mono tabular figures; radii 2–4px (near-square), circles only for dots. Zero off-token hexes.

## Intentional cross-breakpoint differences

- Desktop: ink sidebar + numbered serif sections, each a ruled ledger row set; sticky save bar with ink top rule.
- ≤900px: sidebar horizontal; label/input rows stack; wide tables scroll inside their section (page itself never scrolls sideways).
- ≤390px: section numerals shrink, tables scroll within wrapper.

## Ready-made components

shadcn/ui: `input`, `select`, `switch`, `table`, `button`, color-input pattern. Magic UI: `npx shadcn@latest add "https://magicui.design/r/border-beam"`, `npx shadcn@latest add "https://magicui.design/r/dot-pattern"`.

## References used

- **Ruled-settings-form pattern**: numbered sections with oversized serif numerals, label-left/input-right ledger rows — verified: `.sec` grid with `.no` numerals, `.frow` rows, `.ledger` tables with 2px ink header rule.
- Percent inputs are display percents (PPN 11, buffer 15) per spec §02; storage mapping is a build concern, noted in-frame.

## Undrawn states

Card loading skeletons, save-error summary banner, logo upload progress, inline delete confirmation row (never JS dialog), webhook test-fire feedback. Table empty state drawn.

## Artifact locations

- projectId: `creadra` (existing Open Design project unused for this pass — native backend per engineer decision 2026-12-30)
- Physical artifact: `design/02-agency-config-ref.html` (in-place, authored natively in repo)
- Linked contract: `design/02-agency-config-ref.html`
- Screenshots: `design/02-agency-config.png` (1360×900), `design/02-agency-config-mobile.png` (390×844)
- Ephemeral previewUrl: none (local file)
