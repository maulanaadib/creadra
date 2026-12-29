# Domain Glossary

| Term | Exact meaning in this product | Never confuse with | Canonical owner |
| --- | --- | --- | --- |
| Workspace | The single active agency tenant (`AgencyWorkspace`) carrying brand/pricing policy | Organization, Tenant (v2), User | `data-model.md` |
| Rate Card | Per-role daily rates (`RoleRateCard.dailyRateMinor`) grounding all pricing | Catalog (features), Price list | `data-model.md` |
| Catalog Feature | Reference service template with baseline man-days/complexity (`CatalogFeature`) | Proposal feature module (AI-generated instance) | `data-model.md` |
| IntakeSession | One prospect discovery run, resumable by `sessionToken` | Lead (created from it), Proposal | `data-model.md` |
| ScopeGenerationJob | One AI generation attempt + its structured output/pricing summary | ProposalVersion (human-published revision) | `data-model.md` |
| Proposal | The client-facing offer shell (`publicToken`, code, status) | ProposalVersion (immutable revision v1/v2/…) | `data-model.md` |
| Pricing Summary | Deterministic calculator output (subtotal, buffer, range, tax, milestones) — never LLM text | `executiveSummary` (AI prose) | `architecture-context.md` Inv. 1 |
| Lead | CRM record per completed intake, scored 0–100 with stage | IntakeSession, Prospect (the person) | `data-model.md` |
| Temperature | HOT ≥75 / WARM 45–74 / COLD <45 derived from score | Stage (`NEW_LEAD`…`WON`/`LOST`) | `data-model.md` |
| Approval Snapshot | Immutable JSON + SHA-256 taken at e-sign (`ProposalApproval`) | ProposalVersion (pre-approval revision) | `data-model.md` |
| Money minor unit | `Int` smallest currency unit (IDR rupiah, USD cents); bps for percents | Float rupiah, Decimal | `data-model.md` |

## Rules
- Add a row when two words could plausibly refer to the same concept (e.g. Catalog vs Proposal feature was the live risk here).
- Changing a meaning is a contract change: `/selcy-grill`, update this file, `/selcy-sync` flags stale specs.
