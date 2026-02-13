# ReconcileIQ MVP PRD Decision Log

Date: February 13, 2026  
Status: Locked decisions from architecture discovery sessions

## 1) Scope and Product Constraints

| Area | Decision | Notes |
|---|---|---|
| Processing mode | Batch workflow for MVP | No near-real-time SLA in MVP. |
| Sync cadence | Hourly incremental + nightly hard-close sweep | Maintains batch model with practical freshness. |
| Geography | US-only use cases in MVP | US bank accounts only. |
| Currency model | Currency is first-class in schema | MVP operationally US-only, but model is multi-currency ready. |
| Matching complexity | Many-to-many matching from day one | Supports split deposits and combined payouts. |

## 2) Core Architecture Decisions

| Area | Decision | Notes |
|---|---|---|
| Service shape | Modular monolith, split deployables | `web`, `api`, `worker`. |
| Frontend | Next.js | Hybrid SSR + client interactions. |
| Backend API | Fastify + TypeScript | Selected for schema-driven consistency and AI-assisted implementation quality. |
| Worker runtime | Node.js + TypeScript | Shared models/domain logic with API. |
| Browser API path | All browser calls go through Next.js BFF handlers | No direct browser calls to Fastify. |
| Auth/session boundary | Next.js owns user session | Fastify receives trusted internal tokens/context from BFF. |
| API style | REST-first, versioned (`/v1`) | Code-first schemas with OpenAPI generation. |
| Pagination | Cursor/keyset pagination | Stable sort keys for timeline/event APIs. |

## 3) Data and Reconciliation Model

| Area | Decision | Notes |
|---|---|---|
| Ledger pattern | Hybrid data model | Immutable raw ingest + immutable normalized events + mutable current-state projections. |
| Settlement entity | Unified signed settlement event model | Credits/debits modeled consistently. |
| IDs | ULID/UUIDv7 internal IDs | External processor IDs remain unique constrained fields. |
| Money representation | Integer minor units + `currency_code` | No decimals for canonical financial values. |
| Multi-tenant isolation | Shared schema + PostgreSQL RLS | Defense in depth with app checks + DB policies. |
| Merchant model | Workspace with optional locations | Future-ready for multi-location reporting. |
| Match explainability | Structured decision record | Stores algorithm version, rule hits, score components, confidence, candidate hash. |
| Manual overrides | Sticky until user clears | Auto process cannot overwrite manual decisions. |
| Auto-confirm policy | Auto-confirm `High` confidence only | Medium/Low require manual review. |
| Time/calendar basis | Merchant timezone + US Fed banking calendar | All stored timestamps remain UTC. |
| Match KPI | Track both gross and dollar-weighted auto-match rate | Dollar-weighted is primary outcome metric. |

## 4) Matching Engine and Exception Handling

| Area | Decision | Notes |
|---|---|---|
| Matching algorithm | Deterministic candidate generation + optimization solver | Explainable many-to-many matching. |
| Discrepancy classifier | Rules + confidence + `unknown` class | Avoids false certainty for low-confidence cases. |
| Review queue | Priority triage queue | Rank by financial impact, age, and close proximity. |
| Overdue escalation | Processor-specific grace windows | Configurable defaults by provider. |
| Inconsistent provider data | Quarantine anomaly records | Prevent silent balancing; explicit operator handling. |
| Exception UX | Exceptions queue + severity notifications | Immediate email for close-blocking items + digest for others. |
| Resolution permissions | Merchant admin + assigned bookkeeper roles | All critical actions audited. |
| Closed-period late items | Prior-period adjustment in current period + optional reopen | Closed month remains stable by default. |

## 5) Close, Reporting, and Accounting Decisions

| Area | Decision | Notes |
|---|---|---|
| Close model | Hard close with explicit reopen | Stable month-end outputs. |
| Close eligibility | Threshold + approved exceptions | Default threshold to be configured (starting point: 98% dollar-weighted). |
| Report source of truth | Hybrid by period state | Open periods from reconciliation state; closed periods from immutable close snapshot + journal. |
| Snapshot strategy | Immutable close snapshot + generated artifacts | Reproducible audits and exact “as-closed” reporting. |
| Report generation | Async job + artifact storage + status polling | Avoid synchronous timeouts. |
| Accounting layer | Lightweight immutable journal layer | Double-entry enforced from day one; ledger-ready migration path. |
| COA mapping | Template + merchant override + versioning | Mapping version captured at close/export time. |

## 6) Ingestion, Idempotency, and Job Orchestration

| Area | Decision | Notes |
|---|---|---|
| Ingestion strategy | Webhooks + scheduled polling reconciliation | Fast updates plus completeness healing. |
| Initial backfill | Staged async backfill (7d first, then 30/90d) | Faster time-to-first-value. |
| Incremental cursors | Provider cursor/token when available + timestamp fallback | Timestamp fallback uses overlap window. |
| Overlap window | 48-hour overlap for timestamp fallback | Mitigates delayed/out-of-order updates. |
| Idempotency | Global idempotency keys + versioned event dedupe | Replay-safe across webhook + poll overlap. |
| Concurrency control | Strict serialization per merchant+provider | Prevents conflicting sync runs. |
| Distributed lock | PostgreSQL advisory locks | Aligned with Postgres-native queueing. |
| Failure handling | Partial success + structured run status | Error classes: retryable, re-auth-required, fatal. |
| Retry strategy | Adaptive throttling + jittered retries + fairness | Provider-aware and merchant-fair. |
| Queue payloads | Thin messages (IDs + version/checkpoint refs) | Worker fetches canonical state on execution. |
| Scheduler/runtime | Postgres-native queue/scheduler (`pg-boss` + scheduler) | Vendor-neutral path. |

## 7) Platform, Storage, and DevEx

| Area | Decision | Notes |
|---|---|---|
| Primary DB strategy | Postgres only for MVP | Analytics warehouse deferred. |
| Read scaling | Read replica for heavy read/report workloads | Protects write path. |
| Partitioning | Time-based partitioning from day one | Supports retention and scan performance. |
| Search | PostgreSQL full-text + GIN indexes | External search deferred. |
| Migrations | SQL-first migrations (`dbmate`/`node-pg-migrate`) | Needed for RLS/policy/partition control. |
| Repo topology | Single monorepo | Apps + shared packages. |
| Infrastructure | Container-first deployment | Provider-agnostic modules. |
| IaC | Terraform/OpenTofu modular stacks | Minimize lock-in. |
| Feature flags/config | Unleash + DB-backed domain config | Rollouts + transactional config separation. |
| Secrets | Secrets provider abstraction | Pointer IDs in DB; provider can be Vault/cloud/etc. |
| Object storage | S3-compatible storage + signed URLs | Portable artifact handling. |

## 8) Security, Privacy, and Retention

| Area | Decision | Notes |
|---|---|---|
| Token handling | Encrypted secrets via abstracted provider | No tenant tokens in env vars. |
| Audit scope | Immutable audit events for critical actions | Connection/auth changes, matches, overrides, close/reopen, exports, sync runs. |
| PII policy | Minimal PII by default + opt-in fields | Reduce default compliance surface. |
| PII backfill policy | Bounded retro backfill on opt-in (default 90 days) | Avoids full-history load spikes. |
| Raw payload retention | Globally configurable, default 90 days | Future per-tier/per-org policy planned. |
| Data deletion | Crypto-shred + legal-retention carveout | Supports GDPR/CCPA without breaking required financial records. |

## 9) Reliability, Validation, and Rollout Governance

| Area | Decision | Notes |
|---|---|---|
| Recovery target | Production-grade single-region HA | Target: RPO <= 15 min, RTO <= 2 hours. |
| Performance target | Moderate explicit SLA | `p95` sync <= 15 min; recon update <= 5 min; nightly sweep before 06:00 local. |
| Test strategy | Deterministic golden datasets | Versioned fixtures and expected outputs. |
| Algorithm rollout | Per-merchant algorithm pin + explicit rerun/upgrade | Avoid global surprise behavior shifts. |
| Algorithm approval gate | Two-stage validation | Golden replay + production shadow replay with diff thresholds. |
| Ops model | Hybrid triage | In-product resolution + internal runbooks/escalation dashboard. |

## 10) Auth Provider Decision (Deferred by Spike)

| Area | Decision | Notes |
|---|---|---|
| Provider choice | Deferred pending spike | Candidates: Clerk and Auth0 only. |
| Spike duration | 3 days | Timeboxed comparison. |
| Spike weighting | Implementation speed-first | Security/compliance still required, but speed is primary selection criterion. |

