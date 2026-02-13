# US-6: Cross-Processor Unified Timeline

**Category:** Core Reconciliation
**Phase:** 2
**Priority:** P0
**Effort:** L
**Workstream:** C

## User Story

**As a** merchant, **I want to** see all my transactions and payouts from all processors in a single chronological view, **so that** I can understand my total payment activity without switching between dashboards.

## Acceptance Criteria

- Unified transaction feed showing all charges, refunds, disputes, and payouts across all connected processors, color-coded by processor.
- Filterable by: processor, transaction type (charge/refund/chargeback/payout), date range, amount range, payment method (card brand, ACH, wallet).
- Daily/weekly/monthly summary cards showing: total gross sales, total fees, total refunds, total net deposits, and effective processing rate by processor.
- Search by amount, order ID, or customer name across all processors.

## Dependencies

- US-3: Initial Data Sync & Historical Backfill

## Related Stories

- US-5: Payout Decomposition View
- US-7: Discrepancy Detection & Resolution
- US-10: Processor Fee Summary & Effective Rate
