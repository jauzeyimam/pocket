# US-2: Bank Account Connection via Plaid

**Category:** Onboarding & Connection
**Phase:** 1
**Priority:** P0
**Effort:** M
**Workstream:** A+C

## User Story

**As a** merchant, **I want to** connect my business bank account, **so that** ReconcileIQ can see my deposits and match them against processor payouts.

## Acceptance Criteria

- Merchant clicks "Connect Bank" → completes Plaid Link flow.
- System pulls transaction history for the last 90 days on initial connection.
- Only deposit (credit) transactions are surfaced in reconciliation view; outgoing debits are ignored unless they correspond to processor fee debits (e.g., Square gross settlement monthly debit).
- Multi-account support: merchant can connect checking + savings if processor payouts go to different accounts.

## Dependencies

None

## Related Stories

- US-1: Processor OAuth Connection
- US-3: Initial Data Sync & Historical Backfill
- US-4: Automated Payout-to-Deposit Matching
