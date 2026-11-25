# B2B Product Roadmap

**Status:** Living roadmap — discovery and architecture stage  
**Last updated:** 2026-11-25  
**Rule:** Update this file whenever a capability, boundary, dependency, decision or phase status changes. Dates are intentionally omitted until scope and capacity are understood.

## Product north star

A standalone, modular wholesale sales platform with differentiated commercial terms, offers and packages, robust order workflows, and optional connections to separate accounting, inventory/warehouse and PinMarket products.

## Roadmap at a glance

| Phase | Focus | Current status | Exit condition |
|---|---|---|---|
| 0 | Product identity, scope and system boundaries | In progress / baseline recorded | Product boundaries and exclusions accepted |
| 1 | Wholesale domain discovery and capability map | In progress | Critical workflows, actors, rules and exceptions documented |
| 2 | Commercial engine: catalog, pricing, offers and bundles | In progress — initial domain draft | Deterministic rule model and complete scenarios approved |
| 3 | Quote, order and buyer experience | Planned | Quote-to-order lifecycle and buyer journeys specified |
| 4 | External product contracts | Planned | Accounting, inventory and PinMarket contracts and failure modes specified |
| 5 | Modular target architecture and data ownership | Planned | Bounded contexts, interfaces, tenancy and identity decisions approved |
| 6 | Delivery planning and implementation foundation | Not started | Prioritized release plan and technical foundation approved |
| 7 | Core wholesale release | Not started | Standalone buyer-to-order workflows deliver agreed acceptance criteria |
| 8 | Advanced sales and commercial intelligence | Not started | Advanced packages, sales operations and analytics delivered incrementally |
| 9 | Channel expansion and scale | Not started | Optional PinMarket and partner integrations operationally mature |

## Phase 0 — Product identity and boundaries

**Status:** Baseline recorded; continue validation.

- [x] Define B2B as standalone wholesale sales/commercial product.
- [x] Keep accounting as a separate authoritative product.
- [x] Keep inventory/warehouse as a separate authoritative product.
- [x] Make PinMarket an optional channel integration.
- [x] Record DEC-003 and initial target architecture charter.
- [ ] Confirm deployment model: single-business installation, multi-tenant SaaS, or both.
- [ ] Decide product/SKU/UOM master ownership.
- [ ] Decide customer credit and tax authority boundaries.

## Phase 1 — Wholesale domain discovery

**Status:** In progress.

- [x] Create initial capability map.
- [x] Create initial domain glossary.
- [ ] Map buyer, wholesaler, representative and operator journeys.
- [ ] Document wholesale lifecycle from prospect/onboarding through repeat purchase.
- [ ] Identify business variants: cash-and-carry, delivered wholesale, distributor, import-led wholesaler, multi-branch wholesaler.
- [ ] Catalogue exceptions: partial availability, substitution, split delivery, price override, order amendment, cancellation race, returns and claims.
- [ ] Validate priorities with real wholesale operating scenarios.
- [ ] Build a requirements traceability matrix linking capabilities to workflows and evidence.

## Phase 2 — Commercial engine

**Status:** Planned; first detailed design area.

- [ ] Define product/assortment presentation contract.
- [ ] Define price-list model and precedence.
- [ ] Define customer/group/contract pricing.
- [ ] Define quantity breaks, MOQ, order multiples and pack rules.
- [ ] Define promotion eligibility, stacking, exclusions, caps and redemption.
- [ ] Define fixed, mixed and configurable commercial bundles.
- [ ] Define offer simulation, preview, approval and publication lifecycle.
- [ ] Define deterministic price calculation and explanation record.
- [ ] Define accepted quote/order commercial snapshot.
- [ ] Create adversarial examples and decision tables for rule conflicts.

## Phase 3 — Quote, order and buyer experience

**Status:** Planned.

- [ ] Define inquiry and quote lifecycle.
- [ ] Define negotiation, revisions, expiry and acceptance.
- [ ] Define cart/order validation and placement.
- [ ] Define order approval, amendment and cancellation.
- [ ] Define repeat order, saved lists, quick order and bulk entry.
- [ ] Define buyer organization with multiple users and purchasing locations.
- [ ] Define sales-assisted ordering and actor attribution.
- [ ] Define buyer notifications and document access.

## Phase 4 — External integration contracts

**Status:** Planned.

- [ ] Define product/SKU identity mapping.
- [ ] Define inventory availability/reservation/fulfillment contract.
- [ ] Define accounting document/payment/credit contract.
- [ ] Define PinMarket catalog/offer/order channel contract.
- [ ] Define external IDs, idempotency, correlation and event versioning.
- [ ] Define outbox/inbox, retry, dead-letter and reconciliation behavior.
- [ ] Define graceful degradation when an external product is unavailable.

## Phase 5 — Target architecture

**Status:** Planned.

- [ ] Confirm bounded contexts and module responsibilities.
- [ ] Decide modular monolith structure and internal contracts.
- [ ] Decide deployment and tenant isolation model.
- [ ] Decide canonical product/customer identity and data ownership.
- [ ] Define authorization, audit and approval policy architecture.
- [ ] Define API/event standards and contract compatibility policy.
- [ ] Define data retention, privacy and operational observability.

## Phase 6 — Delivery and implementation foundation

**Status:** Not started; no implementation commitment yet.

- [ ] Select framework/runtime only after architecture constraints are clear.
- [ ] Define environments, secrets, migrations and release strategy.
- [ ] Define CI, quality gates, security review and integration contract tests.
- [ ] Define observability, backup, recovery and support procedures.
- [ ] Break architecture into independently deliverable increments.

## Phase 7 — Core standalone wholesale release

**Status:** Not started.

Candidate minimum workflow:
- [ ] Wholesaler and buyer setup.
- [ ] Sellable catalog and buyer assortment.
- [ ] Basic and customer-specific pricing.
- [ ] MOQ/order multiples and basic offers.
- [ ] Quote and order placement.
- [ ] Inventory availability/reservation adapter.
- [ ] Accounting handoff adapter.
- [ ] Buyer order history and wholesaler order workspace.

The exact MVP is not frozen.

## Phase 8 — Advanced commercial capabilities

**Status:** Not started.

- [ ] Advanced bundles and configurable packages.
- [ ] Contract lifecycle and scheduled price changes.
- [ ] Sales representative portfolios and follow-ups.
- [ ] Rebate/loyalty concepts after accounting boundary validation.
- [ ] Returns/claims coordination.
- [ ] Sales and offer analytics.
- [ ] Standing orders and scheduled releases.

## Phase 9 — Channels and scale

**Status:** Not started.

- [ ] Optional PinMarket adapter.
- [ ] Additional partner/customer procurement integrations.
- [ ] EDI/webhook capabilities where justified.
- [ ] Multi-branch and advanced organization support.
- [ ] Performance, scale and operational maturity improvements.

## Change log

- **2026-11-25:** Initial roadmap created from DEC-003 and the first target product-boundary charter.\n- **2026-11-25:** Added the commercial-engine domain draft; Phase 2 moved to in progress. The draft is not yet a validated or approved pricing policy.
- Future updates must summarize what changed, why, and which decisions/documents were affected.

## Roadmap governance

- A roadmap item is not a committed delivery date.
- Do not mark an item complete merely because it is documented; distinguish specified, approved, implemented and verified.
- Reprioritize based on business value, dependency, risk and evidence.
- Keep unresolved decisions visible in `OPEN_QUESTIONS.md`.
