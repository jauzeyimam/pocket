# US-5: Payout Decomposition View

**Category:** Core Reconciliation
**Phase:** 1
**Priority:** P0
**Effort:** L
**Workstream:** B+C

## User Story

**As a** merchant, **I want to** drill into any payout and see every transaction that contributed to it, **so that** I understand exactly why Stripe deposited $4,237.18 instead of the $4,500 I expected.

## Acceptance Criteria

- Clicking a payout row expands to show: gross charges ($4,500.00), minus refunds (-$150.00), minus processing fees (-$112.82) = net payout ($4,237.18).
- Each line item is drillable to the individual transaction (charge ID, order reference, customer name if available, card brand, timestamp).
- Fee breakdown shows per-transaction fees and any fixed fees (monthly charges, PCI compliance fees, etc.).
- For Square Gross Settlement merchants: monthly fee debit is shown as a separate reconciliation item with the aggregated transactions it applies to.

## Dependencies

- US-3: Initial Data Sync & Historical Backfill

## Related Stories

- US-4: Automated Payout-to-Deposit Matching
- US-6: Cross-Processor Unified Timeline
