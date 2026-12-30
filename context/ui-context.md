# UI Context

## Theme
Light-first, dark-ready: v1 ships light theme; all colors are CSS custom properties in `globals.css` mapped to Tailwind tokens via `@theme inline` — dark values can be added later without component changes. Components use tokens only: no hardcoded hex, no raw `zinc-*`/`slate-*` palette classes.
Primary color is white-label: `--primary` is seeded from `AgencyWorkspace.primaryColor` (default `#4f46e5`) via a server-set CSS variable on the root layout; contrast of `--primary-foreground` must stay ≥4.5:1 against it (pick black/white by luminance at render, never by hand).

| Role | CSS Variable | Default (light) |
| --- | --- | --- |
| Background | `--background` | `#ffffff` |
| Foreground | `--foreground` | `#171717` |
| Card | `--card` | `#ffffff` |
| Muted | `--muted` / `--muted-foreground` | `#f4f4f5` / `#71717a` |
| Primary (white-label) | `--primary` / `--primary-foreground` | `#4f46e5` / `#ffffff` |
| Accent | `--accent` | `#eef2ff` |
| Border/Input | `--border` / `--input` | `#e4e4e7` |
| Destructive | `--destructive` | `#dc2626` |
| Success/Warning | `--success` / `--warning` | `#16a34a` / `#d97706` |
| Ring | `--ring` | same as `--primary` |

Status colors: HOT lead = destructive tint, WARM = warning tint, COLD = muted; proposal status badges use muted/accent/success tokens, never raw hex.

## Typography
| Role | Font | CSS Variable |
| --- | --- | --- |
| UI / headings | Inter | `--font-sans` |
| Mono (codes, money tables) | JetBrains Mono | `--font-mono` |
Loaded via `next/font/google` (`display: swap`), subset latin. Headings Inter 600/700 tight tracking; body 400 16px/1.5; moneyfigures always `tabular-nums`.

## Border Radius
| Context | Class |
| --- | --- |
| Buttons/inputs/badges | `rounded-md` (6px) |
| Cards/panels | `rounded-lg` (8px) |
| Modals/sheets | `rounded-xl` (12px) |
| Pills/chips | `rounded-full` |

## Component Conventions
- shadcn/ui primitives (in `src/components/ui/`) are protected foundation: style via tokens/variants, never fork internals without a spec saying so.
- Feature UI lives in `src/modules/<m>/presentation/`; `src/app` only composes.
- Every form: explicit `<label>`, `aria-describedby` errors, inline validation summary; buttons are real `<button>`, links real `<a>`.
- Loading: skeleton or stepped progress text (never bare spinner >300ms without text); empty states name the next action.
- i18n: all user-facing strings via the locale dictionary (ID default, EN toggle in header); `Intl.NumberFormat`/`Intl.DateTimeFormat` with active locale; currency from workspace.
- Responsive: mobile-first; parity breakpoints desktop 1360, mobile 390 (tablet 820 only where a spec names it); no horizontal scroll at 390px; kanban scrolls horizontally per-column on mobile.

## Design Reference
design backend: open-design
design backend (features 05-07): static-html-fallback — native hand-authored prototypes by the orchestrator, per engineer decision 2026-12-30 (designer provider outage; features 01-04 remain valid open-design artifacts)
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
