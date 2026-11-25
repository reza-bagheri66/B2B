# DEC-003: Wholesale Product Scope and System Boundaries

- **Status:** Accepted
- **Date:** 2026-11-25
- **Repository:** `reza-bagheri66/B2B`
- **Branch:** `main`
- **Supersedes:** Any earlier broad wording that implies accounting or inventory are internal B2B cores.
- **Related:** DEC-001, DEC-002, [Target product boundaries](../architecture/target-product-boundaries.md)

## 1. Product definition

B2B is a standalone, modular wholesale sales and commercial-management product for wholesalers selling to retail stores and other business buyers.

Its primary responsibility is the commercial relationship between a wholesaler and its business customers: what is offered, to whom, under which commercial terms, at what price, in what quantity or package, through which sales channel, and with what order/fulfillment commitments.

B2B is not intended to become an all-in-one ERP by reimplementing specialist accounting and warehouse products.

## 2. Explicit system boundaries

### 2.1 Accounting is a separate product

B2B will not implement a general ledger, chart of accounts, journal engine, accounting periods, financial statements, bank reconciliation, cash management, or a duplicate accounts-receivable/payable subledger.

B2B owns commercial facts needed to sell, such as quoted prices, order totals, agreed payment terms, customer-facing order balances/status snapshots where required, and references to external financial documents. The separate accounting product is authoritative for accounting records, receivables/payables, payment allocation, cash/bank records, tax/accounting postings, and financial reporting.

B2B communicates with accounting through versioned integration contracts and durable delivery mechanisms. A failed integration must be visible and retryable; it must not silently fabricate accounting success or erase the commercial order.

### 2.2 Inventory and warehouse management are a separate product

B2B will not implement a stock ledger, warehouse-bin authority, physical receiving/picking/packing, stock valuation, inventory costing, or a competing source of truth for on-hand quantities.

The separate inventory/warehouse product is authoritative for physical stock, warehouse locations, stock movements, reservations/allocations, picking, packing, dispatch, transfers, stock adjustments, and inventory valuation.

B2B owns the commercial demand and customer promise: requested quantities, order lines, delivery preferences, and the requested fulfillment commitment. It requests availability checks and reservations, receives authoritative reservation/fulfillment references, and tracks the returned status without maintaining a second inventory ledger.

### 2.3 PinMarket is an optional sales channel/integration

A wholesaler must be able to install and operate B2B without PinMarket membership, account, or network connectivity.

PinMarket integration is an optional adapter/channel. It may publish approved assortments and offers, receive marketplace orders, synchronize agreed catalog/customer/order data, and exchange status updates under explicit contracts. It must not become a mandatory dependency of the B2B domain model.

The standalone workflow and the PinMarket-connected workflow must use the same underlying commercial rules; channel-specific behavior belongs in adapters and policies, not scattered marketplace conditionals.

## 3. B2B owns these business capabilities

The initial product boundary includes:

- Wholesaler organization profile, branches/sales locations, users, roles, permissions, and operational settings.
- Business customer organizations, buyer contacts, delivery/billing profiles as commercial references, customer groups, segmentation, onboarding, approval, and relationship history.
- Wholesale catalog presentation: sellable products/SKUs, descriptions, media, attributes, customer-specific assortment visibility, and publication state. Product identity may be synchronized with an external product source; physical stock and warehouse data are not owned here.
- Commercial pricing: price lists, customer/group contract prices, quantity breaks, volume tiers, minimum order quantities, order multiples, case/pack pricing, effective dates, negotiated terms, and price overrides with authorization.
- Offers and promotions: time-bound offers, campaign rules, discount conditions, eligibility, limits, stacking/exclusion rules, and audit history.
- Commercial bundles and sales packages: fixed or configurable bundles, mixed-product deals, quantity/volume packages, tiered packages, promotional kits, and bundle pricing. Physical kitting and stock consumption remain with inventory/warehouse.
- Sales workflow: inquiry, quotation, negotiation, quote revision/acceptance/expiry, cart or order draft, order placement, confirmation, amendments, cancellation requests, and commercial order history.
- Customer purchasing experience: buyer portal, repeat order, saved lists/templates, quick order, bulk entry/import, order status, and document access.
- Sales operations: sales representatives, assigned customer portfolios, tasks/follow-ups, approval queues, and (if justified) commission calculation rules as a commercial incentive capability—not payroll/accounting.
- Commercial fulfillment coordination: delivery instructions, requested windows, split-delivery preferences, shipment visibility, proof-of-delivery references, and exception communication. Routing/fleet execution is not owned unless a later decision expands scope.
- Commercial returns and claims initiation: return requests, reason codes, evidence, approval, and coordination with warehouse inspection and accounting credit/refund documents. Physical receipt and financial credit posting remain external.
- Business analytics: sales performance, offer conversion, customer retention, product demand, quote win rate, and commercial margin views only to the extent reliable cost/financial facts are supplied by authoritative external systems.

## 4. Cross-product authority and integration rules

Each business fact has one authoritative owner. B2B may retain references, snapshots, caches, and projections for usability, but those are not a competing source of truth.

| Business fact | Authoritative owner |
|---|---|
| Customer-facing assortment, offers, negotiated sales terms | B2B |
| Commercial quote and sales order | B2B |
| Commercial order price and accepted terms snapshot | B2B |
| Accounting journals, receivables/payables, payment allocation, cash/bank, tax postings | Accounting product |
| Physical on-hand, reserved/allocated stock, warehouse locations and stock movements | Inventory/warehouse product |
| Picking, packing, dispatch confirmation and physical receipt | Inventory/warehouse product (or a future dedicated fulfillment/logistics authority) |
| Marketplace listing/channel publication and marketplace-originated transaction identity | PinMarket for its channel; B2B remains owner of the wholesaler's commercial rules and accepted wholesale order |
| Shared product identity | To be decided through an explicit product-master contract; never assume B2B, accounting, or inventory silently owns it |

Integration requirements:
- Versioned, documented API/event contracts; no direct cross-product database writes.
- Stable external IDs and explicit mapping tables.
- Idempotency keys for commands and event consumption.
- Durable outbound delivery (transactional outbox or equivalent) and retry/dead-letter visibility.
- Explicit state machines for commands, acknowledgements, failures, and reconciliation.
- Correlation IDs and audit trails across product boundaries.
- Snapshot accepted commercial terms on the order so later price-list changes do not rewrite historical agreements.
- Define consistency expectations per workflow; do not claim distributed atomic transactions across products.
- Graceful behavior when accounting, inventory, or PinMarket is unavailable.

## 5. Modularity principles

- Start with clear business modules/bounded contexts, not arbitrary technical folders.
- Keep domain rules independent of UI, channel, and external vendor APIs.
- Use ports/adapters (or an equivalent boundary pattern) for accounting, inventory, PinMarket, payment providers, messaging, and future integrations.
- Do not share internal tables across modules. Use explicit application contracts and domain events.
- Prefer a modular monolith as the initial deployment shape unless measured scale or organizational needs justify service extraction. Module boundaries must make later extraction possible.
- Optional modules/channels must be disableable without breaking the standalone core.
- Authorization, tenant/business scoping, audit, and data lifecycle rules must be consistent across modules.

## 6. Non-goals for the B2B core

Unless a future explicit architecture decision changes the boundary, B2B will not own:
- Double-entry accounting or general ledger.
- Accounts receivable/payable ledger, cashbook, bank reconciliation, or financial statements.
- Stock ledger, inventory valuation/costing, warehouse-bin control, or physical stock adjustments.
- Warehouse execution (receiving, put-away, picking, packing, dispatch operations).
- Fleet management, route optimization, or carrier operations.
- Payroll and HR.
- PinMarket-only identity or marketplace membership as a prerequisite.

## 7. Decisions deliberately left open

The following require separate analysis and must not be guessed into the design:
- Single-business deployment versus hosted multi-tenant SaaS, and whether both modes are required.
- Product master ownership and canonical SKU/variant identity across B2B, accounting, inventory, and PinMarket.
- Whether customer credit limits and available credit are authoritative in accounting, B2B policy, or a jointly contracted service.
- Payment collection provider and the boundary between payment intent, settlement evidence, and accounting allocation.
- Tax calculation ownership and jurisdiction-specific responsibilities.
- Whether delivery orchestration is a B2B module, an inventory capability, or a separate logistics product.
- Exact module decomposition and API/event schemas.

## 8. Acceptance criteria for future architecture proposals

A proposal is inconsistent with this decision if it:
- Requires PinMarket to use the standalone B2B product.
- Reimplements the accounting or inventory product as a competing authority.
- Couples the sales domain directly to a specific external application's database/schema.
- Allows a channel integration to bypass core commercial pricing/order rules.
- Cannot explain ownership, failure handling, retries, and reconciliation for cross-product workflows.

---

**Decision summary:** B2B owns wholesale commercial operations and customer-facing sales workflows. Accounting and inventory/warehouse remain separate authoritative products. PinMarket is an optional channel integration. The product must be modular, independently operable, and connected through explicit, resilient contracts.
