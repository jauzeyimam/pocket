# US-7: Discrepancy Detection & Resolution

**Category:** Core Reconciliation
**Phase:** 2
**Priority:** P0
**Effort:** XL
**Workstream:** B+C

## User Story

**As a** merchant, **I want** ReconcileIQ to automatically detect and explain discrepancies between expected and actual deposits, **so that** I don't have to investigate every mismatch manually.

## Acceptance Criteria

- **Auto-classified discrepancy types:** Reserve hold (processor holding % of settlement), Chargeback debit (dispute-related deduction), Fee adjustment (rate change, monthly minimum, PCI fee), Timing lag (payout initiated but not yet posted), Split payout (processor split a large batch into two deposits), Refund offset (refund deducted from a future payout rather than the original one).
- Each discrepancy shows: amount, probable cause, processor reference, and suggested action (e.g., "This $250 shortfall is a chargeback from order #1234. Respond by March 15.").
- Discrepancy dashboard shows open items sorted by age and amount, with resolution status: Open → Investigating → Resolved / Ignored.
- Merchant can mark a discrepancy as "Resolved" with a note, or "Ignored" to remove from active view.

## Dependencies

- US-4: Automated Payout-to-Deposit Matching

## Related Stories

- US-6: Cross-Processor Unified Timeline
- US-8: Month-End Reconciliation Report
- US-12: Alert & Notification Preferences
