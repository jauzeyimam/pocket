# ADR-0001: Blnk Core as Ledger Engine (Feasibility)

- Date: 2026-02-13
- Status: Proposed (Evaluation only, not adopted)
- Owners: Architecture
- Related: `docs/PRD-DECISION-LOG.md`, `docs/HLD-MVP.md`

## Context

ReconcileIQ MVP decisions already lock:
- Custom ingestion + matching engine (including many-to-many matching).
- Hard-close monthly periods with immutable snapshots.
- Lightweight but immutable journal layer with double-entry validation.
- Vendor-neutral deployment and infrastructure posture.

We are evaluating whether Blnk Core can accelerate the ledger/journal portion without replacing core reconciliation logic.

## Decision Question

Should ReconcileIQ use Blnk Core as the ledger implementation for MVP/near-MVP phases?

## Decision Drivers

- Reduce time-to-market for ledger correctness.
- Preserve accounting integrity (double-entry, immutable posting behavior).
- Avoid breaking existing architecture decisions.
- Minimize lock-in.
- Keep control of reconciliation-specific workflows (matching, discrepancies, close semantics).

## Feasibility Summary

### What Blnk likely helps with

- Double-entry style posting model and balance management.
- Chart-of-accounts style modeling through ledgers/accounts.
- API-driven integration and self-hosting.

### What Blnk does not replace for us

- Processor connector ingestion pipeline.
- Many-to-many payout/deposit matching explainability workflows.
- ReconcileIQ-specific period close/reopen semantics and close snapshots.
- Discrepancy classification and operations UX.

## Requirement Fit

| ReconcileIQ requirement | Fit with Blnk | Notes |
|---|---|---|
| Immutable financial postings | Strong | Good fit for journal posting discipline. |
| Double-entry enforcement | Strong | Aligns with locked journal constraints. |
| Chart of accounts support | Strong | Can model GL-like account structure. |
| Many-to-many reconciliation | Partial/Weak | Blnk docs describe 1:1, 1:N, N:1 strategies; no explicit N:N strategy. |
| Hard-close snapshot semantics | Partial | Needs ReconcileIQ-owned close logic and snapshot model. |
| Tenant model (merchant + bookkeeper) | Partial | Must design strict workspace mapping and access boundaries in our system. |
| Vendor neutrality | Strong | Open-source/self-host direction aligns with current posture. |

## Architecture Fit (If Used)

Use Blnk as a dedicated ledger service behind an internal adapter. Keep reconciliation state and workflow ownership inside ReconcileIQ.

```mermaid
flowchart LR
  W[Next.js + BFF] --> A[Fastify API]
  A --> P[(ReconcileIQ Postgres)]
  A --> Q[pg-boss Queue]
  Q --> WK[Workers: ingestion/matching/close]
  WK --> P

  WK --> LA[Ledger Adapter]
  LA --> BL[Blnk Core API]
  BL --> BP[(Blnk Postgres/Redis)]

  WK --> OS[(Object Storage)]
```

## Boundary Proposal

- ReconcileIQ remains source of truth for:
  - ingest/raw events,
  - normalized settlement/bank events,
  - match links and explainability,
  - discrepancies/anomalies,
  - period close snapshots and close policy.
- Blnk (if adopted) becomes execution engine for:
  - journal posting and balance-impact validation.
- ReconcileIQ stores Blnk references on journal rows for traceability.

## Data Mapping (Conceptual)

| ReconcileIQ | Blnk concept | Notes |
|---|---|---|
| `workspace` / merchant | tenant-scoped namespace convention | Use explicit workspace key prefix in all Blnk entities. |
| `coa_account` | ledger/account | Maintain deterministic account code mapping. |
| `journal_entry` | transaction/posting group | Keep idempotency key from ReconcileIQ. |
| `journal_line` | debit/credit posting lines | Enforce balanced entries before send and verify after write. |
| `period_close_id` | metadata/tag | Attach close id to all close-generated postings. |

## Integration Options

### Option A: Native ReconcileIQ journal only

- No Blnk integration.
- Lowest operational complexity.
- No external ledger dependency.

### Option B: Blnk as primary ledger (direct adoption)

- Journal writes go to Blnk at close/post time.
- ReconcileIQ persists references and reporting reads can use ReconcileIQ snapshots.
- Fastest path to leverage Blnk capabilities, but introduces service dependency.

### Option C: Shadow-post phase-in (recommended evaluation path)

- Keep ReconcileIQ journal authoritative initially.
- Mirror (shadow) postings to Blnk in parallel.
- Compare balances and posting outcomes over a trial window.
- Promote Blnk to primary only after parity thresholds are met.

## Recommendation

Proceed with Option C (shadow-post evaluation), then decide go/no-go.

Reason:
- Preserves delivery certainty for MVP while collecting evidence on Blnk fit.
- De-risks lock-in and migration if reconciliation-specific needs outgrow Blnk assumptions.

## Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Reconciliation feature mismatch (many-to-many semantics) | High | Keep matching engine in ReconcileIQ; use Blnk only for journal postings. |
| Operational overhead (new service + backing stores) | Medium | Keep deployment isolated and optional behind adapter flag. |
| Data consistency across systems | High | Idempotency keys, outbox pattern, and reconciliation job to detect drift. |
| Tenant isolation mistakes | High | Deterministic tenant namespace mapping + automated access tests. |
| Performance bottlenecks on close jobs | Medium | Async posting jobs + backpressure + retry policies. |

## Security and Compliance Notes

- Blnk must run in private network segments; no direct browser access.
- ReconcileIQ continues to own authn/authz and audit events.
- Ledger adapter should sign/trace all posting requests with correlation IDs.
- Sensitive payload minimization remains governed by ReconcileIQ policies.

## Evaluation Plan (Timeboxed)

- Duration: 5 business days.
- Scope:
  - Deploy Blnk in non-prod.
  - Implement ledger adapter with idempotent post API.
  - Map one close cycle to Blnk postings.
  - Run shadow parity checks on sample months.
- Exit Criteria:
  - 100% balanced posting parity on golden datasets.
  - No unrecoverable idempotency conflicts in replay tests.
  - Acceptable operational complexity (single on-call runbook).
  - No required changes to locked reconciliation flows.

## Decision Outcome Template (to fill after spike)

- Outcome: Adopt / Defer / Reject
- Rationale:
- Required changes to HLD:
- Migration plan:
- Rollback plan:

## References (as reviewed on 2026-02-13)

- Install: https://docs.blnkfinance.com/home/install
- General ledger docs: https://docs.blnkfinance.com/ledgers/general-ledger
- Reconciliations overview: https://docs.blnkfinance.com/reconciliations/overview
- Reconciliation strategies: https://docs.blnkfinance.com/reconciliations/strategies
- Matching rules: https://docs.blnkfinance.com/reconciliations/matching-rules
- Advanced configuration: https://docs.blnkfinance.com/advanced/configuration
- Security guidance: https://docs.blnkfinance.com/advanced/secure-blnk
- Changelog: https://docs.blnkfinance.com/changelog/blnk-core
- Repository: https://github.com/blnkfinance/blnk
