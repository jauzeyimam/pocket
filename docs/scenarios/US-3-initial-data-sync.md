# US-3: Initial Data Sync & Historical Backfill

**Category:** Onboarding & Connection
**Phase:** 1
**Priority:** P0
**Effort:** L
**Workstream:** A

## User Story

**As a** merchant, **I want** ReconcileIQ to pull my last 90 days of transaction and payout history, **so that** I can reconcile recent periods without waiting for new data to accumulate.

## Acceptance Criteria

- On first connection, system fetches 90 days of payouts and associated transactions from each connected processor.
- Progress indicator: "Syncing Stripe: 847 transactions…"
- Historical payouts are auto-matched against historical bank deposits where possible.
- Sync completes within 5 minutes for typical SMB volume (<10K transactions/90 days).

## Dependencies

- US-1: Processor OAuth Connection

## Related Stories

- US-2: Bank Account Connection via Plaid
- US-4: Automated Payout-to-Deposit Matching
- US-5: Payout Decomposition View
