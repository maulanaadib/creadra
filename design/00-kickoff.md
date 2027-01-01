# 00 — Design Kickoff (Creadra, batch `/selcy-design full`)

design backend: open-design
quality bar: built-in + check-design-artifact.py
open-design project id: creadra

## Pre-Generation Gates (evidence, not assumptions)

1. **Backend Gate** — `context/ui-context.md` records `design backend: open-design` (ratified; not retired `pen`). Verified live: `list_projects` responded in seconds with 10 projects; `get_vela_login_status` → `loggedIn: true` (daemon auth OK; `plan: free`/balance is daemon auth, not inference billing — inference follows engineer-configured agent models). `list_agents` sees: AMR 0.1.8 (default model deepseek-v4.1-flash), claude 2.1.358, opencode v2.6.7, byok-opencode, hermes. No new project created — the daemon already hosts the project's single OD project **`creadra`** (entry `index.html`), which per SKILL.md is appended to across features and never replaced.
2. **Quality-Bar Gate** — Impeccable is **not** installed (checked `.agents/skills/impeccable`, `~/.agents/skills/impeccable`, `~/.claude/skills/impeccable`, `PATH`), and no `antislop*`/`ui-ux-pro-max` companion profile is installed in the active agent profile. Visual Identity & Anti-Slop rules from SKILL.md are applied directly and `scripts/check-design-artifact.py --strict-tokens` is enforced mechanically on every artifact. Recorded as `quality bar: built-in + check-design-artifact.py`.
3. **Reference Shelf Gate** — bundled `references/design-inspiration.md` + `references/magicui-components/` readable; host clones under `/root/.hermes/profiles/selcy/cache/design-refs/` readable (animata, awesome-design-md, magicui, neobrutalism-components, shadcn-ui, css-button-generator). `$SELCY_DESIGN_REFS`/`$HERMES_DESIGN_REFS` unset — local default path used.
4. **Batch contract** — `design cadence: upfront-all` is already ratified in `context/ui-context.md`; all 7 UI specs (01–07) carry non-empty `## Design Reference`, so no cadence confirmation panel is required by batch-mode Step F0. Screens map to the ui-context Screens table: 01 → #5 Login + #6 shell-partial; 02 → #10/#11/#12 settings; 03 → #1 wizard; 04 → #2 generating/done; 05 → #3 public proposal + #8 editor; 06 → #3 interactions + #4 approval modal + #9 dashboard comments; 07 → #6 leads kanban/table + #7 lead detail. Screen #13 (privacy/terms, `/privacy` + workspace terms per `security-standards.md`) is drawn inside 06's artifact — it is the spec that owns the approval modal those legal links attach to; no UI spec claims #13 as its own `## Design Reference`.

## Existing project audit

The daemon's existing `creadra` project contains one prior artifact `index.html` ("Creadra — Overview", 46 KB): a **dark** Geist-styled shell/primitives exploration with off-palette hexes (`#6366f1`, `#5659EC`, dark grays). It is an earlier free-form probe, **not** the ratified visual contract: it contradicts `ui-context.md` (light-first, Inter/JetBrains Mono, `#4f46e5` primary seeded via white-label token). Decision: keep the project (one projectId per SELCy project, never replaced), but every ratified screen is a **new artifact file** `NN-<slug>.html` built strictly on `ui-context.md` tokens; `index.html` stays as a non-contract scratch artifact and is not linked from `design/`.

## Visual Identity (Step 1 — settled from ratified tokens; no open direction remains)

1. **Domain grounding — "quoted engineering estimate", not consumer SaaS.** Creadra replaces a contact form with a machine-generated but human-defensible scope document. The surface should feel like a precise pricing document that happens to be software: white paper-like background (`--background #ffffff`), ink foreground (`--foreground #171717`), zinc hairlines (`--border #e4e4e7`), one white-label primary (`--primary #4f46e5`, seeded from workspace, rendered via tokens) reserved for primary actions/active states, and money always in JetBrains Mono `tabular-nums` (mono columns read like a quotation). Warm/cool status tints (HOT destructive `#dc2626`, WARM warning `#d97706`, COLD muted `#71717a`) are the only saturated colors besides primary.
2. **AI-cluster calibration.** Deliberately avoiding: warm-cream + serif + terracotta, near-black + acid-green, zero-radius broadsheet hairlines, uniform rounded SaaS card grids, tracked-out ALL-CAPS eyebrow labels. Radius scale is the ratified shadcn scale (6/8/12, pills full) — soft but not balloon-rounded; density is document-like (generous line-height in prose sections, tight tabular rows in money tables); labels are sentence-case Indonesian with weight, not letterspaced caps.
3. **One bold gesture — the "priced line".** Every screen draws feature/lead/estimate rows as ledger lines: mono tabular figures right-aligned against a hairline, feature/role name left in Inter 600, with the phase/priority/status pill on the line. This single gesture (used in wizard scope, proposal pricing, rate cards, catalog, lead value) makes the product read as "your estimate, computed and defensible" and is the memorable signature across all 13 screens.

**Layout concept (one sentence):** light document surfaces with a fixed dashboard shell (sidebar 240px + topbar) for authenticated screens and centered single-column focus flow (max 720–880px) for public intake/proposal, with one saturated white-label primary and mono ledger lines for every number.

## Cross-screen consistency contract (feeds every `start_run`)

- Tokens verbatim from `context/ui-context.md`: `#ffffff` background/card, `#171717` foreground, `#f4f4f5`/`#71717a` muted, `#4f46e5` primary with `#ffffff` foreground, `#eef2ff` accent, `#e4e4e7` border/input, `#dc2626` destructive (HOT), `#16a34a` success, `#d97706` warning (WARM), ring = primary. No other hexes.
- Inter for UI/headings (600/700 tight tracking, body 400 16px/1.5), JetBrains Mono for codes/money with `tabular-nums`.
- Radius: controls/badges 6px, cards/panels 8px, modals 12px, chips full.
- Locale: Indonesian copy default (ID), locale toggle in dashboard topbar + public wizard; money via `Intl.NumberFormat` id-ID (`Rp 12.500.000`), dates id-ID.
- Loading = skeleton or stepped progress text; empty states name the next action; forms have explicit labels + inline validation summary.
- Public screens (wizard, proposal, legal) carry the agency white-label header (Creadib logo/wordmark, `#4f46e5` accent) but no dashboard chrome; dashboard screens share the 01 shell.

## Kickoff shell screen

Screen `01-auth-rbac-foundation.html` (feature 01, screens #5 + #6-partial) doubles as the kickoff shell run per batch-mode Step F1: it establishes the app shell (sidebar, topbar, locale toggle, user chip + role badge, logout), the login screen, and the button/input/badge/card primitives every later screen reuses. Engineer approval gate applies after the combined batch handoff (cadence upfront-all: approval once for the whole surface, then builds).

## Tooling notes

- Run protocol: one `start_run` per screen, `skill: "frontend-design"` (available on daemon, no `stub` flag), no `agent:` override (daemon default), poll `get_run` every 30–60s, 503 circuit-breaker 2 retries/6 min, never `cancel_run` while events advance, never hand-edit OD HTML — iterate via a new `start_run` naming the exact violation (max 2 fix rounds per artifact).
- Screens are written as new files `<NN>-<slug>.html` in project `creadra`; on success `get_run.artifactPaths[0]` → Reference Gate via `get_artifact(entry: …)` → `scripts/link-design-artifact.py` (auto in-repo copy mode, `copied_external_git_safe`) → PNGs at 1360×900 and 390×844 → `check-design-artifact.py --feature NN --strict-tokens`.

## Amendment — 2026-12-30 (engineer-directed anti-slop redesign)

The first pass (01-04 via Open Design, 05-07 native v1) was rejected by the engineer as generic "AI slop": indigo default primary, uniform rounded card grids, pill badges, tracked-out eyebrow labels. Decision: **all seven features re-authored natively** (`static-html-fallback`) under a new ratified identity in `context/ui-context.md` — official quotation document: paper `#fdfcfa`, ink `#191817` primary (white-label default changed from `#4f46e5`), stamp red `#c0271b`, Georgia serif display numerals/headings, ruled ledger sections, stamp status words, near-square radii, ink sidebar. The open-design artifacts are superseded (files replaced in place; this kickoff's gate evidence above describes the superseded pass). Default `AgencyWorkspace.primaryColor` changed `#4f46e5` → `#191817` in `data-model.md` + specs 00/02/09 to match.

## Amendment — 2027-01-01 (studio editorial v3)

Engineer judged the v2 quotation-document identity too archival for an agency product ("lebih cocok untuk bisnis lama"). v3 (current contract): modern studio editorial — ink-black hero bands/sidebar, oversized serif display type, signal orange `#c8400a` as the single accent (primary actions, active markers, section numerals), filled signal tags instead of rotated stamps, ledger tables retained for money. Anti-slop constraints from v2 retained (no indigo, no pill badges, no eyebrow labels, near-square radii). Workspace default `primaryColor` changed `#191817` → `#c8400a` (`data-model.md`, specs 00/02/09). All 7 prototypes re-captured and re-gated.
