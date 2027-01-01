# 05 — Proposal Studio Core (design note)

design backend: static-html-fallback
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #3 Public proposal as quotation document (numbered sections 01–05, ledger pricing with double-rule total, stamp status) | desktop 1360×900, mobile 390×844 | `05-proposal-studio-core-ref.html` (atas) |
| #8 Editor (ink sidebar, man-day inputs, deterministic preview ledger, version history) | desktop 1360×900, mobile 390×844 | `05-proposal-studio-core-ref.html` (bawah) |

artifactCount: 1 — artifactPaths: `design/05-proposal-studio-core-ref.html`. Simulator/comments/approval/PDF slots belong to 06 — absent here by design, not faked.

## Tokens used

Status is a signal tag word (Terbit) in stamp red; totals use double-rule ledger total; editor preview reuses same ledger table (one math, one look). Ratified document identity (`context/ui-context.md`, redesigned 2026-12-30; studio-editorial v3 2027-01-01): paper `#fdfcfa`, sheet `#ffffff`, ink `#191817`, muted `#f3f1ec`/`#6f6a61`, accent `#f7e8dd`, rules `#e3e0d8`, signal orange `#c8400a` primary + stamp red `#c0271b`, success `#19663f`, warning `#a85b12`; Georgia serif display + Inter body + JetBrains Mono tabular figures; radii 2–4px (near-square), circles only for dots. Zero off-token hexes.

## Intentional cross-breakpoint differences

- Desktop: white sheet on paper ground, meta table right, architecture as 3 ruled cells (not cards).
- ≤900px: architecture stacks; editor sidebar horizontal; preview below form.
- ≤390px: title 26px serif, meta stacks, ledger cells wrap. No horizontal scroll.

## Ready-made components

shadcn/ui: `table`, `input`, `textarea`, `button`, `badge`→stamp/tag words only. Magic UI: `npx shadcn@latest add "https://magicui.design/r/number-ticker"`, `npx shadcn@latest add "https://magicui.design/r/animated-list"`.

## References used

- **Quotation-document pattern**: numbered serif sections, ruled ledger with mono right-aligned amounts, meta table + stamp — verified: `.sec` numerals, `table.ledger` double-rule total row, `.stamp` rotated status.
- Architecture as divided ruled cells instead of card grid (anti-slop: structure by rules, not boxes).

## Undrawn states

Unknown/expired token generic error surface, EXPIRED stamp variant, editor empty-first-version state, APPROVED read-only editor (lock treatment in 06).

## Artifact locations

- projectId: `creadra` (existing Open Design project unused for this pass — native backend per engineer decision 2026-12-30)
- Physical artifact: `design/05-proposal-studio-core-ref.html` (in-place, authored natively in repo)
- Linked contract: `design/05-proposal-studio-core-ref.html`
- Screenshots: `design/05-proposal-studio-core.png` (1360×900), `design/05-proposal-studio-core-mobile.png` (390×844)
- Ephemeral previewUrl: none (local file)
