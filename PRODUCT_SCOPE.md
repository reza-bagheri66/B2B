# Product Scope

**Status:** Living scope baseline  
**Last updated:** 2026-11-25  
**Authority:** DEC-003

## In scope — B2B owns

### Commercial identity and access
- Wholesaler organization profile and sales branches.
- Business buyers, buyer organizations, contacts and purchasing locations.
- Users, roles, permissions, onboarding and buyer approval.
- Customer groups, segments and account ownership.

### Sellable catalog and assortment
- Commercial product presentation, SKU references, descriptions, attributes and media.
- Assortment visibility by customer, segment, channel or agreement.
- Publication status and catalog organization.
- Product identity synchronization through an explicit product-master contract.

### Commercial terms
- Price lists and customer/group-specific pricing.
- Contract prices and negotiated terms.
- Quantity breaks, volume tiers, MOQ and order multiples.
- Case, pack and unit price presentation.
- Effective dates, approval and authorized overrides.

### Offers and sales packages
- Promotions, campaigns, coupons and eligibility.
- Discount limits, usage limits, stacking and exclusion rules.
- Fixed, mixed and configurable commercial bundles.
- Quantity deals, threshold offers and promotional packages.
- Offer simulation, preview, scheduling and performance.

### Sales lifecycle
- Inquiry, quotation, negotiation, quote revision and approval.
- Cart/order draft, validation, placement, confirmation and amendment.
- Cancellation requests and commercial order history.
- Repeat order, saved lists, quick order and bulk order entry.

### Sales and customer operations
- Sales representatives, customer portfolios and follow-up tasks.
- Customer service, disputes, claims and return requests.
- Buyer portal and wholesaler workspace.
- Commercial analytics and sales effectiveness.

### Fulfillment coordination
- Availability and reservation requests to warehouse system.
- Requested delivery windows, split shipment preferences and instructions.
- Shipment references, fulfillment status and exception communication.
- Return authorization/inspection coordination.

### Integration
- Accounting adapter.
- Inventory/warehouse adapter.
- Optional PinMarket channel adapter.
- Future payment, tax, messaging, logistics and external catalog adapters.

## Out of scope — owned by separate products

### Accounting product
- General ledger, chart of accounts and journals.
- Accounts receivable/payable ledger and payment allocation.
- Cash/bank management and reconciliation.
- Financial statements, accounting periods and tax/accounting postings.
- Accounting-issued invoices and credit documents where designated by accounting authority.

### Inventory/warehouse product
- Physical stock ledger and stock movements.
- Warehouse locations/bins and inventory valuation/costing.
- Receiving, put-away, picking, packing and dispatch execution.
- Physical stock adjustments, transfers and return inspection.
- Authoritative reservation/allocation and on-hand quantity.

### Other excluded capabilities
- Fleet and route optimization.
- Payroll and HR.
- PinMarket-only identity or membership requirement.

## Boundary rule

B2B owns the **commercial agreement and customer demand**. Accounting owns **financial records and postings**. Inventory/warehouse owns **physical stock and warehouse execution**. PinMarket owns its marketplace channel records while B2B retains the wholesaler's commercial rules and accepted wholesale order.

## Important unresolved ownership questions

- Canonical product/SKU/variant/UOM master.
- Customer credit limit and available-credit authority.
- Tax calculation authority.
- Payment intent, settlement evidence and payment allocation boundary.
- Whether commercial invoice drafting occurs in B2B or is fully delegated to accounting.
- Delivery orchestration ownership.
