# B2B Target Product Boundaries — Initial Architecture Charter

**Status:** Initial target architecture, constrained by accepted DEC-003  
**Date:** 2026-11-25  
**Scope:** Wholesale sales and commercial management only

## 1. Product in one sentence

A modular, standalone wholesale sales platform that helps a wholesaler present the right assortment, offer the right commercial terms to each store, receive and manage orders, coordinate fulfillment with a separate warehouse product, and exchange financial documents with a separate accounting product—with optional PinMarket marketplace connectivity.

## 2. Context map

```text
                         +----------------------+
                         |      PinMarket       |
                         | optional marketplace |
                         +----------+-----------+
                                    |
                             Channel Adapter
                                    |
+--------------------+     +--------v---------+     +----------------------+
| Accounting Product |<--->|                  |<--->| Inventory/Warehouse  |
| financial authority|     |     B2B CORE     |     | physical stock owner  |
+--------------------+     | wholesale sales  |     +----------------------+
                           | & commercial ops |
                           +--------+---------+
                                    |
                          Buyer / Sales interfaces
                                    |
                     +--------------+--------------+
                     |                              |
               Buyer portal                  Wholesaler workspace
```

This is a logical context map, not a deployment diagram. It does not imply synchronous availability or a shared database.

## 3. B2B's central domain: commercial intent

B2B manages the commercial lifecycle:

1. A wholesaler defines its sellable assortment and customer segments.
2. It publishes price lists, customer agreements, promotions, and packages.
3. A store discovers eligible products and commercial offers.
4. The store requests a quote or creates an order.
5. B2B validates customer eligibility, pricing, minimums, multiples, package rules, and approval requirements.
6. The accepted order becomes the commercial commitment, with immutable snapshots of the accepted terms.
7. B2B requests stock availability/reservation from the warehouse product.
8. B2B coordinates shipment requests and exposes fulfillment status to the buyer.
9. B2B sends the required commercial/accounting facts to the accounting product.
10. Returns, claims, cancellations, and amendments follow explicit workflows and coordinate compensating actions with the owning systems.

The central distinction is: **B2B owns what was commercially agreed; the warehouse owns what physically happened; accounting owns what was financially posted.**

## 4. Proposed business modules

These are candidate bounded contexts for architecture discovery, not a final implementation package list.

| Module | Responsibility | Must not own |
|---|---|---|
| Business & Access | Wholesaler profile, branches, users, roles, buyer organizations, contacts, onboarding | Accounting identities/ledger or PinMarket-only membership |
| Customer Relationship | Customer groups, segmentation, assigned representatives, interaction history, buyer preferences | General-purpose CRM/marketing automation unless later justified |
| Catalog & Assortment | Sellable product presentation, SKU references, attributes, media, customer-specific visibility, publication | Physical stock, valuation, accounting product master without an explicit contract |
| Pricing & Agreements | Price lists, customer contracts, tiers, volume breaks, MOQ, order multiples, pack/case prices, effective dates | Accounting postings |
| Offers & Promotions | Campaigns, eligibility, discounts, coupons, caps, stacking/exclusion, approval and audit | Arbitrary price mutation outside pricing policy |
| Bundles & Sales Packages | Fixed/mixed/configurable commercial packages, quantity deals, package price and eligibility | Physical kitting, stock consumption, warehouse assembly |
| Quotes & Negotiation | Quote requests, revisions, negotiation, approval, acceptance, expiry | Inventory reservation authority |
| Sales Orders | Order draft, validation, placement, confirmation, amendment, cancellation request, history | Physical stock ledger or accounting journal |
| Buyer Experience | Portal, quick/repeat order, saved lists, bulk order entry, documents and status | Core commercial rules duplicated in frontend |
| Sales Operations | Sales territories/portfolios, tasks, follow-ups, approval queues, optional incentive rules | Payroll and financial ledger |
| Fulfillment Coordination | Availability/reservation requests, delivery preferences, shipment references, status and exceptions | Warehouse execution, fleet or route optimization |
| Returns & Claims | Customer return request, reason, evidence, approval, disposition request, credit/refund coordination | Physical receipt/inspection or credit-note posting |
| Channel & Integration Hub | PinMarket adapter, accounting/warehouse adapters, external IDs, sync policies, delivery/retry state | Domain ownership of external systems |
| Commercial Analytics | Quote conversion, sales performance, customer/product demand, offer effectiveness | Fabricated costs or accounting metrics not supplied by authorities |

Module boundaries should be revised when detailed workflows and ownership evidence justify it. Do not create a separate deployable service for every row by default.

## 5. Critical workflows to model before implementation

### 5.1 Quote-to-order
Inquiry → draft quote → price/eligibility evaluation → negotiation/revision → approval (if needed) → customer acceptance → order creation → immutable accepted-terms snapshot.

### 5.2 Order-to-fulfillment coordination
Order validation → availability request → reservation/allocation response → fulfillment request → warehouse picking/packing/dispatch → shipment/status events → delivery evidence → commercial closure.

A warehouse rejection, partial availability, reservation expiry, split shipment, or dispatch failure must have explicit states and customer-facing handling.

### 5.3 Offer and package evaluation
Resolve customer eligibility → select applicable contract/list → quantity and pack constraints → evaluate promotions → apply stacking/exclusion policy → approval for overrides → freeze evaluated terms on accepted order.

Define deterministic precedence and explain every applied or rejected discount. Never let UI code independently calculate final prices.

### 5.4 Order-to-accounting handoff
Accepted commercial order / invoice-ready event → accounting command or document request → acknowledgement with external document ID → status/reconciliation. Distinguish order acceptance, invoice issuance, payment receipt, settlement, and accounting allocation; they are not synonyms.

### 5.5 Return-to-credit coordination
Return request → commercial eligibility/approval → warehouse return authorization and inspection → accepted/rejected quantities and condition → accounting credit/refund document request → acknowledgement and customer update.

## 6. Initial domain invariants

1. Every order belongs to one selling business and one buyer organization.
2. Every accepted order line retains the exact product reference, description, unit, quantity, unit price, discount, tax-treatment reference, and commercial terms agreed at acceptance.
3. Later catalog or price-list changes do not rewrite accepted historical terms.
4. Price evaluation is deterministic, explainable, versioned, and performed by one domain service.
5. A promotion cannot be applied outside its effective period, eligibility, budget/usage, or stacking rules.
6. MOQ, order multiples, case/pack constraints, and bundle composition are validated server-side.
7. Commercial order state is not inferred solely from a warehouse or accounting status.
8. Warehouse availability/reservation is authoritative only when confirmed by the inventory product; a cached quantity is advisory.
9. A reservation timeout/rejection does not silently delete the commercial order.
10. A warehouse dispatch event is not equivalent to proof of customer delivery.
11. An accounting acknowledgement is not equivalent to payment settlement; settlement is not equivalent to allocation.
12. External commands/events are idempotent and correlated; duplicate delivery cannot create duplicate orders, invoices, reservations, or returns.
13. Cross-product failures are visible, retryable, and reconcilable.
14. PinMarket-originated and direct orders enter the same core commercial validation path, with channel attribution retained.
15. A wholesaler can complete core catalog, quote, and order workflows with PinMarket disconnected.

These are initial proposed invariants and require workflow-level refinement before implementation.

## 7. Integration contracts and authority

### Accounting adapter
B2B sends agreed commercial facts and requests the appropriate accounting document/action. Accounting returns external document identifiers and authoritative financial status. B2B stores references and display projections only.

Open contract topics: invoice trigger, tax calculation, customer credit/available-credit authority, payment terms, payment intent/settlement, credit notes, refunds, and reconciliation.

### Inventory/warehouse adapter
B2B sends availability/reservation/fulfillment commands and receives authoritative acknowledgements and lifecycle events. It may cache availability for browsing, clearly marked as indicative and timestamped.

Open contract topics: product/SKU identity, UOM conversion, reservation TTL, partial allocation, substitutions, split fulfillment, cancellation race, backorder, returns authorization, and delivery evidence.

### PinMarket adapter
The adapter maps B2B catalog/offer/order concepts to marketplace contracts. Channel-specific IDs and status mappings remain at the boundary. B2B must not require a marketplace account to create a direct buyer or order.

Open contract topics: listing ownership, price authority, buyer identity mapping, order acceptance timing, marketplace commission/fees, payment settlement, cancellation, returns, and conflict resolution.

### Product identity
A canonical product/SKU identity is a cross-product prerequisite. The authority and lifecycle for product creation, variant identity, barcode/GTIN, UOM and pack hierarchy must be decided explicitly. Until then, use external references and mapping contracts; do not assume shared database tables.

## 8. Modularity and deployment posture

Initial recommendation: a modular monolith with strict internal module contracts, explicit domain/application layers, and ports/adapters for external systems. This avoids premature distributed-system complexity while preserving the option to extract modules later.

Required properties:
- Domain logic does not depend on HTTP, templates, UI, or vendor SDKs.
- External systems are accessed only through adapters.
- Modules do not write one another's tables directly.
- Cross-module behavior uses explicit application interfaces/events.
- Integration delivery uses an outbox/inbox or equivalent durable mechanism, idempotency, retries, dead-letter visibility, correlation IDs, and reconciliation.
- Optional PinMarket connectivity can be disabled without disabling standalone B2B.
- Business/tenant scoping and authorization apply to every entry point, including APIs, imports, jobs, reports and integrations.

This is a logical architecture recommendation, not a commitment to a framework or hosting model.

## 9. Explicit exclusions from the initial B2B scope

- General ledger, journal entries, accounting periods, financial statements, bank reconciliation, cashbook, AR/AP subledgers.
- Stock movement ledger, warehouse bins, stock valuation/costing, physical receiving, picking, packing, dispatch execution, stock adjustment.
- Fleet/route optimization and carrier operations.
- Payroll/HR.
- Marketplace membership as a prerequisite.
- Duplicated accounting or inventory master data.

## 10. Architecture questions to resolve next

1. Is the primary installation one independent database per wholesaler, hosted multi-tenant SaaS, or both?
2. Which product owns canonical product/SKU/variant/UOM identity?
3. Where is customer credit policy authoritative, and what happens when accounting is unavailable?
4. Is B2B responsible for generating commercial invoices, or only requesting accounting-issued invoices?
5. What is the exact distinction between a quote, accepted order, invoice, shipment and delivery?
6. Which bundle types are commercial-only versus require physical warehouse kitting?
7. Are sales representatives and commissions required in the first release?
8. Which PinMarket workflows are in scope for the first adapter release?
9. What customer, product and order data may be cached locally, and for how long?
10. What are the legal/tax requirements for the initial operating jurisdictions?

## 11. Evidence and status

- **Accepted product boundary:** DEC-003.
- **Proposed architecture:** this document; it is a design proposal, not implemented software.
- **External product behavior:** not certified by this document.
- **Tests:** none executed; this is architecture research/design only.
