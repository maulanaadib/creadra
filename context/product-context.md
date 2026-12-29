# Product Context

## Problem
Agency pre-sales (`Contact Us` form → days of waiting for a scoped reply) loses momentum and qualified prospects. Founders and product managers want a credible feature map, cost estimate, and timeline in minutes, without a first meeting. Agencies need that transparency without manually scoping every cold inquiry, and without inventing numbers an LLM cannot defend.

## Users
| Persona | Job |
| --- | --- |
| Prospect / client founder (public, no login) | "Know what my app would include, cost, and take — now — and negotiate it in place" |
| Agency Owner/Admin (authenticated) | "Keep branding, rate card, and catalog true so every estimate is grounded in our real prices" |
| Agency Sales/AM (authenticated) | "See who is serious (score), reply to negotiation, and close without losing thread context" |

## Success Metrics
| Metric | Baseline | Target | How measured |
| --- | --- | --- | --- |
| Time from first visit to interactive proposal | Days (manual scoping) | < 3 minutes median (PRD Flow A) | Intake/proposal timestamps |
| Pricing accuracy web vs PDF | n/a | 100% identical totals | Pricing-calculator tests + PDF check (06) |
| Lead qualification coverage | n/a | 100% of intakes scored 0–100 with HOT/WARM/COLD | CRM pipeline (07) |
| Demo readiness after fresh deploy | n/a | Seeded workspace + admin + 3 samples, `/api/health` green | Seed + health check (09, 10) |

## Non Goals
- Not a payment/invoicing product (deferred to Phase 2 Client Portal).
- Not a multi-agency SaaS with self-serve signup/billing in v1 (one active workspace; schema stays tenant-ready).
- Not a project/task management tool after the deal closes.
- Not a general-purpose chatbot: the LLM proposes structure, deterministic code prices it.
