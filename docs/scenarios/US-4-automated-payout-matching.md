# US-4: Automated Payout-to-Deposit Matching

**Category:** Core Reconciliation
**Phase:** 1
**Priority:** P0
**Effort:** XL
**Workstream:** B+C

## User Story

**As a** merchant, **I want** each processor payout to be automatically matched to a bank deposit, **so that** I can see at a glance which payouts have landed in my account.

## Acceptance Criteria

- System matches processor payout (amount + expected arrival date) against bank deposits (amount + posted date) using configurable tolerance: exact amount match within a ±$0.01 window, and date match within a ±3 business day window.
- Match confidence levels: **High** (exact amount + date match), **Medium** (amount match, date within window), **Low** (partial amount match — may be split deposit or combined payout), **Unmatched**.
- Matched payouts marked green. Unmatched payouts after expected settlement window flagged yellow (pending) then red (overdue).
- Merchant can manually confirm or override any match.

## Dependencies

- US-2: Bank Account Connection via Plaid
- US-3: Initial Data Sync & Historical Backfill

## Related Stories

- US-5: Payout Decomposition View
- US-7: Discrepancy Detection & Resolution
