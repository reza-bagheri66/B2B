# B2B Product Vision

**Status:** Living product definition — initial version  
**Last updated:** 2026-11-25

## Vision

Build a modular, standalone wholesale sales and commercial-management platform that enables wholesalers to serve stores and other business buyers through differentiated assortments, negotiated terms, intelligent offers, sales packages, reliable order workflows, and connected fulfillment.

B2B should be useful to a small wholesaler from its first day and scale in capability for distributors and larger wholesale organizations without forcing them to adopt PinMarket or duplicate specialist accounting and warehouse products.

## The problem we solve

Wholesale selling is more complex than displaying products and accepting orders. A wholesaler may need to manage:
- Different prices and assortments for different stores.
- Negotiated customer agreements and quantity-based pricing.
- Minimum order quantities, order multiples, cases, packs and mixed bundles.
- Time-, quantity- and customer-limited promotions.
- Quotes, revisions, approvals and accepted commercial commitments.
- Repeat purchasing and sales-representative-assisted orders.
- Partial availability, split fulfillment, delivery exceptions and returns.
- Reliable exchange of commercial facts with independent accounting and warehouse systems.

## Target users

- Wholesaler owner or business administrator.
- Sales manager and sales representative.
- Pricing, catalog and promotion operator.
- Order-entry and customer-service operator.
- Retail-store owner, buyer and purchasing clerk.
- Business customer organization with multiple buyers or locations.

## Product promises

1. **Standalone:** direct wholesale business can operate without PinMarket.
2. **Modular:** capabilities have clear business boundaries and can evolve independently.
3. **Commercially powerful:** customer-specific terms, price lists, offers, bundles and negotiated sales are first-class concepts.
4. **Operationally honest:** B2B never pretends to own physical stock or accounting truth.
5. **Integratable:** accounting, inventory/warehouse and PinMarket connect through explicit, versioned contracts.
6. **Progressive:** simple workflows remain simple; advanced controls can be enabled as a business grows.
7. **Auditable:** material commercial decisions, overrides, approvals and accepted terms have traceable history.

## What success looks like

- A store can discover its eligible assortment, understand its price and conditions, and place an order.
- A wholesaler can control who may buy what, at which price, in what quantity, and under which offer.
- The accepted order preserves exactly what buyer and seller agreed.
- Inventory and accounting systems receive reliable requests/facts without shared-database coupling.
- The business can operate direct sales and optionally add PinMarket as another channel.

## Non-goals

B2B is not the accounting application, warehouse-management application, fleet-management suite, payroll system, or a PinMarket membership prerequisite. See `PRODUCT_SCOPE.md` and DEC-003.

## Product design principles

- Model real wholesale rules before designing screens.
- Make price and promotion evaluation deterministic and explainable.
- Separate commercial bundles from physical kitting.
- Preserve historical commercial agreements as snapshots.
- Prefer a modular monolith with strict boundaries initially.
- Add complexity only when it solves a demonstrated business need.

## Open product hypotheses

These are hypotheses, not settled requirements:
- Most wholesalers will need customer segmentation and differentiated price lists.
- Repeat orders and quick/bulk ordering may be high-value daily workflows.
- Customer-specific assortment restrictions may be as important as customer-specific prices.
- Offer and bundle rules need simulation/preview before publication.
- A unified buyer experience can serve direct, representative-assisted and marketplace-originated orders.
