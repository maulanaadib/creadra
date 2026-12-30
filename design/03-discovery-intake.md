# 03 — Discovery Intake (design note)

design backend: open-design
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #1 Intake wizard — Step 2 of 5 (problem & users, resume banner, char counter) | desktop 1360×900, mobile 390×844 | `03-discovery-intake.html` state 1 |
| #1/#2-partial Step 3 adaptive questions (chips + free text, skip counter) with stepped generating strip | desktop 1360×900, mobile 390×844 | `03-discovery-intake.html` state 2 |

artifactCount: 1 — artifactPaths: `03-discovery-intake.html` (project `creadra`). Step-1 project-type cards (SaaS/AI Agent/ERP/Portal/E-Commerce/Custom) and steps 4–5 follow the same drawn components (chips, inputs, progress segments) — the drawn states cover the shared visual contract per the batch trade-off.

## Tokens used

Same ratified set: `#ffffff`, `#171717`, `#f4f4f5`/`#71717a`, `#4f46e5`/`#ffffff` primary, `#eef2ff` accent, `#e4e4e7` border/input, `#dc2626` destructive (error counter + HOT none here), `#16a34a` success (valid counter + completed steps), `#d97706` warning; Inter + JetBrains Mono (`tabular-nums`); radii 6/8/12 + pills. Mechanical scan: zero off-palette hexes. Budget tiers are chip presets (display-only keys) — same chip component as Step 3 quick-picks.

## Intentional cross-breakpoint differences

- Desktop: wizard centered max-width 760px with a side helper column ("Yang terjadi setelah ini…"); progress header with 5 segments above the card.
- ≤390px: helper column hidden, all controls single-column full-width, touch targets ≥44px, no horizontal scroll; progress segments remain full-width. Question cards, chips, counters identical in structure.
- Public chrome (white-label header + footer with Privasi/Syarat links) is identical at both breakpoints.

## Ready-made components

shadcn/ui (token-styled): `card`, `textarea`, `input`, `label`, `button`, `badge`/chips, `progress` (5-segment custom on same tokens), `alert` (resume banner), `radio-group` (project-type cards on Step 1).

Magic UI (verbatim installation for `/selcy-implement`):

- TypingAnimation (stepped progress line while AI questions load): `npx shadcn@latest add "https://magicui.design/r/typing-animation"`
- BlurFade (staggered reveal of adaptive question cards): `npx shadcn@latest add "https://magicui.design/r/blur-fade"`
- DotPattern (subtle background behind the public wizard stage): `npx shadcn@latest add "https://magicui.design/r/dot-pattern"`

## References used

- **awesome-design-md onboarding-block anatomy** (step indicator → question stack → primary action row) — verified: progress header `Langkah 2 dari 5` + segments L613, resume banner L632, char counter L660 + destructive error counter L674, 3 question cards with chips (14 chip elements) + skip buttons + "Lewati 1 dari 2 tersisa" counter L725–L870, stepped progress strip ("Memahami kebutuhan bisnis…" / "Memetakan modul fitur…" / "Menghitung estimasi…" with inline SVG spinner) L874, public header L577, footer legal links `#privasi` L899.
- **css-button-generator** — primary/ghost button tactile states in the wizard action rows.

## Undrawn states

Left to `context/ui-context.md`: per-step **loading** skeleton (drawn here only as the Step-3→generating transition strip), **error** banner for rate-limit (`rate_limit` envelope copy "Terlalu banyak percobaan — coba lagi dalam semenit."), honeypot (invisible to humans by design — deliberately not drawn), EN-locale variant (strings swap via dictionary, layout unchanged). Empty state n/a (wizard is never empty; resume banner covers the returning-visitor state).

## Artifact locations

- projectId: `creadra` · artifactRef: `creadra` + entry `03-discovery-intake.html`
- Physical artifact: `/root/open-design/.od/projects/creadra/03-discovery-intake.html`
- Linked contract: `design/03-discovery-intake-ref.html` (mode `copied_external_git_safe`)
- Screenshots: `design/03-discovery-intake.png` (1360×900), `design/03-discovery-intake-mobile.png` (390×844)
- Ephemeral previewUrl (current daemon session only): `http://127.0.0.1:39101/projects/creadra/conversations/7d192446-a58d-431b-9be0-2709f0fbeaea`

## Gates

- Reference Gate: PASS (declared onboarding-block pattern verified in markup, line cites above).
- Anti-Slop mechanical gate: prototype scan clean (no demo JS dialogs, no emoji icons, zero off-palette hexes, no placeholder copy, no generic CTAs, favicon, @media). The inner agent self-audited token purity + contrast ratios during the run (events show `=== final ===` token list matching the ratified ten).
- Run chain: planning run `0190a208` (0 artifacts) → production run `f873aa02` → succeeded, 1 artifact (~25 min total).
