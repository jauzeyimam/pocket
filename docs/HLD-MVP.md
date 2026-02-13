# ReconcileIQ MVP High-Level Design (HLD)

Date: February 13, 2026  
Status: Draft v0.1  
Scope: MVP (Stripe, Square, Shopify Payments, Plaid; US-only operating scope)

## 1) Goals and Non-Goals

### Goals
- Reconcile processor settlement events to bank transactions with many-to-many support.
- Deliver batch-based freshness (hourly incremental + nightly hard-close sweep).
- Provide auditable, explainable matching and discrepancy workflows.
- Support month-end hard close with immutable snapshots and export artifacts.

### Non-Goals (MVP)
- Real-time reconciliation guarantees.
- Non-US banking operations.
- Full multi-currency operational support.
- Full general-ledger engine beyond minimal ledger-ready journal layer.

## 2) System Architecture

### 2.1 Logical Components

- `web`: Next.js app (SSR + client hybrid) and BFF route handlers.
- `api`: Fastify REST API (`/v1`) for domain operations.
- `worker`: TypeScript batch workers for ingestion, matching, reporting, and projection jobs.
- `postgres-primary`: source of truth (OLTP + event/raw + core reporting reads/writes).
- `postgres-replica`: read-heavy endpoints (timelines, reports, analytics views).
- `object-storage`: S3-compatible store for report artifacts/snapshots.
- `feature-flags`: Unleash for rollout controls.
- `secrets-provider`: abstracted secret backend for OAuth/Plaid tokens.

### 2.2 Component Diagram

```mermaid
flowchart LR
  U[Merchant / Bookkeeper] --> W[Next.js Web + BFF]
  W --> A[Fastify API v1]
  W --> O[(S3-Compatible Object Storage)]

  A --> P[(Postgres Primary)]
  A --> R[(Postgres Read Replica)]
  A --> F[Unleash]
  A --> S[Secrets Provider Adapter]

  SCH[Scheduler] --> Q[pg-boss Queue]
  Q --> WK[Worker Service]
  WK --> P
  WK --> O
  WK --> S

  STR[Stripe Webhooks]
  SQ[Square Webhooks]
  SH[Shopify Webhooks]
  STR --> A
  SQ --> A
  SH --> A
```

## 3) Service Boundaries and Runtime

### 3.1 Web (Next.js + BFF)
- Owns browser session and auth cookies.
- Enforces browser-to-BFF-only call policy.
- Calls API with trusted internal user/org/role context.
- Renders SSR shell; client-side grids/charts use TanStack Query.

### 3.2 API (Fastify)
- Domain APIs: connections, settlements, bank txns, matches, discrepancies, close/reopen, reports, exports.
- Schema-first route contracts with generated OpenAPI and typed clients.
- Enforces RLS context, optimistic concurrency (`version` checks), and policy guards.

### 3.3 Worker
- Jobs: connector sync, backfill, normalization, matching, discrepancy classification, report generation, projections.
- Strict serialization per `merchant_id + provider`.
- Idempotent processing with global dedupe keys and advisory locks.

## 4) Data Architecture

### 4.1 Storage Patterns
- Immutable raw ingest tables (time-partitioned).
- Immutable normalized event tables (time-partitioned).
- Mutable “current state” projection tables for UI and operational queries.
- Immutable close snapshots + immutable journal entries/lines for closed periods.

### 4.2 Core Entities (Conceptual)
- `merchant`, `workspace_location`
- `connection` (processor/bank)
- `settlement_event` (signed amount, provider, expected post date, status)
- `bank_transaction` (credits + processor-related debits only)
- `match_link` (many-to-many links with confidence and explainability reference)
- `discrepancy` / `anomaly`
- `period_close`, `close_snapshot`
- `journal_entry`, `journal_line` (double-entry enforced)
- `report_artifact`
- `audit_event`

### 4.3 Tenancy and Access
- Shared schema with PostgreSQL RLS on tenant-scoped tables.
- Bookkeeper access via explicit memberships/roles, not data duplication.
- Critical mutations tracked in immutable audit events.

## 5) End-to-End Data Flows

### 5.1 Ingestion and Normalization Flow

```mermaid
flowchart TD
  A[Webhook or Scheduled Sync Trigger] --> B[Enqueue Job: merchant+provider+window]
  B --> C[Worker Acquires Advisory Lock]
  C --> D[Fetch Provider Data using Cursor/Checkpoint]
  D --> E[Persist Raw Payload Immutable]
  E --> F[Normalize to Canonical Events]
  F --> G[Idempotency/Dedupe Check]
  G --> H[Append Normalized Event]
  H --> I[Upsert Current-State Projections]
  I --> J[Emit Audit + Sync Run Status]
  D --> K[Retry/Backoff on 429/5xx]
  K --> D
```

### 5.2 Matching and Exception Flow

```mermaid
flowchart TD
  A[Settlement + Bank Projections Ready] --> B[Generate Candidate Graph]
  B --> C[Deterministic Rules]
  C --> D[Many-to-Many Optimization Solver]
  D --> E[Score + Confidence Assignment]
  E --> F{High Confidence?}
  F -->|Yes| G[Auto-Confirm Match]
  F -->|No| H[Manual Review Queue]
  G --> I[Structured Explainability Record]
  H --> I
  I --> J[Discrepancy/Anomaly Classification]
  J --> K[Priority Triage Queue + Notifications]
```

### 5.3 Period Close and Reporting Flow

```mermaid
flowchart TD
  A[User Requests Close] --> B[Validate Threshold + Approved Exceptions]
  B --> C{Eligible?}
  C -->|No| D[Return Blocking Items]
  C -->|Yes| E[Freeze Period State]
  E --> F[Write Immutable Close Snapshot]
  F --> G[Post Immutable Journal Entries]
  G --> H[Generate PDF/CSV via Async Job]
  H --> I[Store Artifact in Object Storage]
  I --> J[Signed URL + Audit Event]
  L[Late Adjustment Arrives] --> M[Create Prior-Period Adjustment in Current Open Period]
```

## 6) Matching Engine Design (MVP)

### 6.1 Inputs
- Canonical settlement events (signed amounts, expected arrival/business date, provider metadata).
- Posted bank transactions (credits and processor-related debits).
- Merchant timezone and US Federal Reserve business calendar.

### 6.2 Process
- Candidate generation using amount/date/provider heuristics.
- Solver selects optimal many-to-many links under constraints.
- Confidence scoring and explainability payload persisted.
- Auto-confirm only `High`; others go to triage.

### 6.3 Outputs
- `match_link` records (manual/auto source, confidence, version).
- `discrepancy` records with type, amount impact, and suggested next action.
- `anomaly` records for data integrity mismatches (quarantine model).

## 7) Close, Reporting, and Accounting

- Hard-close with explicit reopen.
- Close eligibility: threshold + approved exceptions policy.
- Open periods report from reconciliation projections.
- Closed periods report from immutable close snapshot and journal.
- Journal layer is immutable and double-entry validated at write-time.
- COA mapping is template-based with merchant overrides and mapping version capture.

## 8) Reliability and Operations

### 8.1 SLO Targets
- Incremental sync completion: `p95 <= 15 min` per merchant/provider.
- Reconciliation update availability: `p95 <= 5 min` after sync.
- Nightly sweep: complete before `06:00` merchant local time.

### 8.2 Recovery Targets
- Production-grade single-region HA posture.
- Target `RPO <= 15 min`, `RTO <= 2 hours`.

### 8.3 Failure Handling
- Partial-success sync runs with structured status and error classes.
- Retryable errors use adaptive throttling + jittered backoff.
- Re-auth-required failures generate connection-health alerts.

## 9) Security and Privacy

- Tokens stored via secrets-provider abstraction; DB stores references, not raw secrets.
- Minimal PII by default in normalized records; optional fields via explicit opt-in.
- Optional PII enables bounded retro backfill (default 90 days).
- Data deletion uses crypto-shred with legal-retention carveout.
- Critical actions emit immutable audit events.

## 10) Deployment and Portability

- Container-first deployment model.
- Terraform/OpenTofu modular IaC.
- Postgres-native queueing and scheduling (`pg-boss` + scheduler).
- S3-compatible object storage to avoid cloud lock-in.

## 11) Open Items Before Detailed Design

- Auth provider selection after 3-day spike: Clerk vs Auth0 (speed-first weighting).
- Final numeric threshold values for close eligibility and alert severities.
- Provider-specific grace-window defaults for overdue mismatch escalation.
- Exact schema definitions and index plans for partitioned raw/event tables.

## 12) Traceability

- Decision source: `docs/PRD-DECISION-LOG.md`.
- This HLD is constrained to locked MVP decisions in that log.
