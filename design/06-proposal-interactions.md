# 06 — Proposal Interactions (design note)

design backend: static-html-fallback
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #3 Simulator (ledger table with square checkboxes, ink sticky total bar) | desktop 1360×900, mobile 390×844 | `06-proposal-interactions-ref.html` §01 |
| #3 Comments as correspondence (letter thread, agency reply indent rule) | desktop 1360×900, mobile 390×844 | same artifact §02 |
| #4 Signature block (ruled signature line, signer fields, T&C consent, SHA-256 note) + approved stamp state | desktop 1360×900, mobile 390×844 | same artifact §03 |
| #13 Privacy/terms small print + #9 dashboard comments | desktop 1360×900, mobile 390×844 | same artifact §/dash |


artifactCount: 1 — artifactPaths: `design/06-proposal-interactions-ref.html`. Screen #13 legal block drawn here per kickoff audit (approval surface owns the legal links).

## Tokens used

Simulator total bar is solid ink with paper text (statement foot, not a floating card); approval is a signature block with ruled line — no modal chrome; approved state is a green signal tag. Ratified document identity (`context/ui-context.md`, redesigned 2026-12-30; studio-editorial v3 2027-01-01): paper `#fdfcfa`, sheet `#ffffff`, ink `#191817`, muted `#f3f1ec`/`#6f6a61`, accent `#f7e8dd`, rules `#e3e0d8`, signal orange `#c8400a` primary + stamp red `#c0271b`, success `#19663f`, warning `#a85b12`; Georgia serif display + Inter body + JetBrains Mono tabular figures; radii 2–4px (near-square), circles only for dots. Zero off-token hexes.

## Intentional cross-breakpoint differences

- Desktop: simulator is a ledger table; sticky bar in-flow at section foot (build pins it sticky).
- ≤900px: dashboard sidebar horizontal; signature fields stack.
- ≤390px: sticky actions full-width, correspondence indent removed. No content dropped.

## Ready-made components

shadcn/ui: `checkbox`, `table`, `input`, `dialog`→signature block pattern, `button`. Magic UI: `npx shadcn@latest add "https://magicui.design/r/number-ticker"`, `npx shadcn@latest add "https://magicui.design/r/animated-list"`.

## References used

- **Signed-document pattern**: signature line + printed name fields + stamp — verified: `.sigline` ruled line with caption, `.sigf` underline fields, `.stamp.green` Disetujui.
- **Correspondence pattern** for comments: `.letter` blocks with From/date lines and ink reply rule — deliberately not chat bubbles.

## Undrawn states

Simulator saving busy state, comment validation inline error, approve-conflict (409 → locked stamp) state, per-section empty comments state. PDF document itself is rendered output (06 spec), not a screen.

## Artifact locations

- projectId: `creadra` (existing Open Design project unused for this pass — native backend per engineer decision 2026-12-30)
- Physical artifact: `design/06-proposal-interactions-ref.html` (in-place, authored natively in repo)
- Linked contract: `design/06-proposal-interactions-ref.html`
- Screenshots: `design/06-proposal-interactions.png` (1360×900), `design/06-proposal-interactions-mobile.png` (390×844)
- Ephemeral previewUrl: none (local file)
