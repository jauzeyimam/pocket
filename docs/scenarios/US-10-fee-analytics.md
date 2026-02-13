# US-10: Processor Fee Summary & Effective Rate

**Category:** Reporting & Close
**Phase:** 3
**Priority:** P1
**Effort:** M
**Workstream:** B+C

## User Story

**As a** merchant, **I want to** see my effective processing rate by processor, by card brand, and by channel, **so that** I can identify cost optimization opportunities.

## Acceptance Criteria

- Dashboard widget: effective rate = (total fees / total gross volume) for each connected processor.
- Breakdown by card brand (Visa, MC, Amex, Discover) showing cost differentials.
- Month-over-month trend showing if effective rates are increasing.
- This feature is the wedge into the PayScope fee audit product (compound play).

## Dependencies

- US-3: Initial Data Sync & Historical Backfill

## Related Stories

- US-6: Cross-Processor Unified Timeline
- US-8: Month-End Reconciliation Report
- US-9: QuickBooks/Xero Export Integration
