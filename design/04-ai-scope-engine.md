# 04 — AI Scope Engine (design note)

design backend: open-design
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #2 Generation progress (stepped status, ~60% meter, polling contract) | desktop 1360×900, mobile 390×844 | `04-ai-scope-engine.html` state 1 |
| #2-partial Done (summary + priced ledger + timeline bars) | desktop 1360×900, mobile 390×844 | `04-ai-scope-engine.html` state 2 |
| #2-partial FAILED (destructive banner + frozen steps + retry) | desktop 1360×900, mobile 390×844 | `04-ai-scope-engine.html` state 3 |

artifactCount: 1 — artifactPaths: `04-ai-scope-engine.html` (project `creadra`). Same wizard completion surface consumes `ScopeGenerationJob.status` polling (2s, stops on COMPLETED/FAILED) in build; the three drawn states are the polling UI contract.

## Tokens used

Same ratified set: `#ffffff`, `#171717`, `#f4f4f5`/`#71717a`, `#4f46e5`/`#ffffff` primary, `#eef2ff` accent, `#e4e4e7` border/input, `#dc2626` destructive (failed banner + "Gagal" chip), `#16a34a` success (done banner + completed steps), `#d97706` warning (unused here but available); Inter + JetBrains Mono (`tabular-nums`: "18,0 hari", "60%", "42 detik"); radii 6/8/12 + pills. Mechanical scan: zero off-palette hexes. Timeline fills use primary / primary-24% mix / muted per the token-mix convention.

## Intentional cross-breakpoint differences

- Desktop: centered 760px stage, ledger rows with phase pills on the line, horizontal timeline rows (bar + label + weeks).
- ≤390px: same single column, timeline bars compress (labels wrap under bars), sticky action bar buttons go full-width stacked. No content dropped; no horizontal scroll.

## Ready-made components

shadcn/ui (token-styled): `card`, `button`, `alert` (success/destructive banners), `progress` (thin meter + segmented step bar), `badge` (MVP/ENHANCEMENT + "Gagal"), `skeleton` (not drawn — see undrawn states).

Magic UI (verbatim installation for `/selcy-implement`):

- NumberTicker (60% generation meter and man-day totals count-up): `npx shadcn@latest add "https://magicui.design/r/number-ticker"`
- AnimatedGradientText (subtle "Menghitung estimasi…" active-step emphasis): `npx shadcn@latest add "https://magicui.design/r/animated-gradient-text"`

## References used

- **awesome-design-md status-cards/progress block anatomy** (vertical stepped status list with per-step icon states + summary ledger) — verified: `step-row step-done/step-active/step-idle/step-failed` at L627/L645/L655/L894, "Menghitung estimasi…" active row with spinner sub-line, mono "60%" meter L673; success banner "Estimasi siap dalam 42 detik." L726; the signature **priced-line ledger** L742–L775 (5 ledger rows with Inter-600 names, MVP/ENHANCEMENT pills, mono right-aligned man-days, "Total estimasi 50,0 hari"); timeline bars L780–L795 (Perencanaan 2 mgg / primary, accent, muted fills); FAILED banner L819 + retry "Coba lagi" L857 + "Gagal" chip; deterministic-trust microcopy "bukan tebakan AI" L727 region.
- **magicui `animated-circular-progress-bar`** considered for the meter; linear thin bar chosen instead for PDF-adjacent sobriety (recorded as a decision, component still listed for the lead-detail gauge in 07).

## Undrawn states

Left to `context/ui-context.md`: mid-polling **skeleton** for the summary card (stepped text covers >300ms rule), **timeout** variant (30s provider timeout → same FAILED surface with sanitized message per envelope category `unavailable`), retry-already-running state (button disabled with "Sedang mencoba…" busy text). FAILED preserves all intake data (drawn note "Semua jawaban tetap tersimpan.").

## Artifact locations

- projectId: `creadra` · artifactRef: `creadra` + entry `04-ai-scope-engine.html`
- Physical artifact: `/root/open-design/.od/projects/creadra/04-ai-scope-engine.html`
- Linked contract: `design/04-ai-scope-engine-ref.html` (mode `copied_external_git_safe`)
- Screenshots: `design/04-ai-scope-engine.png` (1360×900), `design/04-ai-scope-engine-mobile.png` (390×844)
- Ephemeral previewUrl (current daemon session only): `http://127.0.0.1:39101/projects/creadra/conversations/7d192446-a58d-431b-9be0-2709f0fbeaea`

## Gates

- Reference Gate: PASS (declared stepped-status + ledger patterns verified in markup, line cites above).
- Anti-Slop mechanical gate: prototype scan clean (no demo JS dialogs, no emoji icons, zero off-palette hexes, no placeholder copy, no generic CTAs, favicon, @media).
- Run chain: planning run `dbc9b7b4` (0 artifacts) → production run `7900fa5a` → succeeded, 1 artifact (~23 min total).
