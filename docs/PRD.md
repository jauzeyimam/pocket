# ReconcileIQ — Product Requirements Document

**Multi-Processor Payment Reconciliation for Small Businesses**

| Field | Value |
|-------|-------|
| **Author** | Jauzey |
| **Version** | 1.0 |
| **Status** | Draft |
| **Date** | February 8, 2026 |
| **Target Ship** | Q2 2026 |
| **MVP Timeline** | 10–12 weeks |

---

## 1. Product Overview

### 1.1 Problem Statement

Small businesses accepting payments through multiple processors and channels face a persistent, manual, and error-prone reconciliation problem. Each processor deposits net amounts into a merchant's bank account after deducting fees, holds, chargebacks, and reserves on different schedules and in different batch configurations. The merchant sees seemingly random deposits and has no systematic way to trace them back to the underlying gross transactions.

Today this problem is "solved" in three inadequate ways:

- **Manual spreadsheets:** The merchant or bookkeeper downloads CSVs from each processor dashboard, pulls bank statements, and manually cross-references. This takes 4–10 hours per month for a typical multi-channel SMB and produces a 3–5% error rate.
- **Basic accounting software:** QuickBooks and Xero offer bank feed auto-categorization, but they match deposits at the bank statement level. They do not decompose a single Stripe payout of $4,237.18 into 47 individual charges, 3 refunds, and $112.34 in fees. The merchant marks the deposit as "reconciled" without understanding its composition.
- **Enterprise platforms:** BlackLine ($50K+/year), HighRadius, Ledge, and FloQast provide automated multi-source reconciliation, but they require ERP integration (NetSuite, SAP), 3–6 month implementations, and dedicated finance teams. They are architected for companies processing $30M+ annually.

**The gap** is a self-serve, multi-processor payment reconciliation platform priced and designed for SMBs processing $500K–$10M annually across 2–5 payment channels.

### 1.2 Product Vision

> *"ReconcileIQ makes your deposits make sense. Connect your processors and your bank, and we'll show you exactly which sales turned into which deposits, what was deducted, and why."*

ReconcileIQ is a payment operations platform that automatically matches gross transactions from payment processors to net bank deposits, surfaces discrepancies with explanations, and accelerates month-end financial close for small businesses.

### 1.3 Target Customer

**Primary:** Small businesses processing $500K–$10M annually through 2–5 payment channels. Examples: a restaurant using Toast (in-store) + Shopify (online orders) + PayPal (catering invoices); a retailer with Square POS + Shopify e-commerce; a service business using Stripe for online billing + Square for on-site payments.

**Secondary:** Bookkeepers and fractional CFOs managing 5–20 small business clients who each use different processor combinations. This segment values the multi-merchant dashboard and has outsized word-of-mouth influence.

**Exclusions (MVP):** Enterprise merchants (>$10M, ERP-integrated), single-processor-only merchants (Stripe's own dashboard is sufficient), and international multi-currency merchants (Phase 2).

### 1.4 Success Metrics

| Metric | MVP Target | 6-Month | 12-Month |
|--------|-----------|---------|----------|
| Active merchants | 50 beta | 200 paying | 1,000 paying |
| Auto-match rate | ≥85% | ≥92% | ≥97% |
| Reconciliation time saved | 60% reduction | 75% reduction | 85% reduction |
| MRR | $0 (beta) | $15K | $80K |
| Monthly churn | N/A | <5% | <3% |
| NPS | ≥40 | ≥50 | ≥60 |

---

## 2. Competitive Analysis

### 2.1 Competitive Landscape Map

| Competitor | Segment | Price | Multi-Processor | Setup Time | SMB-Usable |
|-----------|---------|-------|----------------|------------|------------|
| BlackLine | Enterprise | $50K+/yr | Yes | 3–6 months | No |
| HighRadius | Enterprise | $80K+/yr | Yes | 4–6 months | No |
| Ledge | Mid-Market | $25K+/yr | Yes | 2–4 months | No |
| FloQast | Mid-Market | $20K+/yr | Limited | 1–3 months | No |
| QuickBooks | SMB | $30–200/mo | Bank feeds only | Hours | Yes |
| Xero | SMB | $15–78/mo | Bank feeds only | Hours | Yes |
| Stripe Dashboard | SMB | Free | Stripe only | Minutes | Yes |
| Report Pundit | SMB (Shopify) | $10–50/mo | Shopify only | Minutes | Partial |
| **ReconcileIQ** | **SMB** | **$79–499/mo** | **Yes** | **Minutes** | **Yes** |

### 2.2 Key Competitive Insights

**The gap is clear:** No product serves SMBs processing through multiple processors with automated deposit-to-transaction matching. The enterprise tools solve the problem but are 100x overpriced and require months of integration. The SMB accounting tools operate at the wrong level of abstraction (bank feeds, not processor settlement data).

**Processor-native dashboards are single-pane:** Stripe's Reporting API is excellent but only shows Stripe data. Square's Payouts API provides batch-level detail but only for Square. Shopify's payout reports explicitly exclude third-party gateway transactions (PayPal, etc.). A merchant using all three has to toggle between three dashboards, three CSV formats, and three settlement schedules.

**Report Pundit is the closest analog:** It serves Shopify merchants with custom payout reports and supports some third-party integrations (PayPal, Stripe, Klarna). However, it is Shopify-centric, lacks bank feed integration, and does not perform cross-processor matching. It validates the market need without occupying the position we're targeting.

**Defensibility — the matching engine is the moat:** Each processor has different settlement schedules (Stripe: T+2 rolling, Square: T+1 with variable cutoffs, Shopify: T+3 for new merchants), different fee structures (Square's Gross Settlement monthly debits vs. Stripe's per-payout net deduction), and different edge cases (Square's Cost Plus estimated vs. final fees, Stripe's reserve holds). Encoding this domain knowledge into reliable matching rules is difficult to replicate without hands-on experience building reconciliation systems.

---

## 3. Processor Integration Priority & Sequence

Integration order is determined by: SMB market share, API quality for reconciliation use cases, data availability for payout-to-transaction matching, and combinatorial coverage (which pairings cover the most real-world multi-processor setups).

### 3.1 Priority Matrix

| P# | Processor | SMB Share | API Quality (Recon) | Settlement Model | Key API Endpoints | Est. Build | Phase |
|----|-----------|-----------|---------------------|------------------|-------------------|-----------|-------|
| 1 | **Stripe** | ~35% online | Excellent | T+2 rolling, net per payout | BalanceTransactions, Payouts, Reporting API, Webhooks (payout.paid) | 2–3 weeks | **1** |
| 2 | **Square** | ~25% POS | Good | T+1, net or gross monthly | Payouts API, PayoutEntries, Payments API | 2–3 weeks | **1** |
| 3 | **Shopify Payments** | ~15% e-com | Adequate | T+3 variable, net per payout | Payouts REST/GraphQL, Balance Transactions | 2–3 weeks | **1** |
| 4 | PayPal | ~20% mixed | Fair | Batch daily, net or gross | Transaction Search API, Settlement Reports (SFTP) | 3–4 weeks | 2 |
| 5 | Clover | ~8% POS | Fair | T+2, net per batch | Payments API, Merchant Deposits | 2–3 weeks | 2 |
| 6 | Toast | ~12% restaurant | Limited | T+2, net per batch | Reports API, CSV export fallback | 3–4 weeks | 3 |
| 7 | Adyen | ~5% mid-mkt | Excellent | Configurable, gross/net | Settlement Details, Report API | 2–3 weeks | 3 |

### 3.2 Rationale for Phase 1 Trio

**Stripe + Square + Shopify Payments** covers the dominant multi-channel pattern: an SMB using Stripe or Shopify for online and Square for in-person. This trio captures an estimated 75% of the multi-processor SMB market in the US.

**Stripe first — gold-standard data model:**
The Balance Transaction object is the atomic unit — every fund movement (charge, refund, payout, fee) creates a BalanceTransaction with a source reference. The Payout Reconciliation Report (via Reporting API) provides settlement files on a 12-hour SLA with itemized breakdowns. Webhooks (`payout.paid`, `payout.reconciliation_completed`) enable event-driven ingestion. Automatic payouts maintain the payout→transaction association, making batch decomposition trivial via the `balance_transactions?payout={id}` endpoint with auto-pagination.

**Square second — critical POS coverage:**
The Payouts API (which replaced the deprecated Settlements API) provides Payout objects with associated PayoutEntry objects. Each entry includes type classification (CHARGE, REFUND, FEE, ADJUSTMENT, etc.), amount, and the source payment ID. Square adds complexity with its **Gross Settlement** model (fees debited monthly on the 10th) and **Cost Plus** pricing (estimated vs. final fee adjustments), but the API surfaces this data. Important limitation: the Payouts API doesn't include data older than January 2021.

**Shopify Payments third — e-commerce dominant:**
The REST Admin API (migrating to GraphQL) exposes Payouts with summary breakdowns (`charges_gross_amount`, `charges_fee_amount`, `refunds_gross_amount`, `refunds_fee_amount`, adjustments, reserves). The Balance Transactions resource provides ledger-level detail including type, `source_order_id`, and `payout_id`. **Critical caveat:** Shopify's payout reports exclude third-party gateway transactions. A merchant using Shopify + PayPal needs separate PayPal reconciliation — this is a pain point we solve.

### 3.3 Bank Feed Integration

**Plaid (Phase 1):** Connect merchant bank accounts via Plaid Link to pull deposit-level data. The Transactions API provides posted transactions with amounts, dates, and descriptions. We match processor payout amounts and dates against bank deposit records. Cost: $0.30–$0.50 per connected account/month at startup volume.

**MX as secondary (Phase 2):** Better institution coverage for credit unions and community banks, which index heavily toward SMB banking.

---

## 4. User Scenarios & Stories

The following user scenarios represent the discrete workflows that must be designed and implemented. They are organized by user journey stage, from initial setup through daily operations and month-end close. Each scenario includes acceptance criteria that define "done."

### 4.1 Onboarding & Connection

#### US-1: Processor OAuth Connection

**As a** merchant, **I want to** connect my Stripe/Square/Shopify account using OAuth, **so that** ReconcileIQ can securely pull my transaction and payout data without me sharing credentials.

**Acceptance Criteria:**
- Merchant clicks "Connect Stripe" → redirected to Stripe's OAuth flow. On approval, we receive an access token with read-only scope (balance transactions, payouts, charges, refunds).
- Same flow for Square (OAuth 2.0, `PAYMENTS_READ` + `PAYOUTS_READ` scopes) and Shopify (OAuth, `shopify_payments_payouts` scope).
- Connected status visible in "Connections" dashboard showing processor name, connected account ID, connection health, and last sync timestamp.
- Disconnect option available. Disconnecting stops data sync but preserves historical data.
- If OAuth token is revoked externally, system detects failure within 1 hour and notifies merchant via email.

#### US-2: Bank Account Connection via Plaid

**As a** merchant, **I want to** connect my business bank account, **so that** ReconcileIQ can see my deposits and match them against processor payouts.

**Acceptance Criteria:**
- Merchant clicks "Connect Bank" → completes Plaid Link flow.
- System pulls transaction history for the last 90 days on initial connection.
- Only deposit (credit) transactions are surfaced in reconciliation view; outgoing debits are ignored unless they correspond to processor fee debits (e.g., Square gross settlement monthly debit).
- Multi-account support: merchant can connect checking + savings if processor payouts go to different accounts.

#### US-3: Initial Data Sync & Historical Backfill

**As a** merchant, **I want** ReconcileIQ to pull my last 90 days of transaction and payout history, **so that** I can reconcile recent periods without waiting for new data to accumulate.

**Acceptance Criteria:**
- On first connection, system fetches 90 days of payouts and associated transactions from each connected processor.
- Progress indicator: "Syncing Stripe: 847 transactions…"
- Historical payouts are auto-matched against historical bank deposits where possible.
- Sync completes within 5 minutes for typical SMB volume (<10K transactions/90 days).

---

### 4.2 Core Reconciliation

#### US-4: Automated Payout-to-Deposit Matching

**As a** merchant, **I want** each processor payout to be automatically matched to a bank deposit, **so that** I can see at a glance which payouts have landed in my account.

**Acceptance Criteria:**
- System matches processor payout (amount + expected arrival date) against bank deposits (amount + posted date) using configurable tolerance: exact amount match within a ±$0.01 window, and date match within a ±3 business day window.
- Match confidence levels: **High** (exact amount + date match), **Medium** (amount match, date within window), **Low** (partial amount match — may be split deposit or combined payout), **Unmatched**.
- Matched payouts marked green. Unmatched payouts after expected settlement window flagged yellow (pending) then red (overdue).
- Merchant can manually confirm or override any match.

#### US-5: Payout Decomposition View

**As a** merchant, **I want to** drill into any payout and see every transaction that contributed to it, **so that** I understand exactly why Stripe deposited $4,237.18 instead of the $4,500 I expected.

**Acceptance Criteria:**
- Clicking a payout row expands to show: gross charges ($4,500.00), minus refunds (-$150.00), minus processing fees (-$112.82) = net payout ($4,237.18).
- Each line item is drillable to the individual transaction (charge ID, order reference, customer name if available, card brand, timestamp).
- Fee breakdown shows per-transaction fees and any fixed fees (monthly charges, PCI compliance fees, etc.).
- For Square Gross Settlement merchants: monthly fee debit is shown as a separate reconciliation item with the aggregated transactions it applies to.

#### US-6: Cross-Processor Unified Timeline

**As a** merchant, **I want to** see all my transactions and payouts from all processors in a single chronological view, **so that** I can understand my total payment activity without switching between dashboards.

**Acceptance Criteria:**
- Unified transaction feed showing all charges, refunds, disputes, and payouts across all connected processors, color-coded by processor.
- Filterable by: processor, transaction type (charge/refund/chargeback/payout), date range, amount range, payment method (card brand, ACH, wallet).
- Daily/weekly/monthly summary cards showing: total gross sales, total fees, total refunds, total net deposits, and effective processing rate by processor.
- Search by amount, order ID, or customer name across all processors.

#### US-7: Discrepancy Detection & Resolution

**As a** merchant, **I want** ReconcileIQ to automatically detect and explain discrepancies between expected and actual deposits, **so that** I don't have to investigate every mismatch manually.

**Acceptance Criteria:**
- **Auto-classified discrepancy types:** Reserve hold (processor holding % of settlement), Chargeback debit (dispute-related deduction), Fee adjustment (rate change, monthly minimum, PCI fee), Timing lag (payout initiated but not yet posted), Split payout (processor split a large batch into two deposits), Refund offset (refund deducted from a future payout rather than the original one).
- Each discrepancy shows: amount, probable cause, processor reference, and suggested action (e.g., "This $250 shortfall is a chargeback from order #1234. Respond by March 15.").
- Discrepancy dashboard shows open items sorted by age and amount, with resolution status: Open → Investigating → Resolved / Ignored.
- Merchant can mark a discrepancy as "Resolved" with a note, or "Ignored" to remove from active view.

---

### 4.3 Reporting & Close

#### US-8: Month-End Reconciliation Report

**As a** merchant or bookkeeper, **I want to** generate a month-end reconciliation report showing all matched payouts, outstanding items, and fee summaries, **so that** I can close my books accurately and give this to my accountant.

**Acceptance Criteria:**
- One-click report generation for any completed month.
- Report includes: processor-by-processor summary (gross sales, fees, refunds, net deposits), bank deposit match summary (X of Y payouts matched, Z unmatched), open discrepancies, total effective processing rate.
- Export as PDF and CSV. CSV formatted for QuickBooks/Xero import (matching journal entry format).
- Report highlights items needing attention before the month can be "closed" (unmatched payouts, unresolved discrepancies).

#### US-9: QuickBooks/Xero Export Integration

**As a** bookkeeper, **I want to** export reconciled data directly into QuickBooks or Xero, **so that** I don't have to manually re-enter journal entries.

**Acceptance Criteria:**
- CSV export in QuickBooks IIF or Xero-compatible format, pre-mapped to standard chart-of-accounts categories (Sales Revenue, Processing Fees, Chargebacks, Bank Deposits).
- Phase 2: Direct API integration with QuickBooks Online and Xero to push journal entries.

#### US-10: Processor Fee Summary & Effective Rate

**As a** merchant, **I want to** see my effective processing rate by processor, by card brand, and by channel, **so that** I can identify cost optimization opportunities.

**Acceptance Criteria:**
- Dashboard widget: effective rate = (total fees / total gross volume) for each connected processor.
- Breakdown by card brand (Visa, MC, Amex, Discover) showing cost differentials.
- Month-over-month trend showing if effective rates are increasing.
- This feature is the wedge into the PayScope fee audit product (compound play).

---

### 4.4 Settings & Account Management

#### US-11: Multi-Merchant Dashboard (Bookkeeper View)

**As a** bookkeeper managing multiple clients, **I want to** see all my clients' reconciliation status in one view, **so that** I can prioritize which accounts need attention this week.

**Acceptance Criteria:**
- Dashboard showing each client's name, connected processors, reconciliation status (% matched for current period), and number of open discrepancies.
- Click-through to individual merchant view.
- Invitation flow: bookkeeper invites client via email → client completes OAuth connections → data flows to bookkeeper's multi-merchant view.
- Bookkeeper has read-only + reconciliation actions (no ability to initiate transactions or modify processor settings).

#### US-12: Alert & Notification Preferences

**As a** merchant, **I want to** configure which events trigger notifications, **so that** I'm alerted to problems without being spammed.

**Acceptance Criteria:**
- Configurable alerts: Payout failed to match within expected window, New chargeback detected, Effective rate increased >0.25% MoM, Month-end close ready, Connection health failure.
- Delivery: Email (MVP), Slack webhook (Phase 2).
- Default alert set pre-configured for new users; all alerts toggleable individually.

---

## 5. Core Data Model

### 5.1 Key Entities

| Entity | Description | Key Attributes |
|--------|-------------|----------------|
| **Merchant** | The business account — owns connections, transactions, matches | `id`, `name`, `email`, `plan_tier`, `created_at` |
| **Connection** | An OAuth link to a processor or bank (via Plaid) | `id`, `merchant_id`, `provider` (stripe\|square\|shopify\|plaid), `status`, `access_token` (encrypted), `last_sync_at` |
| **ProcessorTransaction** | Normalized representation of any fund movement from a processor | `id`, `connection_id`, `external_id`, `type` (charge\|refund\|chargeback\|fee\|adjustment\|reserve), `gross_amount`, `fee_amount`, `net_amount`, `currency`, `processor_created_at`, `order_ref`, `card_brand`, `payment_method` |
| **ProcessorPayout** | A settlement batch from a processor to the merchant's bank | `id`, `connection_id`, `external_payout_id`, `amount`, `expected_arrival`, `status`, `transaction_ids[]` |
| **BankDeposit** | A credit transaction from the merchant's bank feed | `id`, `connection_id` (plaid), `plaid_txn_id`, `amount`, `posted_date`, `description`, `institution` |
| **Match** | A confirmed link between a ProcessorPayout and a BankDeposit | `id`, `payout_id`, `deposit_id`, `confidence` (high\|medium\|low\|manual), `matched_at`, `matched_by` (auto\|user) |
| **Discrepancy** | An unresolved difference between expected and actual | `id`, `merchant_id`, `type`, `amount`, `payout_id`, `deposit_id`, `status` (open\|investigating\|resolved\|ignored), `explanation`, `resolved_at`, `notes` |

### 5.2 Normalization Strategy

Each processor connector maps native data to the canonical ProcessorTransaction and ProcessorPayout schemas:

- **Stripe:** `BalanceTransaction` → `ProcessorTransaction` (1:1). `Payout` → `ProcessorPayout`. Stripe's `payout_id` on each BalanceTransaction makes batch association trivial.
- **Square:** `PayoutEntry` → `ProcessorTransaction`. `Payout` → `ProcessorPayout`. For Gross Settlement merchants, the monthly fee debit is normalized as a synthetic `ProcessorPayout` of type `fee_debit`.
- **Shopify:** `BalanceTransaction` (Shopify) → `ProcessorTransaction`. `Payout` → `ProcessorPayout`. `source_order_id` links to Shopify order for reference.

---

## 6. Phased Delivery Plan

### 6.1 Phase Overview

| Phase | Timeline | Deliverables | Exit Criteria | Stories |
|-------|----------|-------------|---------------|---------|
| **1** | Weeks 1–3 | Core platform, Stripe connector, bank feed, matching engine v1 | Stripe + bank matching at ≥85% auto-match rate | US-1, US-2, US-3, US-4, US-5 |
| **2** | Weeks 4–6 | Square connector, unified view, discrepancy detection | 2-processor reconciliation working E2E | US-6, US-7 |
| **3** | Weeks 7–9 | Shopify connector, reporting, QuickBooks export | Month-end report generation working | US-8, US-9, US-10 |
| **4** | Weeks 10–12 | Multi-merchant, alerts, polish, beta launch prep | 50 beta users onboarded | US-11, US-12 |

### 6.2 Detailed Phase Breakdown

#### Phase 1: Foundation (Weeks 1–3)

**Goal:** End-to-end reconciliation working for a single processor (Stripe) against a bank account.

- **Week 1:** Infrastructure setup (AWS account, database provisioning, CI/CD pipeline, auth system). Data model implementation in PostgreSQL. Plaid integration for bank feeds. Stripe OAuth connection flow.
- **Week 2:** Stripe connector build — ingest BalanceTransactions and Payouts via API and webhooks. Implement canonical data normalization. Build matching engine v1: deterministic rules (exact amount + date window). Basic React dashboard shell.
- **Week 3:** Payout decomposition view (US-5). Bank deposit matching UI. Manual match/unmatch actions. Connection health monitoring. Initial sync (90-day backfill) workflow.

**Exit milestone:** A merchant can connect Stripe + bank, see payouts matched to deposits with decomposition drill-down, and manually resolve unmatched items.

#### Phase 2: Multi-Processor (Weeks 4–6)

**Goal:** Add Square, build the unified cross-processor view, and implement discrepancy intelligence.

- **Week 4:** Square connector — Payouts API, PayoutEntries, and Payments API integration. Handle Gross Settlement fee model (monthly debit normalization). Payout-to-deposit matching for Square.
- **Week 5:** Unified transaction timeline (US-6) — merge Stripe + Square into single chronological view with processor color-coding. Cross-processor search. Daily/weekly summary cards.
- **Week 6:** Discrepancy detection engine (US-7) — rules for identifying and classifying mismatches. Resolution workflow (status transitions, notes). Discrepancy dashboard.

**Exit milestone:** A merchant with Stripe + Square can see all transactions in one view, with automated discrepancy detection.

#### Phase 3: Reporting & Third Connector (Weeks 7–9)

**Goal:** Add Shopify Payments, build reporting layer, create accounting export pipeline.

- **Week 7:** Shopify Payments connector — REST API payouts, balance transactions, payout summary ingestion. Handle excluded third-party gateway data.
- **Week 8:** Month-end reconciliation report (US-8) — report generation engine, PDF template, CSV export. QuickBooks/Xero compatible CSV format (US-9).
- **Week 9:** Effective rate dashboard (US-10) — fee analytics by processor, card brand, and month. Trend visualization. Bridge feature to PayScope.

**Exit milestone:** Full 3-processor reconciliation with month-end reporting and accounting export.

#### Phase 4: Multi-Merchant & Launch (Weeks 10–12)

**Goal:** Bookkeeper multi-client support, polish, and beta launch.

- **Week 10:** Multi-merchant dashboard (US-11) — bookkeeper account type, client invitation flow, cross-client reconciliation status view.
- **Week 11:** Alert system (US-12) — email notifications for configurable events. Onboarding polish — guided setup wizard, connection diagnostics, first-run experience.
- **Week 12:** Beta launch prep — load testing, security audit (credential handling, Plaid token storage), error handling hardening, documentation, landing page, beta user recruitment.

**Exit milestone:** 50 beta users onboarded, system handling real production data reliably.

---

## 7. Workstream Parallelization Strategy

To maximize velocity, work is split into three parallel workstreams that can be developed simultaneously with well-defined integration points. This structure supports a team of 2–4 engineers plus the product/founder.

### 7.1 Workstream Definitions

| Workstream | Scope | Dependencies |
|-----------|-------|-------------|
| **WS-A: Data Pipeline & Connectors** | Processor OAuth flows, API connectors (Stripe, Square, Shopify), Plaid bank feed integration, data ingestion workers, canonical normalization, sync scheduling, webhook handlers, historical backfill | Needs data model (shared contract) by end of Week 1. No frontend dependency. |
| **WS-B: Matching Engine & Intelligence** | Matching algorithm (deterministic + fuzzy), discrepancy detection rules, discrepancy classification, effective rate calculations, report generation engine, CSV/PDF export | Needs ProcessorPayout and BankDeposit data flowing (WS-A contract). Can work on synthetic test data initially. |
| **WS-C: Frontend & User Experience** | React dashboard, connection management UI, reconciliation views, payout decomposition, unified timeline, discrepancy resolution workflows, reporting UI, multi-merchant dashboard, alerts preferences, onboarding wizard | Needs API contracts from WS-A and WS-B. Can build with mock data initially. |

### 7.2 Integration Points & Contracts

The three workstreams communicate through well-defined contracts established in Week 1:

1. **Data Model Contract (Day 3):** PostgreSQL schema for all core entities. All three workstreams agree on field names, types, and enum values.
2. **API Contract (Day 5):** REST API specification (OpenAPI/Swagger) defining all endpoints the frontend will consume. WS-C can begin building against this spec using mock servers. Key endpoints: `GET /connections`, `POST /connections/:provider/oauth`, `GET /payouts`, `GET /payouts/:id/transactions`, `GET /deposits`, `GET /matches`, `POST /matches`, `GET /discrepancies`, `PATCH /discrepancies/:id`, `GET /reports/monthly/:month`, `GET /metrics/effective-rate`.
3. **Connector Interface (Day 5):** Abstract interface that all processor connectors must implement: `syncPayouts(since)`, `syncTransactions(since)`, `getPayoutDetail(id)`, `normalizeTransaction(rawData) → ProcessorTransaction`. This allows new connectors to be built independently and plugged in without modifying the matching engine or frontend.

### 7.3 Week-by-Week Parallelization

| Week | WS-A: Data Pipeline | WS-B: Matching Engine | WS-C: Frontend |
|------|---------------------|----------------------|----------------|
| **1** | DB schema, Stripe OAuth, Plaid integration, infra | Matching algorithm design, test data generation, rule DSL | React project setup, design system, auth flows, mock API layer |
| **2** | Stripe connector build, webhook handlers, backfill worker | Matching engine v1: deterministic rules, batch processing | Connection mgmt UI, payout list view, decomposition view |
| **3** | Stripe hardening, error handling, rate limiting, monitoring | Bank–payout matching integration, confidence scoring | Bank deposit view, match/unmatch actions, connection health |
| **4** | Square connector build, payout entry normalization | Square-specific matching rules (gross settlement, cost plus) | Unified timeline view, cross-processor filtering |
| **5** | Square edge cases, gross settlement handling | Discrepancy detection rules engine, auto-classification | Summary cards, daily/weekly aggregates, search |
| **6** | Plaid sync hardening, reconnection flows | Discrepancy resolution workflow, status machine | Discrepancy dashboard, resolution UI, notes flow |
| **7** | Shopify connector build, GraphQL migration path | Report generation engine (PDF + CSV templates) | Reporting UI, month selector, export buttons |
| **8** | Shopify edge cases, third-party gateway handling | QB/Xero CSV format mapping, effective rate calculations | Effective rate dashboard, trend charts |
| **9** | Connector stability, monitoring, alerting infra | Report refinement, edge case matching rules | Polish, loading states, error boundaries, empty states |
| **10** | Multi-tenant data isolation, bookkeeper access model | Multi-merchant aggregation queries, cross-client metrics | Multi-merchant dashboard, client invitation flow |
| **11** | Email notification service, webhook infrastructure | Alert rule engine, threshold calculations, digest scheduling | Alert preferences UI, onboarding wizard, first-run experience |
| **12** | Load testing, security audit, pen testing, backup procedures | Match accuracy audit, false positive/negative analysis | Beta user feedback integration, landing page, documentation |

### 7.4 Critical Path & Risk Mitigations

- **Blocking:** WS-B cannot test real matching until WS-A delivers the Stripe connector (end of Week 2). **Mitigation:** WS-B builds and tests against synthetic data generated from real Stripe API response schemas.
- **Blocking:** WS-C cannot show real data until WS-A + WS-B deliver matched results (end of Week 3). **Mitigation:** WS-C builds against a mock API server that returns realistic fixture data from Day 1.
- **Non-blocking:** Each new processor connector (Weeks 4, 7) is additive — the connector interface ensures new connectors plug into the existing matching engine and frontend without changes to those layers.
- **Risk — bank feed data quality:** Some banks post deposits with generic descriptions (e.g., "ACH CREDIT") that don't include processor names, making auto-matching harder. **Mitigation:** Implement a learning layer where merchant-confirmed matches train the system to recognize institution-specific deposit patterns.

---

## 8. Technical Architecture

### 8.1 Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Frontend | React + TypeScript, Tailwind CSS, Recharts | Standard, hire-able stack. Recharts handles financial charts and timeline views. |
| API Layer | Node.js + Express (TypeScript), REST with OpenAPI spec | Aligns with existing Node.js expertise. TypeScript catches data model drift early. |
| Database | PostgreSQL (RDS) for transactional data | ACID compliance critical for financial data. Native JSON support for connector metadata. |
| Analytics Store | ClickHouse or Redshift (Phase 2) | When analytics queries outgrow Postgres. Existing Redshift experience accelerates this. |
| Queue / Workers | AWS SQS + Lambda for connector sync jobs | Isolates slow API calls and rate-limited ingestion from the request path. |
| Bank Feeds | Plaid (Link + Transactions API) | Market standard. $0.30–0.50/connection/month at low volume. |
| Auth | Auth0 or Clerk | Handles OAuth, MFA, and role-based access out of the box. |
| Hosting | AWS (ECS Fargate for API, S3/CloudFront for frontend) | Cost-efficient serverless scaling. Free tier covers early months. |
| Monitoring | Datadog or CloudWatch + PagerDuty | Real-time visibility into connector health and sync failures. |
| Secrets | AWS Secrets Manager for OAuth tokens | Encrypted at rest, IAM-scoped access, audit trail. |

### 8.2 Security Requirements

- **PCI DSS awareness:** ReconcileIQ does not process or store cardholder data (PANs, CVVs). We only ingest transaction metadata (amounts, IDs, timestamps, last-4 card digits). Out of PCI scope but should follow PCI-informed practices.
- **Token encryption:** All OAuth and Plaid access tokens encrypted at rest using AWS Secrets Manager with per-tenant KMS keys.
- **Data isolation:** Strict tenant isolation at the database level. Row-level security policies. Bookkeeper access explicitly granted via invitation.
- **SOC 2 Type II:** Target for 12-month milestone. Begin logging practices and access controls from Day 1.
- **GDPR/CCPA:** Support data export and deletion requests from Day 1.

---

## 9. Pricing & Go-to-Market

### 9.1 Pricing Tiers

| Tier | Price | Includes | Target Segment |
|------|-------|---------|----------------|
| **Starter** | $79/mo | 2 processor connections, 1 bank account, 1,000 txns/mo, basic reconciliation, monthly report | $500K–$1M annual processing. Single-location retailers. |
| **Growth** | $199/mo | 5 connections, 3 bank accounts, 10,000 txns/mo, discrepancy intelligence, fee analytics, QB/Xero export | $1M–$5M annual volume. Multi-location SMBs. |
| **Scale** | $499/mo | Unlimited connections + accounts + txns, multi-merchant (up to 10 clients), priority support, API access | $5M–$10M volume or bookkeepers managing multiple clients. |
| **Beta** | Free (90 days) | Full Growth tier in exchange for feedback, case study rights, testimonials | First 50 users — validate PMF. |

### 9.2 Beta Launch Strategy

- **Target:** 50 beta users in 4 weeks post-launch.
- **Channel 1 — Bookkeeper network:** Recruit 5–10 bookkeepers/fractional CFOs who each manage 3–5 SMB clients. One bookkeeper → 3–5 merchant connections. Most efficient distribution channel.
- **Channel 2 — Communities:** r/shopify, r/smallbusiness, Shopify Community forums, Square Seller Community. Frame as "I built a tool to solve the multi-processor reconciliation problem — looking for beta testers."
- **Channel 3 — Direct outreach:** Identify SMBs visibly using multiple processors (Square sticker on door + Shopify website). Personalized email showing understanding of their specific pain.
- **Feedback:** In-app widget (Canny), weekly 15-min calls with power users, monthly NPS survey.

### 9.3 Compound Product Expansion

ReconcileIQ is the data foundation for the broader platform:

- **Months 4–6 — PayScope:** Fee data already ingested powers fee audit and optimization recommendations. Minimal incremental engineering — primarily analytics queries + new dashboard view.
- **Months 7–9 — MerchantPulse:** Unified timeline becomes full analytics product with anomaly detection, forecasting, channel comparison. Same data pipeline.
- **Months 10–12 — FlashSettle:** Settlement timing data enables payout acceleration. Requires banking partner. Highest risk, highest reward.

---

## 10. Risks & Mitigations

| Risk | Impact | Detail | Mitigation |
|------|--------|--------|-----------|
| Processor API rate limits | Medium | Stripe: 100 reads/sec. Square varies. High-volume merchants may hit limits during backfill. | Exponential backoff, prioritize incremental sync, queue-based processing. |
| Bank feed data quality | **High** | Some banks post generic descriptions ("ACH CREDIT") lacking processor identifiers. | Learning layer from confirmed matches. Amount+date heuristic fallback. Manual matching. |
| Processor API changes | Medium | Square deprecated Settlements→Payouts. Shopify migrating REST→GraphQL. | Connector abstraction isolates changes. Monitor deprecation notices. Budget connector maintenance. |
| Multi-currency | Low (MVP) | FX rate differences create phantom discrepancies. | Excluded from MVP. Phase 2 with FX rate integration. |
| Token revocation | Medium | Merchants may revoke OAuth tokens via processor settings. | Health check polling every hour. Graceful degradation with warning. Re-auth flow. |
| Beta adoption velocity | **High** | 50-user target may be ambitious if onboarding friction is high. | 3-click setup. White-glove onboarding for first 20. Bookkeeper channel reduces per-user cost. |
| Matching accuracy <85% | **High** | If auto-match rate is below threshold, product creates more work than it saves. | Start with deterministic rules on best-quality connector (Stripe). Measure false positive rate separately. |

---

## Appendix A: User Story Summary Matrix

| ID | Story | Phase | Priority | Effort | Workstream | Dependencies |
|----|-------|-------|----------|--------|-----------|-------------|
| US-1 | Processor OAuth connection | 1 | P0 | M | A+C | — |
| US-2 | Bank account via Plaid | 1 | P0 | M | A+C | — |
| US-3 | Initial data sync & backfill | 1 | P0 | L | A | US-1 |
| US-4 | Payout–deposit matching | 1 | P0 | XL | B+C | US-2, US-3 |
| US-5 | Payout decomposition | 1 | P0 | L | B+C | US-3 |
| US-6 | Unified timeline | 2 | P0 | L | C | US-3 |
| US-7 | Discrepancy detection | 2 | P0 | XL | B+C | US-4 |
| US-8 | Month-end report | 3 | P1 | L | B+C | US-4, US-7 |
| US-9 | QB/Xero export | 3 | P1 | M | B | US-8 |
| US-10 | Fee analytics | 3 | P1 | M | B+C | US-3 |
| US-11 | Multi-merchant dashboard | 4 | P1 | L | A+C | US-1 |
| US-12 | Alerts & notifications | 4 | P2 | M | A+B+C | US-4, US-7 |

*Effort: S = <1 day, M = 2–3 days, L = 4–5 days, XL = 1–2 weeks.*
*Workstream: A = Data Pipeline, B = Matching Engine, C = Frontend.*
