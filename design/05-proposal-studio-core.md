# 05 — Proposal Studio Core (design note)

design backend: static-html-fallback
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #3 Public proposal core (white-label header, summary, architecture, feature ledger, timeline, pricing, assumptions, CTA) | desktop 1360×900, mobile 390×844 | `05-proposal-studio-core-ref.html` (atas) |
| #8 Proposal editor (shell sidebar, content fields, man-day inputs, pricing preview, version history, publish actions) | desktop 1360×900, mobile 390×844 | `05-proposal-studio-core-ref.html` (bawah) |

artifactCount: 1 — artifactPaths: `design/05-proposal-studio-core-ref.html` (native authoring; no Open Design run for this feature). Backend note: engineer decision 2026-12-30 — features 05–07 authored natively as static HTML; features 01–04 remain open-design artifacts. Same visual contract, disclosed per kickoff.

## Tokens used

Same ratified set: `#ffffff`, `#171717`, `#f4f4f5`/`#71717a`, `#4f46e5`/`#ffffff` primary, `#eef2ff` accent, `#e4e4e7` border/input, `#16a34a` success (badge aktif), `#dc2626`/`#d97706` available but not needed on this frame; Inter + JetBrains Mono (`tabular-nums` on all money/man-day figures, `Rp 370.185.000` id-ID grouping); radii 6/8 + pills. Timeline fills: primary at 100%/55% opacity steps + muted-foreground 35% (token-mix convention from kickoff). Zero off-token hexes.

## Intentional cross-breakpoint differences

- Desktop: public column max 880px; architecture 3-up grid; ledger is a real table (Modul/Tahap/Hari/Biaya) with right-aligned mono amounts; editor shell 230px sidebar + 2-column form/preview grid.
- ≤900px: architecture stacks 1-up; editor grid single column; sidebar becomes horizontal scroll strip; man-day rows compress inputs.
- ≤390px: proposal title 24px, header meta stacks under brand, timeline rows compress (104px label), CTA full-width; no content dropped, no horizontal scroll (ledger table keeps 4 columns — labels/hari wrap inside cells).

## Ready-made components

shadcn/ui (token-styled): `card`, `button`, `badge`, `input`, `textarea`, `table`, `separator` (cairan via tokens, bukan fork primitif).

Magic UI (verbatim installation for `/selcy-implement`):

- NumberTicker (editor pricing preview totals): `npx shadcn@latest add "https://magicui.design/r/number-ticker"`
- AnimatedList (version history rows): `npx shadcn@latest add "https://magicui.design/r/animated-list"`

## References used

- **design-inspiration document/ledger pattern** (kickoff "priced line" signature) — verified in markup: `.ledger` table with Inter-600 feature names, phase pills on the line, mono right-aligned `Rp` amounts and `26,5 hari` man-days; pricing box `.price-box` mirrors the quoted-estimate document anatomy (subtotal → buffer → tax → total → milestones).
- **magicui `animated-list`** pattern for the version-history ledger rows (v2 draf / v1 aktif) in the editor column.

## Undrawn states

Left to `context/ui-context.md`: loading skeleton for public proposal while version loads; empty state for editor with no versions (first create); error surface for unknown/expired token (generic not-found copy per `error-handling.md` — never an existence oracle); EXPIRED status variant of the header badge; READ-ONLY editor variant when proposal is `APPROVED` (fields disabled — full lock treatment drawn in 06).

## Artifact locations

- projectId: `creadra` (existing Open Design project; this feature intentionally not generated there — native backend)
- Physical artifact: `design/05-proposal-studio-core-ref.html` (in-place, authored directly in repo)
- Linked contract: `design/05-proposal-studio-core-ref.html`
- Screenshots: `design/05-proposal-studio-core.png` (1360×900), `design/05-proposal-studio-core-mobile.png` (390×844)
- Ephemeral previewUrl: none (local file)
