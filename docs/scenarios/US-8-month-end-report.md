# US-8: Month-End Reconciliation Report

**Category:** Reporting & Close
**Phase:** 3
**Priority:** P1
**Effort:** L
**Workstream:** B+C

## User Story

**As a** merchant or bookkeeper, **I want to** generate a month-end reconciliation report showing all matched payouts, outstanding items, and fee summaries, **so that** I can close my books accurately and give this to my accountant.

## Acceptance Criteria

- One-click report generation for any completed month.
- Report includes: processor-by-processor summary (gross sales, fees, refunds, net deposits), bank deposit match summary (X of Y payouts matched, Z unmatched), open discrepancies, total effective processing rate.
- Export as PDF and CSV. CSV formatted for QuickBooks/Xero import (matching journal entry format).
- Report highlights items needing attention before the month can be "closed" (unmatched payouts, unresolved discrepancies).

## Dependencies

- US-4: Automated Payout-to-Deposit Matching
- US-7: Discrepancy Detection & Resolution

## Related Stories

- US-9: QuickBooks/Xero Export Integration
- US-10: Processor Fee Summary & Effective Rate
