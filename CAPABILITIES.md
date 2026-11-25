# B2B Capability Map

**Status:** Initial capability inventory — continuously evolving  
**Last updated:** 2026-11-25

Legend: `[P0]` foundational / required to establish core product; `[P1]` important next capability; `[P2]` advanced or scale capability; `[Open]` needs discovery.

## 1. Business, organization and access
- [P0] Wholesaler organization profile and operating settings.
- [P0] User accounts, roles, permissions and audit trail.
- [P1] Multiple branches/sales locations.
- [P0] Business buyer organizations and contacts.
- [P1] Multiple purchasing locations and buyer users per customer.
- [P1] Customer onboarding, verification, approval and suspension.
- [P1] Customer groups, tags, segments and sales ownership.
- [P2] Customer hierarchy, parent/child accounts and buying groups.

## 2. Catalog and assortment
- [P0] Sellable product/SKU references and commercial descriptions.
- [P0] Unit and pack presentation (subject to canonical UOM contract).
- [P0] Catalog categories, search and filtering.
- [P1] Customer/group-specific assortment visibility.
- [P1] Product media, specifications and documents.
- [P1] Substitutes and related products.
- [P2] Catalog versions, scheduled publication and channel-specific catalogs.
- [Open] Product master and SKU identity authority.

## 3. Pricing and commercial agreements
- [P0] Base price lists and currency.
- [P0] Customer/group-specific price assignment.
- [P0] Quantity breaks and volume tiers.
- [P0] MOQ, order multiples and pack/case constraints.
- [P1] Contract pricing and negotiated customer terms.
- [P1] Effective dates and scheduled price changes.
- [P1] Price override permissions and approval.
- [P1] Price explanation: why a buyer sees a given price.
- [P2] Multi-currency and jurisdiction-specific tax display.
- [P2] Price simulation and bulk price import/export.

## 4. Offers, promotions and packages
- [P0] Fixed-amount and percentage discounts.
- [P0] Eligibility by customer, segment, product, category and channel.
- [P0] Start/end dates, usage limits and minimum purchase conditions.
- [P1] Quantity/threshold promotions (buy X, save Y; tiered volume offers).
- [P1] Fixed bundles and mixed-product packages.
- [P1] Configurable bundles and customer-selectable composition.
- [P1] Coupon/code-based campaigns.
- [P1] Stacking, exclusion and precedence policies.
- [P1] Budget/cap and per-customer redemption limits.
- [P1] Offer preview, simulation and approval.
- [P2] Personalized recommendations and next-best-offer.
- [P2] Loyalty/rebate programs and retrospective volume incentives.
- [Open] Distinction between instant discount, invoice-level discount, rebate and credit note.

## 5. Quotes and sales orders
- [P0] Cart/order draft and server-side validation.
- [P0] Quote creation, revision, expiry and acceptance.
- [P0] Sales order placement and confirmation.
- [P0] Immutable accepted commercial terms snapshot.
- [P1] Multi-step order approval.
- [P1] Amendments, cancellations and reason codes.
- [P1] Repeat order, saved order templates and quick order.
- [P1] Bulk order entry/import.
- [P1] Backorder/partial availability choices and split fulfillment preference.
- [P2] Blanket orders, scheduled releases and standing orders.
- [P2] EDI/customer procurement integration.
- [Open] Exact lifecycle distinction among quote, order, invoice, shipment and delivery.

## 6. Sales operations and customer service
- [P1] Sales representative assignment and customer portfolio.
- [P1] Tasks, reminders and follow-up history.
- [P1] Sales-assisted order entry with actor attribution.
- [P1] Customer notes and interaction history.
- [P1] Disputes, claims and return requests.
- [P2] Sales targets, incentives and commission rules.
- [P2] Customer health and churn-risk indicators.

## 7. Fulfillment coordination (not warehouse execution)
- [P0] Availability request/response contract.
- [P0] Reservation request and external reservation reference.
- [P1] Requested delivery date/window and delivery instructions.
- [P1] Partial allocation and split-shipment status.
- [P1] Shipment tracking references and exception updates.
- [P1] Delivery confirmation reference/proof.
- [P1] Return authorization request and inspection outcome.
- [Open] Which product owns carrier selection and delivery orchestration.

## 8. Buyer and wholesaler experiences
- [P0] Buyer-facing catalog, prices and eligibility explanation.
- [P0] Place and view orders.
- [P1] Buyer organization with multiple users/permissions.
- [P1] Repeat/quick order and saved lists.
- [P1] Quote negotiation and document access.
- [P1] Wholesaler workspace for catalog, pricing, offers and orders.
- [P2] Mobile-first sales representative experience.
- [P2] Customer-specific dashboards and notifications.

## 9. Integrations and platform capabilities
- [P0] Versioned API contracts and external ID mapping.
- [P0] Idempotency, durable delivery, retries and reconciliation.
- [P0] Accounting integration adapter.
- [P0] Inventory/warehouse integration adapter.
- [P1] Optional PinMarket channel adapter.
- [P1] Import/export and bulk operations.
- [P1] Audit events, correlation IDs and integration health.
- [P2] Payment, tax, messaging, e-invoicing and logistics provider adapters.
- [P2] Webhooks and partner/developer integration tools.

## 10. Commercial intelligence
- [P1] Sales by customer, product, category, channel and representative.
- [P1] Quote conversion and order frequency.
- [P1] Promotion redemption and incremental sales analysis.
- [P1] Customer retention and repeat purchase.
- [P2] Demand trends and reorder suggestions.
- [P2] Commercial margin views, only when trustworthy cost data is provided by an authoritative source.

## Explicit exclusions
General ledger, accounting subledgers, physical stock ledger, inventory valuation, warehouse execution, fleet management and payroll are not B2B capabilities. See `PRODUCT_SCOPE.md`.

## Discovery discipline
A capability marked P0/P1/P2 is a planning hypothesis, not a commitment to implement it immediately. Before implementation, define its user, workflow, invariants, authority, failure modes and acceptance criteria.
