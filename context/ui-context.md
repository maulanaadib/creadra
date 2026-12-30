# UI Context

## Theme
Visual identity (engineer-directed redesign, 2026-12-30 — replaces the first pass rejected as generic "AI slop"): **official quotation document**. Surfaces read as a printed, ruled estimate from a serious engineering bureau — paper ground, ink text, hairline rules, numbered sections, ledger tables with double-rule totals, stamp-style status marks. Deliberately NOT a rounded SaaS card grid: no pill badges, no tracked-out ALL-CAPS eyebrows, no indigo/violet defaults, no shadows-as-decoration, no identical card-per-section rhythm. One bold gesture is the *priced line*: every money/man-day figure sits right-aligned in mono tabular type on a ruled ledger line under a numbered serif section heading.

Light-first, dark-ready: v1 ships light; colors are CSS custom properties in `globals.css` mapped to Tailwind tokens via `@theme inline`. Components use tokens only: no hardcoded hex outside token definitions, no raw `zinc-*`/`slate-*` classes.
`--primary` stays white-label seeded from `AgencyWorkspace.primaryColor` (default ink `#191817`, changeable in settings); `--primary-foreground` is picked by luminance for ≥4.5:1 contrast. The stamp red (`--destructive`) is reserved for status/stamps/errors — never primary actions.

| Role | CSS Variable | Default (light) |
| --- | --- | --- |
| Paper background | `--background` | `#fdfcfa` |
| Ink foreground | `--foreground` | `#191817` |
| Sheet/card | `--card` | `#ffffff` |
| Muted wash | `--muted` / `--muted-foreground` | `#f3f1ec` / `#6f6a61` |
| Primary (white-label, default ink) | `--primary` / `--primary-foreground` | `#191817` / `#ffffff` |
| Accent wash | `--accent` | `#ece8e0` |
| Rules/borders | `--border` / `--input` | `#e3e0d8` |
| Stamp red / destructive | `--destructive` | `#c0271b` |
| Success / warning | `--success` / `--warning` | `#19663f` / `#a85b12` |
| Ring | `--ring` | same as `--primary` |

Status treatment: HOT = stamp-red text/square marker, WARM = warning tone, COLD = muted; proposal status is a bordered stamp word (rotated −2° in print-like contexts), never a filled pill.

## Typography
| Role | Font | CSS Variable |
| --- | --- | --- |
| Display (document headings, big numerals) | Georgia, "Times New Roman", serif | `--font-display` |
| UI / body | Inter | `--font-sans` |
| Mono (codes, money, scores) | JetBrains Mono | `--font-mono` |
Inter + JetBrains Mono via `next/font/google` (`display: swap`); Georgia is a system serif (no download). Display serif is for section headings/numerals only — never body copy. Body 400 16px/1.6; figures always `tabular-nums` mono.

## Border Radius
Document, not app-chrome: near-square corners everywhere.
| Context | Class |
| --- | --- |
| Buttons/inputs | `rounded-[3px]` (3px) |
| Panels/sheets | `rounded-[2px]` (2px) |
| Modals | `rounded-[4px]` (4px) |
| Dots/avatars only | `rounded-full` |

## Component Conventions
- shadcn/ui primitives (in `src/components/ui/`) are protected foundation: style via tokens/variants, never fork internals without a spec saying so.
- Feature UI lives in `src/modules/<m>/presentation/`; `src/app` only composes.
- Every form: explicit `<label>`, `aria-describedby` errors, inline validation summary; buttons are real `<button>`, links real `<a>`.
- Loading: skeleton or stepped progress text (never bare spinner >300ms without text); empty states name the next action.
- i18n: all user-facing strings via the locale dictionary (ID default, EN toggle in header); `Intl.NumberFormat`/`Intl.DateTimeFormat` with active locale; currency from workspace.
- Responsive: mobile-first; parity breakpoints desktop 1360, mobile 390 (tablet 820 only where a spec names it); no horizontal scroll at 390px; kanban scrolls horizontally per-column on mobile.

## Design Reference
design backend: static-html-fallback
design backend note: ALL features native hand-authored static HTML (engineer decision 2026-12-30); the first open-design pass (01-04) was superseded by the anti-slop redesign and is no longer the visual contract.
design cadence: upfront-all
open-design project id: creadra
All UI features are prototyped via `/selcy-design full` and approved by the engineer (`orch-state.py approve-design`) before any implementation. Artifacts: `design/NN-<slug>.md` + `design/<project>-ref.html` + PNGs (desktop 1360×900, mobile 390×844).

## Screens
| # | Screen | One-line purpose | Job |
| --- | --- | --- | --- |
| 1 | Intake wizard (5 steps) | Prospect describes project; adaptive AI questions at Step 3 | Get credible scope without a meeting |
| 2 | Intake generating / done | Stepped AI progress, then route to proposal or thanks | Wait with confidence, data safe |
| 3 | Public proposal `/p/[token]` | Read scope/timeline/pricing; toggle optional features; comment; approve; PDF | Negotiate & sign in place |
| 4 | Approval modal | Signer identity + T&C consent | E-sign lite with audit snapshot |
| 5 | Login | Agency staff sign-in | Secure workspace access |
| 6 | Dashboard shell + leads (kanban/table toggle) | Pipeline at a glance, drag stages, filter/score | Work hot leads first |
| 7 | Lead detail + activity timeline | Context, score breakdown, activities | Act with full thread context |
| 8 | Proposal editor | Edit AI draft, features/man-days/discount, versions, publish | Ship a true final proposal |
| 9 | Proposal comments (dashboard) | Reply per section, resolve | Keep negotiation structured |
| 10 | Agency settings | Brand, logo, color, currency, tax/buffer, booking, webhook | White-label control |
| 11 | Rate cards settings | Roles + daily rates | Ground every estimate in real prices |
| 12 | Catalog settings | Reference features, man-days, complexity | Ground AI generation |
| 13 | Privacy / Terms pages | Legal links for intake + approval | PDP-aligned transparency |
