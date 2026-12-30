# 01 — Auth & RBAC Foundation (design note)

design backend: open-design
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #5 Login (public) | desktop 1360×900, mobile 390×844 | `01-auth-rbac-foundation.html` |
| #6-partial Dashboard shell + primitives | desktop 1360×900, mobile 390×844 | same artifact, stacked screens |

artifactCount: 1 — artifactPaths: `01-auth-rbac-foundation.html` (project `creadra`, entry file `01-auth-rbac-foundation.html`; run produced `deliverableValidation: "valid"`).

## Tokens used

Exactly the ratified `context/ui-context.md` set, as CSS custom properties: `#ffffff` (background/card), `#171717` (foreground), `#f4f4f5`/`#71717a` (muted/muted-foreground), `#4f46e5` (primary, white-label seeded; foreground `#ffffff`), `#eef2ff` (accent), `#e4e4e7` (border/input), `#dc2626` (destructive/HOT), `#16a34a` (success), `#d97706` (warning/WARM), ring = `#4f46e5`. Fonts: Inter (UI/headings 600/700 tight, body 400 16px/1.5), JetBrains Mono (codes, `tabular-nums`). Radius: 6px controls/badges, 8px cards/panels, 12px modals, full pills. No new tokens proposed. Mechanical scan found zero hexes outside this list.

## Intentional cross-breakpoint differences

- Desktop: fixed 240px left sidebar + 56px topbar shell. ≤860px: sidebar collapses to a horizontal top strip (nav inline, workspace block compacted) — same nav destinations, no items dropped.
- ≤390px: topbar wraps (title full-width, locale pill + user chip reorder); login card padding tightens; touch rows stay ≥44px. No horizontal scroll at 390px.
- Shared fields (email, password, locale toggle, role badge, HOT/WARM/COLD chips) are identical in structure and token usage at both breakpoints; only arrangement changes as documented above.

## Ready-made components

shadcn/ui primitives the build will use (from the `shadcn-ui` reference shelf, styled only via tokens): `button`, `input`, `label`, `badge`, `card`, `dropdown-menu` (user chip / logout), `avatar`. Magic UI candidates for later dashboards (recorded with verbatim installation commands so `/selcy-implement` can install the tested component):

- NumberTicker (lead value counts): `npx shadcn@latest add "https://magicui.design/r/number-ticker"`
- AnimatedCircularProgressBar (score gauge on lead detail, feature 07): `npx shadcn@latest add "https://magicui.design/r/animated-circular-progress-bar"`

## References used

- **shadcn/ui dashboard block anatomy** (sidebar + topbar + content grid, `shadcn-ui` repo blocks) — structural pattern, restyled with ratified tokens. Verified in artifact: `<aside class="sidebar">` L719, `<header class="topbar">` L755, `<main class="content">` L781; login card + labeled form L637/L666; flow strip + empty-state + primitives rows L803/L831/L851.
- **css-button-generator** (pure-CSS button state treatments: hover/focus/active) — used for primary/secondary/ghost button tactile hierarchy in the primitives row.

## Undrawn states

Left to `context/ui-context.md` conventions (skeleton or stepped progress text for loading >300ms; inline validation summary on submit): login **loading** (button busy state), session-expired redirect state, dashboard **error** banner, user-chip dropdown open state. Empty state is drawn (leads area names the next action: "Bagikan tautan intake…").

## Artifact locations

- projectId: `creadra` · artifactRef: `creadra` + entry `01-auth-rbac-foundation.html`
- Physical artifact: `/root/open-design/.od/projects/creadra/01-auth-rbac-foundation.html` (resolvedDir from `get_project`)
- Linked contract: `design/01-auth-rbac-foundation-ref.html` (mode `copied_external_git_safe` — artifact lives outside the repo, script wrote an in-repo copy)
- Screenshots: `design/01-auth-rbac-foundation.png` (1360×900), `design/01-auth-rbac-foundation-mobile.png` (390×844)
- Ephemeral previewUrl (current daemon session only): `http://127.0.0.1:39101/projects/creadra/conversations/7d192446-a58d-431b-9be0-2709f0fbeaea`

## Gates

- Reference Gate: PASS — pre-declared shadcn dashboard-block pattern verified in markup (line cites above).
- Anti-Slop mechanical gate: `check-design-artifact.py --feature 01 --strict-tokens` → see final batch gate summary; prototype scan clean (no demo JS dialogs, no emoji icons, no off-palette hexes, no placeholder copy, no generic CTAs, favicon present, @media present).
- Run chain: planning run `2aeee8c6` (zero artifacts, `full_plan`) → production run `721e3de0` → succeeded, 1 artifact (~20 min total).
