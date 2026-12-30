# 07 — CRM Pipeline (design note)

design backend: static-html-fallback
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #6 Leads kanban (5 stage columns, lead cards with score/temperature badges, search + Kanban/Tabel toggle) | desktop 1360×900, mobile 390×844 | `07-crm-pipeline-ref.html` (atas) |
| #6 Leads table view (search/filter affordances, score + value columns) | desktop 1360×900, mobile 390×844 | `07-crm-pipeline-ref.html` (tengah) |
| #7 Lead detail (score breakdown bars 35/25/15/25, activity timeline, stage actions) | desktop 1360×900, mobile 390×844 | `07-crm-pipeline-ref.html` (bawah) |

artifactCount: 1 — artifactPaths: `design/07-crm-pipeline-ref.html` (native authoring).

## Tokens used

Same ratified set: `#ffffff`, `#171717`, `#f4f4f5`/`#71717a`, `#4f46e5` primary (active nav, toggle on-state, timeline dots, score fills), `#eef2ff` accent (Won badge), `#e4e4e7` border/input, `#dc2626` destructive tint (HOT badge + unread dot), `#d97706` warning tint (WARM badge + timeline-realism bar), success token from set for won-adjacent states; Inter + JetBrains Mono tabular for scores/values (`88`, `Rp 370.185.000`); radii 6/8. Zero off-token hexes.

## Intentional cross-breakpoint differences

- Desktop: fixed 230px sidebar shell; kanban 5 columns min 190px with horizontal scroll if viewport tightens; table full-width below board; detail 2-column (score bars | timeline).
- ≤900px: sidebar collapses to top horizontal strip (logo + nav + user chip inline); detail stacks score above timeline.
- ≤390px: search flexes full-width; score rows compress label column (170px→118px); kanban columns scroll horizontally per-column-group (cards never shrink below readable width). No content dropped; keyboard stage-select alternative is a build requirement from the spec, noted on screen copy.

## Ready-made components

shadcn/ui (token-styled): `button`, `badge`, `input`, `table`, `card`, `separator`, `avatar`-style initials chip, `select` (stage picker alternative).

Magic UI (verbatim installation for `/selcy-implement`):

- AnimatedCircularProgressBar (lead-detail score gauge alternative): `npx shadcn@latest add "https://magicui.design/r/animated-circular-progress-bar"`
- AnimatedList (activity timeline rows): `npx shadcn@latest add "https://magicui.design/r/animated-list"`

## References used

- **design-inspiration kanban/board pattern** — verified in markup: `.board` 5-column stage grid (`Lead Baru / Ter-scope / Proposal Terkirim / Negosiasi / Won-Lost` with counts), `.lcard` cards carrying name/company, temperature badge, mono estimated value, last-activity line, unread destructive dot.
- **magicui `animated-circular-progress-bar`** considered for the 88 score gauge; linear component bars chosen instead (four weighted components must stay individually legible — gauge would hide the 35/25/15/25 breakdown the job needs). Decision recorded here per skill.

## Undrawn states

Left to `context/ui-context.md`: empty column state ("Belum ada lead di tahap ini — lead baru dari intake selesai akan muncul di sini"); drag-over column highlight; table pagination footer (cap 50); LOST-reason inline form state (reason ≥3 chars validation); loading skeleton for board while leads fetch (polling refresh keeps position). 

## Artifact locations

- projectId: `creadra` (existing Open Design project; this feature intentionally not generated there — native backend)
- Physical artifact: `design/07-crm-pipeline-ref.html` (in-place, authored directly in repo)
- Linked contract: `design/07-crm-pipeline-ref.html`
- Screenshots: `design/07-crm-pipeline.png` (1360×900), `design/07-crm-pipeline-mobile.png` (390×844)
- Ephemeral previewUrl: none (local file)
