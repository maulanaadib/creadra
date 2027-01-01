# 07 — CRM Pipeline (design note)

design backend: static-html-fallback
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #6 Kanban (ruled columns, serif score numerals, temperature words) | desktop 1360×900, mobile 390×844 | `07-crm-pipeline-ref.html` (atas) |
| #6 Table view (ledger table) | desktop 1360×900, mobile 390×844 | same artifact (tengah) |
| #7 Lead detail (weighted score bars 35/25/15/25, ruled activity timeline) | desktop 1360×900, mobile 390×844 | same artifact (bawah) |

artifactCount: 1 — artifactPaths: `design/07-crm-pipeline-ref.html`.

## Tokens used

Score is a large Georgia numeral + temperature word (no pill badges); card left edge carries temperature color (red/amber/border/green); unread marker is a small red square. Ratified document identity (`context/ui-context.md`, redesigned 2026-12-30; studio-editorial v3 2027-01-01): paper `#fdfcfa`, sheet `#ffffff`, ink `#191817`, muted `#f3f1ec`/`#6f6a61`, accent `#f7e8dd`, rules `#e3e0d8`, signal orange `#c8400a` primary + stamp red `#c0271b`, success `#19663f`, warning `#a85b12`; Georgia serif display + Inter body + JetBrains Mono tabular figures; radii 2–4px (near-square), circles only for dots. Zero off-token hexes.

## Intentional cross-breakpoint differences

- Desktop: ink sidebar, 5 ruled kanban columns (horizontal scroll only if viewport tight), ledger table, detail 2-col.
- ≤900px: sidebar top strip; detail stacks.
- ≤390px: board scrolls horizontally by column (cards keep readable width); search flexes. Page never scrolls sideways.

## Ready-made components

shadcn/ui: `table`, `input`, `button`, `select` (keyboard stage alternative). Magic UI: `npx shadcn@latest add "https://magicui.design/r/animated-circular-progress-bar"` (considered, rejected for detail — see references), `npx shadcn@latest add "https://magicui.design/r/animated-list"`.

## References used

- **Ledger-board pattern**: columns headed by ink rule + serif count numeral; cards as ruled entries — verified: `.col` top-rule columns, `.score-num` serif scores, `.lab` temperature words.
- magicui circular gauge considered and rejected: four weighted components must stay individually legible; linear bars drawn instead (decision recorded).

## Undrawn states

Empty column state, drag-over highlight, table pagination footer (cap 50), LOST-reason inline form, board loading skeleton.

## Artifact locations

- projectId: `creadra` (existing Open Design project unused for this pass — native backend per engineer decision 2026-12-30)
- Physical artifact: `design/07-crm-pipeline-ref.html` (in-place, authored natively in repo)
- Linked contract: `design/07-crm-pipeline-ref.html`
- Screenshots: `design/07-crm-pipeline.png` (1360×900), `design/07-crm-pipeline-mobile.png` (390×844)
- Ephemeral previewUrl: none (local file)
