# Creadra

## Overview
Creadra is an Interactive AI Scope & Proposal Builder that replaces conventional agency Contact-Us forms with guided AI scoping, deterministic pricing, an interactive proposal, and digital approval. It is a white-label agency asset for prospects (public) and agency owners/sales (dashboard).

## Goals
- Cut pre-sales scoping from days to minutes with a <3-minute guided flow.
- Guarantee every rupiah/cent with a unit-tested deterministic pricing calculator — the LLM never computes final totals.
- Ship 5 reusable, isolated modules that can be lifted into client projects / a Phase 2 Client Portal.
- Be demo-ready immediately after a self-hosted Docker deploy (seeded Creadib workspace).

## Core User Flow
1. Prospect completes the 5-step guided wizard (`/`, resumable via `localStorage` + `sessionToken`).
2. AI generates 3–5 adaptive follow-ups (Step 3), then a Zod-validated structured scope grounded in catalog + rate card.
3. Deterministic calculator prices enabled features (buffer, range, tax, payment milestones).
4. Prospect lands on `/p/[publicToken]`: toggle optional features, comment per section, download PDF, or approve (immutable SHA-256 snapshot).
5. CRM auto-creates/scores the lead, moves it to `WON` on approval, fires HMAC-signed webhook + notifications.

## Features
- **00-project-setup** — scaffold, tooling, Docker/health/CI foundations.
- **01-auth-rbac-foundation** — Better Auth, RBAC, dashboard shell, seed-admin source.
- **02-agency-config** — white-label workspace, rate cards, service catalog, logo storage.
- **03-discovery-intake** — public 5-step wizard, resumable session, anti-abuse hooks.
- **04-ai-scope-engine** — adaptive questions, structured generation, deterministic pricing, usage log.
- **05-proposal-studio-core** — proposal versions, editor, public page, status machine.
- **06-proposal-interactions** — scope simulator, comments, e-sign approval, PDF export.
- **07-crm-pipeline** — kanban/table, lead scoring, activity timeline, HMAC webhooks.
- **08-notifications** — email adapter (console dev) + templates for ready/comment/approval.
- **09-seed-demo-data** — Creadib workspace, rate cards, 12 catalog features, 3 sample leads/proposals.
- **10-deploy-readiness** — migrate-on-startup, health verification, Coolify/Dokploy runbook.

## Scope
### In Scope
All PRD §8 acceptance criteria: module-boundary integrity, auth+config, guided discovery with adaptive AI, deterministic pricing (web = PDF), interactive proposal + approval, CRM scoring, webhook + AI-fallback resilience, Docker + seed demo readiness. UI in Indonesian + English (default Indonesian, toggle).

### Out Of Scope
- Direct DP payment processing (Midtrans/Xendit/Stripe) — Phase 2 `invoicing`.
- Post-deal daily task management — Phase 2 Client Portal.
- Multi-agency SaaS billing / self-serve tenant registration (schema tenant-ready only).
- Real-time FX conversion (one active currency per workspace/proposal).
- Dark-mode UI in v1 (light-first, dark-ready tokens), external analytics/error-tracking SaaS.
