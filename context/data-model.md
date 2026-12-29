# Data Model

Canonical entities. A spec may add fields, never redefine an entity here. Module DB ownership (`architecture-standards.md`): a module queries only its own tables; cross-module refs are ID columns only.

## Conventions
- IDs: `cuid`/UUID strings (`id String @id @default(cuid())`) except Better Auth tables per its schema.
- Money: `Int` minor units (IDR rupiah / USD cents), column names end `Minor`. Percentages: `Int` basis points (`*Bps`, 10000 = 100%) or integer percent where PRD says % (`bufferPct`) — each field's spec states which; never float/`Decimal` in v1.
- Timestamps: `DateTime @default(now())`/`updatedAt`; stored UTC, displayed `Asia/Jakarta`. Proposal `expiresAt` checked in UTC.
- Enums are Prisma enums exactly as named in specs; status fields never free text.
- Soft state via status enums; hard delete only for dashboard-owned config rows (rate card/catalog) with no history refs.

## Entities

### core/auth — Better Auth tables
`User(id, name, email unique, emailVerified, role OWNER|ADMIN|SALES, image?, createdAt, updatedAt)` · `Session(id, userId→User, token unique, expiresAt, ipAddress?, userAgent?)` · `Account(id, userId→User, accountId, providerId, password?, …)` · `Verification(id, identifier, value, expiresAt)`.
Migration: `init_auth` (feature 01, from Better Auth Prisma schema).

### agency-config
`AgencyWorkspace(id, name, tagline?, logoStorageKey?, primaryColor default "#4f46e5", contactEmail, bookingUrl?, currency IDR|USD default IDR, taxRateBps default 0, bufferPct default 15, estimateRangeMinPct default -10, estimateRangeMaxPct default 20, paymentTermsJson default [{label:"Down payment",pct:40},{label:"UAT",pct:40},{label:"Go-live",pct:20}], defaultTerms, webhookUrl?, webhookSecret?, autoPublish default false, allowProspectToggle default true, createdAt, updatedAt)` — singleton-active row in v1 (first workspace is active).
`RoleRateCard(id, workspaceId→AgencyWorkspace, roleName unique-per-workspace, dailyRateMinor Int, sortOrder)`.
`CatalogFeature(id, workspaceId→AgencyWorkspace, key unique-per-workspace, name, description, baseManDays Decimal? NO — use Int tenths? see note, complexity LOW|MEDIUM|HIGH, sortOrder)`.
Note: `baseManDays` is `Float` only inside catalog estimation hints is forbidden — store `baseManDaysTenths Int` (e.g. 25 = 2.5 days) to keep the no-float-for-money spirit; pricing converts tenths÷10 before multiplying rates, rounding half-up per role line. (Money columns themselves stay `Int`.)

### discovery-intake
`IntakeSession(id, sessionToken unique, projectType enum, industry, problemStatement (≥30 chars, Zod), targetUsers?, currentTools?, answersJson, budgetTier?, targetLaunch?, priorityMode FAST|CHEAP|COMPLETE?, prospectName?, prospectEmail?, companyName?, whatsapp?, status IN_PROGRESS|COMPLETED|ABANDONED, locale default "id", createdAt, updatedAt)`.
`IntakeFollowUpQuestion(id, intakeSessionId→IntakeSession, order Int, prompt, quickOptionsJson String[], answerText?, skipped Boolean, createdAt)`.

### ai-scope-engine
`ScopeGenerationJob(id, intakeSessionId (ref, unique per completed generation), status PENDING|PROCESSING|COMPLETED|FAILED, structuredOutputJson Json?, pricingSummaryJson Json?, errorMessage?, modelName, promptTokens Int?, completionTokens Int?, latencyMs Int?, providerUsed String, createdAt, updatedAt)`.
`AiUsageLog(id, jobId→ScopeGenerationJob?, kind ADAPTIVE_QUESTIONS|SCOPE_GENERATION, modelName, promptTokens, completionTokens, latencyMs, outcome SUCCESS|RETRY|FAILED, createdAt)`.

### proposal-studio
`Proposal(id, leadId? ref (nullable until CRM feature wires it), publicToken unique, code unique "CRD-YYYY-NNN", status DRAFT|INTERNAL_REVIEW|SENT|REVISION_REQUESTED|APPROVED|REJECTED|EXPIRED, pricingMode RANGE|FIXED, allowProspectToggle Boolean, activeVersionId?, expiresAt?, createdAt, updatedAt)`.
`ProposalVersion(id, proposalId→Proposal, versionNumber Int (unique per proposal), executiveSummary, recommendedArchitectureJson, featureModulesJson, timelinePhasesJson, assumptionsAndRisksJson String[], pricingSummaryJson, discountMinor Int default 0, termsText, notesInternal?, createdByUserId?, createdAt)`.
`ProposalComment(id, proposalId→Proposal, versionId?→ProposalVersion, section SUMMARY|FEATURES|TIMELINE|PRICING|GENERAL, authorKind PROSPECT|AGENCY, authorName, body, parentId?→ProposalComment, resolvedAt?, createdAt)`.
`ProposalApproval(id, proposalId unique-per-approval-event, versionId, signerName, signerRole, signerCompany, snapshotJson, snapshotHash unique, ipAddress, userAgent, approvedAt)`.
`ProposalViewEvent(id, proposalId→Proposal, kind VIEW|PDF_DOWNLOAD|TOGGLE_SAVED, ipAddress?, userAgent?, createdAt)`.
`ScopeAdjustmentRequest` — folded into `ProposalComment` with `section=FEATURES` + `kind` column? No: comments stay comments. Toggle-save writes a `ProposalViewEvent(kind=TOGGLE_SAVED, payloadJson)` plus a `ProposalComment(section=FEATURES, authorKind=PROSPECT)` auto-text only if prospect adds note. (Feature 06 spec pins payload.)

### crm-pipeline
`Lead(id, intakeSessionId unique ref, proposalId? ref, prospectName, prospectEmail, companyName?, whatsapp?, stage NEW_LEAD|SCOPED|PROPOSAL_SENT|NEGOTIATING|WON|LOST, qualificationScore Int 0–100, temperature HOT|WARM|COLD, estimatedValueMinor Int?, assignedUserId?, lostReason?, createdAt, updatedAt)`.
`LeadActivity(id, leadId→Lead, eventType String (event-bus name), payloadJson, createdAt)` — append-only.
`WebhookDeliveryLog(id, leadId?, eventType, url, statusCode?, success Boolean, errorMessage?, attempt Int, createdAt)`.
Rate-limit store (core, feature 03/04): `RateLimitWindow(id, bucketKey unique (route+ip+windowStart), count Int, windowStart DateTime)` — PG-backed, no Redis in v1.

## Indexes
- Unique: `User.email`, tokens (`sessionToken`, `publicToken`, `Session.token`), `Proposal.code`, `ProposalVersion(proposalId,versionNumber)`, `Lead.intakeSessionId`, `ProposalApproval.snapshotHash`, `RoleRateCard(workspaceId,roleName)`, `CatalogFeature(workspaceId,key)`, `RateLimitWindow.bucketKey`.
- Lookup: `Lead(stage,temperature,createdAt)`, `LeadActivity(leadId,createdAt)`, `ProposalComment(proposalId,createdAt)`, `ScopeGenerationJob(intakeSessionId)`, `*.intakeSessionId` FK indexes auto.

## Migration Rules
- One migration per feature that changes schema, named in its spec (`init_<feature>` / `<feature>_<change>`), additive-first expand/contract.
- Every migration: down script tested on `creadra_test` OR written forward-fix plan in the spec. Tier Beta: down script required once real data exists; seed-only stage may use forward-fix + reseed (recorded in 10).
- `prisma migrate deploy` runs at container startup (10) and in CI against `creadra_test`; never `db push` in production paths.
- Money migrations: backfill minor units in idempotent batches outside request path; never recompute prices inside a data migration (pricing code owns math).
