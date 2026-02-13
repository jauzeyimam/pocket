# ADR-0001 Spike Plan: Blnk Ledger Evaluation

- Date: 2026-02-13
- Status: Draft
- Timebox: 5 business days
- Depends on: `docs/adr/ADR-0001-blnk-core-ledger-feasibility.md`

## Goal

Validate whether Blnk can serve as ReconcileIQ's ledger engine (shadow mode first) without changing locked MVP reconciliation workflows.

## Scope

In scope:
- Non-prod Blnk deployment.
- Internal ledger adapter in ReconcileIQ worker/api boundary.
- Shadow posting from close flow to Blnk.
- Parity validation versus ReconcileIQ native journal.

Out of scope:
- Replacing matching/discrepancy engine.
- Changing hard-close policy semantics.
- Production cutover.

## Success Criteria

All must pass for "Adopt":
- 100% balanced posting parity on golden datasets.
- 0 unrecoverable idempotency failures across replay tests.
- `p95` shadow-post latency acceptable for close pipeline (target <= 2s per journal entry group at test scale).
- No required change to locked decisions in `docs/PRD-DECISION-LOG.md`.
- Operational complexity acceptable (single runbook, clear pager ownership).

## Day-by-Day Plan

### Day 1: Environment + Contracts

Deliverables:
- Blnk running in non-prod with network isolation.
- ReconcileIQ `LedgerAdapter` interface defined.
- Config + feature flag wiring for `ledger_mode=native|shadow|blnk_primary`.

Tasks:
- Provision Blnk dependencies (Postgres/Redis) and service.
- Add secrets/config for Blnk API endpoint and keys.
- Define adapter methods:
  - `ensureCoa(workspaceId, mappingVersion)`
  - `postJournal(entry, lines, idempotencyKey, metadata)`
  - `getPostingStatus(idempotencyKey)`
- Add correlation IDs through API/worker logs.

Acceptance:
- Health checks pass.
- Adapter compiles with stub implementation.

### Day 2: Mapping + Write Path

Deliverables:
- Deterministic ReconcileIQ-to-Blnk mapping.
- Shadow write path from close pipeline.

Tasks:
- Implement COA/account code mapping table and mapper.
- Implement journal serialization:
  - signed minor units
  - debit/credit direction
  - `period_close_id`, `workspace_id`, `journal_entry_id` metadata
- Add idempotency key scheme:
  - `workspace_id:period_close_id:journal_entry_id:v1`
- Implement retry policy and dead-letter handling for shadow-post failures.

Acceptance:
- Synthetic close run writes mirrored postings to Blnk.
- Replays do not duplicate postings.

### Day 3: Parity Validation Harness

Deliverables:
- Automated parity checker and drift report.
- Golden dataset execution with comparison output.

Tasks:
- Add parity job comparing:
  - entry counts
  - total debits/credits by account
  - net account movements by period
  - idempotency replay outcomes
- Generate report artifact (`json` + markdown summary).
- Run on existing golden reconciliation datasets.

Acceptance:
- Parity report generated for at least 3 scenario sets:
  - standard month close
  - prior-period adjustment
  - retry/replay with injected failures

### Day 4: Failure Injection + Ops

Deliverables:
- Failure-mode validation and runbooks.
- Alerting hooks and triage paths.

Tasks:
- Inject failures:
  - Blnk timeout/unavailable
  - partial write/retry
  - stale idempotency conflicts
- Confirm expected behavior:
  - native close remains authoritative
  - shadow failures recorded as non-blocking exceptions
  - operator visibility in internal dashboard/logs
- Draft runbook sections:
  - symptom -> diagnosis -> recovery actions

Acceptance:
- No close blockage in shadow mode under injected outages.
- All failure classes are detectable and actionable.

### Day 5: Evaluation + Decision Package

Deliverables:
- Final spike report.
- Go/No-Go recommendation.
- If "Go", migration phases and rollback plan.

Tasks:
- Summarize metrics/results vs success criteria.
- Score risks (operational, product-fit, lock-in, performance).
- Produce recommended next step:
  - Adopt in shadow for beta only,
  - Defer,
  - Reject.
- Update ADR-0001 "Decision Outcome Template".

Acceptance:
- Architecture review signoff with explicit decision.

## Technical Design Notes

### Adapter Contract (proposed)

```ts
type LedgerMode = "native" | "shadow" | "blnk_primary";

interface LedgerAdapter {
  ensureCoa(input: {
    workspaceId: string;
    mappingVersion: string;
  }): Promise<void>;

  postJournal(input: {
    workspaceId: string;
    periodCloseId: string;
    journalEntryId: string;
    idempotencyKey: string;
    currency: string;
    lines: Array<{
      accountCode: string;
      direction: "debit" | "credit";
      amountMinor: bigint;
      metadata?: Record<string, string>;
    }>;
    metadata?: Record<string, string>;
  }): Promise<{
    providerRef: string;
    status: "posted" | "duplicate" | "pending";
  }>;
}
```

### Required Observability

- Metrics:
  - `ledger_shadow_post_total{status}`
  - `ledger_shadow_post_latency_ms`
  - `ledger_parity_drift_total{type}`
  - `ledger_idempotency_conflict_total`
- Logs:
  - correlation ID, workspace ID, period close ID, idempotency key, provider ref
- Alerts:
  - shadow-post failure rate > threshold
  - parity drift detected on golden or sampled production snapshots

### Test Matrix

| Scenario | Expected Result |
|---|---|
| Standard close with balanced entries | 100% parity, no drift |
| Retry same close payload | duplicate-safe, no additional postings |
| Partial network failure then retry | eventual parity, no close corruption |
| Prior-period adjustment posting | correct tagging to current period + reference metadata |
| Unknown account code mapping | explicit failure class, no silent fallback |
| High-volume month close sample | latency within threshold and no queue starvation |

### Go/No-Go Rubric

Score each 1-5 (higher is better):
- Functional fit with ReconcileIQ ledger requirements.
- Idempotency and replay safety.
- Operational complexity.
- Performance under batch close load.
- Future flexibility / lock-in profile.

Decision guidance:
- `>=22`: Go (shadow rollout to beta cohort).
- `16-21`: Defer with targeted fixes and re-test.
- `<=15`: Reject for MVP path.

### Rollout Plan If "Go"

1. Enable `shadow` mode for internal test workspaces.
2. Expand shadow to select beta merchants (no user-visible behavior change).
3. Run weekly parity review.
4. Consider `blnk_primary` only after sustained zero-critical drift window.

### Rollback Plan

- Immediate toggle to `native` ledger mode.
- Keep shadow pipeline disabled but data preserved for forensic analysis.
- Re-run parity on affected close windows before any re-enable.

### Owners

- Platform: deploy and operate Blnk non-prod.
- Backend: adapter, posting path, parity harness.
- Data/Finance QA: golden dataset validation and accounting parity signoff.
- Architecture: final recommendation and ADR update.
