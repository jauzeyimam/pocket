# US-12: Alert & Notification Preferences

**Category:** Settings & Account Management
**Phase:** 4
**Priority:** P2
**Effort:** M
**Workstream:** A+B+C

## User Story

**As a** merchant, **I want to** configure which events trigger notifications, **so that** I'm alerted to problems without being spammed.

## Acceptance Criteria

- Configurable alerts: Payout failed to match within expected window, New chargeback detected, Effective rate increased >0.25% MoM, Month-end close ready, Connection health failure.
- Delivery: Email (MVP), Slack webhook (Phase 2).
- Default alert set pre-configured for new users; all alerts toggleable individually.

## Dependencies

- US-4: Automated Payout-to-Deposit Matching
- US-7: Discrepancy Detection & Resolution

## Related Stories

- US-1: Processor OAuth Connection
- US-7: Discrepancy Detection & Resolution
- US-8: Month-End Reconciliation Report
