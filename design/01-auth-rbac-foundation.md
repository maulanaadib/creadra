# 01 — Auth & RBAC Foundation (design note)

design backend: static-html-fallback
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #5 Login (document form: serif headline, ruled fact ledger, underlined fields, error state drawn) | desktop 1360×900, mobile 390×844 | `01-auth-rbac-foundation-ref.html` (atas) |
| #6-partial Dashboard shell (ink-black sidebar, ruled topbar, empty state, primitives row) | desktop 1360×900, mobile 390×844 | `01-auth-rbac-foundation-ref.html` (bawah) |

artifactCount: 1 — artifactPaths: `design/01-auth-rbac-foundation-ref.html`. Supersedes the first open-design pass (rejected by engineer as generic AI-slop, 2026-12-30); same screens/contract, native document identity.

## Tokens used

Login error state uses stamp-red underline + ruled alert. Sidebar is ink `#191817` with accent text; active nav = stamp-red left bar. Ratified document identity (`context/ui-context.md`, redesigned 2026-12-30; studio-editorial v3 2027-01-01): paper `#fdfcfa`, sheet `#ffffff`, ink `#191817`, muted `#f3f1ec`/`#6f6a61`, accent `#f7e8dd`, rules `#e3e0d8`, signal orange `#c8400a` primary + stamp red `#c0271b`, success `#19663f`, warning `#a85b12`; Georgia serif display + Inter body + JetBrains Mono tabular figures; radii 2–4px (near-square), circles only for dots. Zero off-token hexes.

## Intentional cross-breakpoint differences

- Desktop: two-column login (serif statement + ruled facts left, form sheet right); shell = 238px ink sidebar + paper main.
- ≤900px: login stacks; sidebar nav becomes horizontal strip with red underline active state.
- ≤390px: headline 30px, doc-head stacks, touch targets ≥44px. No horizontal scroll.

## Ready-made components

shadcn/ui (token-styled, near-square radii): `button`, `input`, `label`, `badge`→mono role tag, `avatar`→initials. Magic UI: `npx shadcn@latest add "https://magicui.design/r/number-ticker"` (lead values), `npx shadcn@latest add "https://magicui.design/r/animated-circular-progress-bar"` (07 score gauge).

## References used

- **Official-form pattern** (kickoff identity): double-rule header, underlined form fields, ruled fact ledger — verified in markup: `.doc-head` double border, `.facts` ledger rows, `input` bottom-border fields, ink `.side` sidebar.
- Serif display numerals/headlines carry the document gesture; no pills, no eyebrow labels.

## Undrawn states

Login loading (busy button), session-expired redirect, dashboard error banner, user-chip dropdown open. Empty state is drawn (names next action).

## Artifact locations

- projectId: `creadra` (existing Open Design project unused for this pass — native backend per engineer decision 2026-12-30)
- Physical artifact: `design/01-auth-rbac-foundation-ref.html` (in-place, authored natively in repo)
- Linked contract: `design/01-auth-rbac-foundation-ref.html`
- Screenshots: `design/01-auth-rbac-foundation.png` (1360×900), `design/01-auth-rbac-foundation-mobile.png` (390×844)
- Ephemeral previewUrl: none (local file)
