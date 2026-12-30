# 06 — Proposal Interactions (design note)

design backend: static-html-fallback
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #3 Public interactions (scope simulator rows, sticky repricing bar, per-section comment threads) | desktop 1360×900, mobile 390×844 | `06-proposal-interactions-ref.html` (atas) |
| #4 Approval modal (signer identity, T&C consent, approve + PDF actions, SHA-256 audit note) | desktop 1360×900, mobile 390×844 | `06-proposal-interactions-ref.html` (tengah) |
| #3 approved-locked banner + #13 Privacy/Terms block | desktop 1360×900, mobile 390×844 | `06-proposal-interactions-ref.html` |
| #9 Dashboard comments (unread badge, reply box, resolve action, resolved thread) | desktop 1360×900, mobile 390×844 | `06-proposal-interactions-ref.html` (bawah) |

artifactCount: 1 — artifactPaths: `design/06-proposal-interactions-ref.html` (native authoring). Screen #13 (legal) is drawn here per kickoff audit: privacy/terms copy block attached to the approval surface.

## Tokens used

Same ratified set: `#ffffff`, `#171717`, `#f4f4f5`/`#71717a`, `#4f46e5` primary (checkbox accent, CTA, agency avatar), `#eef2ff` accent (badges/avatars), `#e4e4e7` border/input, `#16a34a` success (approved banner edge + Disetujui badge), `#d97706` warning (belum dibalas badge), `#dc2626` available for destructive validation; Inter + JetBrains Mono tabular for totals/range/hash; radii 6/8/12 modal + pill avatars. Zero off-token hexes.

## Intentional cross-breakpoint differences

- Desktop: simulator rows are full-width ledger cards with right-aligned mono amounts; sticky summary bar pins to viewport bottom with total left, actions right; comment threads max 880px column; approval modal centered 560px card.
- ≤900px: dashboard shell sidebar collapses to horizontal strip; reply rows wrap (input flexes above buttons).
- ≤390px: sticky bar buttons go full-width; nested agency replies lose left indent (margin-left 0) to preserve reading width; modal padding tightens; header meta stacks. No content dropped.

## Ready-made components

shadcn/ui (token-styled): `checkbox`, `button`, `badge`, `input`, `dialog` (approval modal), `card`, `separator`, `alert` (approved banner).

Magic UI (verbatim installation for `/selcy-implement`):

- NumberTicker (sticky simulator total count-up on toggle): `npx shadcn@latest add "https://magicui.design/r/number-ticker"`
- AnimatedList (comment thread messages): `npx shadcn@latest add "https://magicui.design/r/animated-list"`

## References used

- **design-inspiration interactive-document pattern** (configurator rows feeding a persistent summary) — verified in markup: `.feat` rows with checkbox + Inter-600 name + mono amount, `.feat.off` muted treatment for unselected optional module, `.sticky` summary bar (total `Rp 370.185.000`, range, weeks, milestones) pinned bottom.
- **magicui `animated-list`** for threaded comments (`.msg` / `.msg.reply` agency-indent pattern) and `number-ticker` for the simulator total.

## Undrawn states

Left to `context/ui-context.md`: simulator saving busy state (button disabled "Menyimpan…"); comment submit validation error (inline, `aria-describedby`); approval conflict state if already approved on submit (409 → show locked banner); empty comments state per section ("Belum ada komentar — mulai diskusi di bagian ini"); resolve-confirm microcopy. PDF output itself is a document render (feature spec), not a screen.

## Artifact locations

- projectId: `creadra` (existing Open Design project; this feature intentionally not generated there — native backend)
- Physical artifact: `design/06-proposal-interactions-ref.html` (in-place, authored directly in repo)
- Linked contract: `design/06-proposal-interactions-ref.html`
- Screenshots: `design/06-proposal-interactions.png` (1360×900), `design/06-proposal-interactions-mobile.png` (390×844)
- Ephemeral previewUrl: none (local file)
