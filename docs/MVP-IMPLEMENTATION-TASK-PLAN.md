# ReconcileIQ MVP Implementation Task Plan

Date: February 13, 2026  
Status: Planning Draft  
Inputs: `docs/PRD.md`, `docs/scenarios/*.md`, `docs/PRD-DECISION-LOG.md`, `docs/HLD-MVP.md`

## 1) Planning Objectives

- Define an execution-ready task catalog from platform foundation through US-1 to US-12.
- Group tasks into clear categories and map them to independent workstreams.
- Preserve locked architecture decisions (Next.js BFF, Fastify API, TS workers, Postgres + RLS, batch cadence).

## 2) Task Categories

| Category | Scope | Primary Outputs |
|---|---|---|
| C1. Domain Models & Contracts | canonical models, DB schemas, API contracts, shared types | migrations, entity specs, OpenAPI, typed clients |
| C2. Core Services & Components | auth/session boundaries, API modules, worker framework, queue orchestration | service modules, job handlers, internal SDKs |
| C3. Processor/Bank Integrations | Stripe/Square/Shopify/Plaid OAuth + sync + normalization | connector adapters, sync checkpoints, raw+normalized ingest |
| C4. Reconciliation & Intelligence | matching engine, explainability, discrepancies, exception queues | match links, confidence scoring, discrepancy workflows |
| C5. Ledger/Close/Reporting | journal posting, hard close, snapshots, reports, exports | immutable closes, PDF/CSV artifacts, accounting exports |
| C6. Frontend Product Experience | dashboard flows, scenario UIs, role-aware UX, settings | Next.js pages/components + BFF handlers |
| C7. Quality, Security, and Operations | tests, observability, alerts, runbooks, release controls | golden tests, audit logs, SLO metrics, operational playbooks |

## 3) Foundation Backlog (Must Start Before Scenario Delivery)

### 3.1 C1 Domain Models & Contracts

- `FND-C1-001` Define canonical entities and enums: merchant/workspace, connection, settlement_event (signed), bank_transaction, match_link, discrepancy, anomaly, period_close, journal_entry, journal_line, report_artifact, audit_event.
- `FND-C1-002` Create SQL-first migration baseline (partitioned raw/event tables, RLS-enabled tenant tables, indexes for timeline/matching).
- `FND-C1-003` Implement shared `@repo/domain` package (TypeScript schemas and value objects; minor units + currency).
- `FND-C1-004` Define API v1 resource contracts and pagination standard (cursor/keyset for list endpoints).
- `FND-C1-005` Define optimistic concurrency contract (`version` fields + conflict responses).

### 3.2 C2 Core Services & Components

- `FND-C2-001` Create monorepo apps/packages: `web`, `api`, `worker`, `packages/domain`, `packages/api-client`, `packages/config`.
- `FND-C2-002` Build Fastify module skeletons: connections, settlements, matching, discrepancies, reporting, admin/health.
- `FND-C2-003` Build worker framework with `pg-boss` + scheduler and advisory lock utility (merchant+provider serialization).
- `FND-C2-004` Implement SecretsProvider abstraction and token pointer pattern.
- `FND-C2-005` Implement feature/config service (Unleash + DB-backed domain config).

### 3.3 C6 Frontend Foundations

- `FND-C6-001` Create Next.js app shell with BFF route handler conventions.
- `FND-C6-002` Add TanStack Query, typed API client, and auth-aware data fetching patterns.
- `FND-C6-003` Implement baseline layout/navigation and role-aware route guards.

### 3.4 C7 Quality/Security/Ops Foundations

- `FND-C7-001` CI pipeline: lint, typecheck, unit tests, migration checks.
- `FND-C7-002` Structured logging + correlation IDs across `web/api/worker`.
- `FND-C7-003` Baseline metrics/alerts: sync success/failure, queue lag, API errors, connector auth health.
- `FND-C7-004` Audit event framework for critical actions (connections, matches, overrides, close/reopen, exports).
- `FND-C7-005` Golden dataset harness scaffolding for reconciliation regression tests.

## 4) Scenario-Aligned Task Plan (US-1 to US-12)

Each scenario section includes category-tagged tasks that can be distributed to workstreams.

### US-1 Processor OAuth Connection

- `US1-C1-001` Define connection/provider token schemas, provider account identity fields, and connection health status model.
- `US1-C2-001` Build OAuth start/callback endpoints for Stripe, Square, Shopify; include CSRF/state validation.
- `US1-C2-002` Token storage via SecretsProvider + encrypted metadata pointer in DB.
- `US1-C2-003` Connection revoke/disconnect service semantics (stop sync, preserve history).
- `US1-C3-001` Provider-specific OAuth scopes and account metadata fetch adapters.
- `US1-C6-001` Connections UI: connect/disconnect actions, status/last-sync display.
- `US1-C7-001` Hourly connection health check job and notification trigger on revocation/failure.
- `US1-C7-002` Integration tests for OAuth callbacks, revoked token handling, and idempotent reconnect.

### US-2 Bank Account Connection via Plaid

- `US2-C1-001` Define bank account and bank transaction models (posted credits + processor-related debits policy).
- `US2-C2-001` Build Plaid Link token endpoint and public token exchange flow.
- `US2-C3-001` Implement Plaid account linking + initial posted transaction pull.
- `US2-C3-002` Implement bank transaction classifier for relevant debits (e.g., processor fee debits).
- `US2-C6-001` Bank connection UI and multi-account management.
- `US2-C7-001` Plaid webhook/sync monitoring and failure alerting.
- `US2-C7-002` Bank ingestion test fixtures (pending ignored, posted honored, debit inclusion rules).

### US-3 Initial Data Sync & Historical Backfill

- `US3-C2-001` Build staged backfill orchestrator (7d immediate, then 30d/90d async).
- `US3-C3-001` Connector sync checkpoints (provider cursor when available + 48h overlap fallback).
- `US3-C3-002` Raw ingest + normalization pipelines for payouts/transactions per provider.
- `US3-C3-003` Job-level idempotency and dedupe (webhook + polling overlap safe).
- `US3-C4-001` Trigger initial matching pass after each backfill stage.
- `US3-C6-001` Sync progress UI + status endpoint for provider-specific progress.
- `US3-C7-001` Load/performance tests for <10K txns over 90 days with `p95` tracking.

### US-4 Automated Payout-to-Deposit Matching

- `US4-C1-001` Finalize match_link schema with structured explainability payload.
- `US4-C4-001` Implement candidate generation rules (amount/date/calendar/settlement destination).
- `US4-C4-002` Implement many-to-many solver and confidence scoring (`High/Medium/Low/Unmatched`).
- `US4-C4-003` Implement sticky manual overrides and override clear path.
- `US4-C4-004` Implement overdue classification with processor-specific grace windows.
- `US4-C6-001` Matching UI states (green/yellow/red), manual confirm/override actions.
- `US4-C7-001` Golden tests for one-to-one, one-to-many, many-to-one, many-to-many.
- `US4-C7-002` Metrics: auto-match gross + dollar-weighted rates.

### US-5 Payout Decomposition View

- `US5-C2-001` Payout detail API for line-item decomposition and drill-down links.
- `US5-C3-001` Connector-specific decomposition enrichments (Stripe balance transactions, Square gross settlement fee debit, Shopify balance entries).
- `US5-C4-001` Decomposition aggregation logic (gross - refunds - fees = net).
- `US5-C6-001` Expandable payout row UI + transaction-level drilldown.
- `US5-C7-001` Reconciliation math verification tests for decomposition totals.

### US-6 Cross-Processor Unified Timeline

- `US6-C1-001` Unified timeline read model and filter schema.
- `US6-C2-001` Timeline query service (cursor pagination, filter normalization).
- `US6-C3-001` Search index support in Postgres (GIN/full-text on refs/metadata fields).
- `US6-C6-001` Timeline UI with filters (processor/type/date/amount/payment method).
- `US6-C6-002` Summary cards for daily/weekly/monthly totals.
- `US6-C7-001` Performance tests for timeline list and filtered queries.

### US-7 Discrepancy Detection & Resolution

- `US7-C1-001` Discrepancy/anomaly models and state machine (`Open -> Investigating -> Resolved/Ignored`).
- `US7-C4-001` Rule-based discrepancy classifier + confidence + `unknown` bucket.
- `US7-C4-002` Priority triage scoring (amount, age, close proximity).
- `US7-C4-003` Quarantine flow for integrity mismatches (non-silent handling).
- `US7-C6-001` Discrepancy queue UI with resolution notes/actions.
- `US7-C7-001` Notification hooks for close-blocking exceptions and daily digest classes.
- `US7-C7-002` Rule regression tests on known discrepancy fixture sets.

### US-8 Month-End Reconciliation Report

- `US8-C1-001` Period close model: close eligibility, hard-close marker, reopen metadata.
- `US8-C5-001` Close service: threshold + approved exceptions validation.
- `US8-C5-002` Immutable close snapshot writer.
- `US8-C5-003` Journal posting at close with double-entry enforcement.
- `US8-C5-004` Async report generation jobs (PDF/CSV) and artifact registry.
- `US8-C6-001` Close UI and report generation/download UX with status indicators.
- `US8-C7-001` Close/reopen audit events and report generation traceability checks.

### US-9 QuickBooks/Xero Export Integration (CSV in MVP)

- `US9-C1-001` COA mapping template + merchant override schema with versioning.
- `US9-C5-001` Export transformer from journal/snapshot data to QB/Xero-compatible CSV formats.
- `US9-C5-002` Export job + artifact creation + download auditing.
- `US9-C6-001` Export UI controls and mapping configuration UX.
- `US9-C7-001` Validation tests against sample QB/Xero import templates.

### US-10 Processor Fee Summary & Effective Rate

- `US10-C2-001` Metrics aggregation service for effective rate by processor/card brand/channel.
- `US10-C4-001` Fee analytics calculations and MoM trend logic.
- `US10-C6-001` Dashboard widgets and trend chart components.
- `US10-C7-001` Metric correctness tests with deterministic fixture calculations.

### US-11 Multi-Merchant Dashboard (Bookkeeper View)

- `US11-C1-001` Membership and role model for bookkeeper-client relationships.
- `US11-C2-001` Invite flow service and acceptance lifecycle.
- `US11-C2-002` Access policies for read-only plus reconciliation action permissions.
- `US11-C6-001` Multi-merchant status dashboard and merchant drill-through UI.
- `US11-C7-001` RLS and authorization tests across tenant boundaries.
- `US11-C7-002` Audit trails for invitations, membership changes, and role changes.

### US-12 Alert & Notification Preferences

- `US12-C1-001` Alert preference schema with default policy set.
- `US12-C2-001` Event-to-alert routing service (connection health, unmatched overdue, chargeback, rate increase, close ready).
- `US12-C2-002` Email delivery service integration + template system.
- `US12-C6-001` Alert settings UI (toggle per alert type).
- `US12-C7-001` Notification reliability tests and alert suppression/noise controls.

## 5) Cross-Scenario Platform Tasks (Run in Parallel)

- `XPLAT-001` Settlement destination registry (auto-learned + user-confirmed account mapping).
- `XPLAT-002` Data retention jobs (global 90-day raw default, policy-configurable).
- `XPLAT-003` Data deletion pipeline (crypto-shred + legal retention carveout).
- `XPLAT-004` Read replica routing policy for heavy read endpoints.
- `XPLAT-005` S3-compatible artifact storage + signed URL service.
- `XPLAT-006` Reconciliation algorithm versioning + merchant pin management.
- `XPLAT-007` Two-stage algo validation pipeline (golden replay + shadow replay with diff thresholds).

## 6) Proposed Independent Workstreams

### WS-A: Platform, Domain, and Security

Primary categories: C1, C2, C7  
Owns: foundations, RLS/authz, API contracts, observability, audit, retention/compliance.

Key task groups:
- `FND-C1-*`, `FND-C2-*`, `FND-C7-*`
- `US1-C1-*`, `US11-C1-*`, `US12-C1-*`
- `XPLAT-002`, `XPLAT-003`, `XPLAT-006`, `XPLAT-007`

### WS-B: Connectors and Data Pipeline

Primary categories: C2, C3, C7  
Owns: OAuth connector adapters, Plaid, sync/backfill, normalization, idempotent ingest.

Key task groups:
- `US1-C3-*`, `US2-C3-*`, `US3-C3-*`
- connector reliability and sync SLO instrumentation
- webhook + polling reconciliation pipeline

### WS-C: Reconciliation Intelligence

Primary categories: C4, C1, C7  
Owns: match engine, explainability, discrepancy/anomaly engine, triage scoring.

Key task groups:
- `US4-C4-*`, `US5-C4-*`, `US7-C4-*`
- matching/discrepancy golden tests and KPI instrumentation

### WS-D: Ledger, Close, Reporting, Exports

Primary categories: C5, C1, C2, C7  
Owns: period close, journal posting, reports/artifacts, accounting exports, fee analytics services.

Key task groups:
- `US8-C5-*`, `US9-C5-*`, `US10-C2-*`, `US10-C4-*`
- `XPLAT-005`
- optional future: Blnk shadow-post spike integration

### WS-E: Product Frontend and UX

Primary categories: C6  
Owns: all scenario UI/BFF integration, workflow clarity, role-aware UX.

Key task groups:
- `FND-C6-*`
- `US1-C6-*` through `US12-C6-*`

## 7) Execution Sequence (Recommended)

### Stage 0: Foundations

- Complete minimum: `FND-C1-*`, `FND-C2-*`, `FND-C6-*`, `FND-C7-*`.
- Exit gate: deployable skeleton with auth/session boundary, queue framework, and migration baseline.

### Stage 1: Onboarding + Core Data Flow

- Deliver US-1, US-2, US-3 in parallel across WS-B/WS-E with WS-A support.
- Exit gate: merchant can connect processor + bank, run initial sync, and view sync progress.

### Stage 2: Core Reconciliation

- Deliver US-4 and US-5 with WS-C leading.
- Exit gate: many-to-many matching with manual overrides and payout decomposition live.

### Stage 3: Intelligence + Unified Operations

- Deliver US-6 and US-7.
- Exit gate: unified timeline, discrepancy triage, and exception handling live.

### Stage 4: Close + Reporting + Accounting

- Deliver US-8, US-9, US-10.
- Exit gate: hard-close workflow, immutable reports, and accounting CSV exports live.

### Stage 5: Multi-Merchant + Alerts

- Deliver US-11 and US-12.
- Exit gate: bookkeeper dashboard, invite flow, and notification preferences live.

## 8) Scenario-to-Task Traceability Matrix

| Scenario | Primary Categories | Lead Workstream | Depends On |
|---|---|---|---|
| US-1 | C1/C2/C3/C6/C7 | WS-B + WS-E | Stage 0 foundations |
| US-2 | C1/C2/C3/C6/C7 | WS-B + WS-E | US-1 partial |
| US-3 | C2/C3/C4/C6/C7 | WS-B | US-1, US-2 |
| US-4 | C1/C4/C6/C7 | WS-C | US-2, US-3 |
| US-5 | C2/C3/C4/C6/C7 | WS-C + WS-E | US-3 |
| US-6 | C1/C2/C3/C6/C7 | WS-E + WS-B | US-3 |
| US-7 | C1/C4/C6/C7 | WS-C | US-4 |
| US-8 | C1/C5/C6/C7 | WS-D | US-4, US-7 |
| US-9 | C1/C5/C6/C7 | WS-D | US-8 |
| US-10 | C2/C4/C6/C7 | WS-D + WS-E | US-3 |
| US-11 | C1/C2/C6/C7 | WS-A + WS-E | US-1 |
| US-12 | C1/C2/C6/C7 | WS-A + WS-E | US-4, US-7 |

## 9) Recommended Next Planning Artifacts

- Convert each scenario task set into sprint-ready tickets (`Task ID`, `owner`, `estimate`, `dependency`).
- Add Definition of Done checklists per scenario tied to acceptance criteria.
- Add per-stage release readiness checklist (functional + reliability + security gates).
