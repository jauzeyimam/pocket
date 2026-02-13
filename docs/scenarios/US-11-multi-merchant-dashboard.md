# US-11: Multi-Merchant Dashboard (Bookkeeper View)

**Category:** Settings & Account Management
**Phase:** 4
**Priority:** P1
**Effort:** L
**Workstream:** A+C

## User Story

**As a** bookkeeper managing multiple clients, **I want to** see all my clients' reconciliation status in one view, **so that** I can prioritize which accounts need attention this week.

## Acceptance Criteria

- Dashboard showing each client's name, connected processors, reconciliation status (% matched for current period), and number of open discrepancies.
- Click-through to individual merchant view.
- Invitation flow: bookkeeper invites client via email → client completes OAuth connections → data flows to bookkeeper's multi-merchant view.
- Bookkeeper has read-only + reconciliation actions (no ability to initiate transactions or modify processor settings).

## Dependencies

- US-1: Processor OAuth Connection

## Related Stories

- US-4: Automated Payout-to-Deposit Matching
- US-7: Discrepancy Detection & Resolution
- US-8: Month-End Reconciliation Report
