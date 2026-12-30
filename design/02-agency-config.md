# 02 — Agency Config (design note)

design backend: open-design
quality bar: built-in + check-design-artifact.py

## Frame index

| Screen | Breakpoints | File |
| --- | --- | --- |
| #10 Agency settings (brand / pricing policy / booking & webhook) | desktop 1360×900, mobile 390×844 | `02-agency-config.html` screen A |
| #11 Rate cards (roles + daily rates table) | desktop 1360×900, mobile 390×844 | `02-agency-config.html` screen B |
| #12 Catalog (reference features, man-days, complexity) | desktop 1360×900, mobile 390×844 | `02-agency-config.html` screen C |

artifactCount: 1 — artifactPaths: `02-agency-config.html` (project `creadra`).

## Tokens used

Same ratified set as 01 (no additions): `#ffffff`, `#171717`, `#f4f4f5`/`#71717a`, `#4f46e5`/`#ffffff` primary, `#eef2ff` accent, `#e4e4e7` border/input, `#dc2626` destructive (also Kompleks chip + contrast-fail note), `#16a34a` success (Sederhana chip + contrast-pass note), `#d97706` warning (Sedang chip); Inter + JetBrains Mono (`tabular-nums`, money `Rp 1.900.000`); radii 6/8/12 + pills. Mechanical scan: zero off-palette hexes. Percent inputs are display percents in the UI (PPN 11, Buffer 15, −10/+20) per spec; storage in bps/`bufferPct` is a build concern, noted here so the builder maps them.

## Intentional cross-breakpoint differences

- Desktop: three stacked screens share the 240px sidebar + sub-nav pills (Umum / Kartu tarif / Katalog). Tables are full-width.
- ≤390px: rate-card and catalog tables sit in a horizontal scroll wrapper (per ui-context: no horizontal page scroll; wide tables scroll inside their card); form cards go single-column; the sticky save row stays pinned. Field structure and labels unchanged.
- The rate-card inline edit row and both empty-state strips appear identically at both breakpoints.

## Ready-made components

shadcn/ui (token-styled): `card`, `form` (label + description + error), `input`, `select`, `switch`, `color-picker` pattern (native color input + swatch preview), `table`, `dialog` (rate/catalog add-edit as sheet on mobile), `toast` (save confirmation), `tooltip`.

Magic UI (verbatim installation commands for `/selcy-implement`):

- BorderBeam (draws the eye to the "Publikasikan otomatis" white-label card on settings save): `npx shadcn@latest add "https://magicui.design/r/border-beam"`
- DotPattern (subtle background texture behind the logo dropzone card): `npx shadcn@latest add "https://magicui.design/r/dot-pattern"`

## References used

- **shadcn settings-page block** (sectioned form cards with per-card title/description + sticky footer save, shadcn-ui repo) — verified: sectioned cards `L688–L960` (brand card, Kebijakan harga, Booking & integrasi), save row with caption.
- **shadcn data-table toolbar pattern** (search + primary action above full-width table) — verified: `<table class="data-table">` with balanced `<thead>`/`<tbody>` at `02-agency-config.html` L1052–1054 (Kartu tarif: Peran | Tarif harian | Diperbarui | Aksi) and L1245–1247 (Katalog: Fitur referensi | Man-days dasar | Kompleksitas | Aksi). Contrast warning + success states at L1456 region; webhook masked `•••• •••• •••• a91f` + "Salin" at L921 region; logo dropzone helper L796 region; empty states "Belum ada peran…"/"Katalog kosong…" present.

## Undrawn states

Left to `context/ui-context.md`: card-level **loading** skeletons, save **error** banner (validation summary), logo-upload progress, delete **confirm** via inline destructive confirmation row (never a JS dialog), webhook test-fire feedback. Empty states are drawn for both tables (name the next action).

## Artifact locations

- projectId: `creadra` · artifactRef: `creadra` + entry `02-agency-config.html`
- Physical artifact: `/root/open-design/.od/projects/creadra/02-agency-config.html`
- Linked contract: `design/02-agency-config-ref.html` (mode `copied_external_git_safe`)
- Screenshots: `design/02-agency-config.png` (1360×900), `design/02-agency-config-mobile.png` (390×844)
- Ephemeral previewUrl (current daemon session only): `http://127.0.0.1:39101/projects/creadra/conversations/7d192446-a58d-431b-9be0-2709f0fbeaea`

## Gates

- Reference Gate: PASS (both declared shadcn patterns verified in markup, line cites above).
- Anti-Slop mechanical gate: prototype scan clean (no demo JS dialogs, no emoji icons, zero off-palette hexes, no placeholder copy, no generic CTAs, balanced tables, favicon, @media); `check-design-artifact.py --feature 02 --strict-tokens` reported in the final batch gate table.
- Run chain: planning run `b7d73a68` (0 artifacts, `full_plan`) → production run `3cb81e8e` → succeeded, 1 artifact (~27 min total).
