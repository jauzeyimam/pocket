# US-1: Processor OAuth Connection

**Category:** Onboarding & Connection
**Phase:** 1
**Priority:** P0
**Effort:** M
**Workstream:** A+C

## User Story

**As a** merchant, **I want to** connect my Stripe/Square/Shopify account using OAuth, **so that** ReconcileIQ can securely pull my transaction and payout data without me sharing credentials.

## Acceptance Criteria

- Merchant clicks "Connect Stripe" → redirected to Stripe's OAuth flow. On approval, we receive an access token with read-only scope (balance transactions, payouts, charges, refunds).
- Same flow for Square (OAuth 2.0, `PAYMENTS_READ` + `PAYOUTS_READ` scopes) and Shopify (OAuth, `shopify_payments_payouts` scope).
- Connected status visible in "Connections" dashboard showing processor name, connected account ID, connection health, and last sync timestamp.
- Disconnect option available. Disconnecting stops data sync but preserves historical data.
- If OAuth token is revoked externally, system detects failure within 1 hour and notifies merchant via email.

## Dependencies

None

## Related Stories

- US-2: Bank Account Connection via Plaid
- US-3: Initial Data Sync & Historical Backfill
