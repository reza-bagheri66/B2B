# Commercial Engine — Pricing, Offers and Sales Packages

**Status:** Initial domain design; proposed, not implemented  
**Last updated:** 2026-11-25  
**Parent:** `architecture/target-product-boundaries.md`  
**Related:** `CAPABILITIES.md`, `DOMAIN_GLOSSARY.md`, `ROADMAP.md`

## 1. Purpose

The commercial engine determines the terms under which a specific buyer may purchase a specific assortment at a specific time and through a specific channel.

It is not merely a discount calculator. It must combine:
- Buyer identity, eligibility and segment.
- Product/assortment eligibility.
- Contractual and list pricing.
- Quantity, pack and minimum-order constraints.
- Promotions and campaign conditions.
- Commercial bundle/package rules.
- Authorization and approval policies.
- Currency, rounding and tax-treatment references.
- Effective time and channel context.

The result must be deterministic, explainable and reproducible. The same input facts and rule versions should produce the same commercial evaluation.

## 2. Separate the concepts

Do not collapse these concepts into one generic “discount” table:

1. **Base/list price:** published starting price for an item under a price list.
2. **Contract price:** negotiated price or commercial term for a buyer/agreement.
3. **Quantity price:** price selected by a quantity or volume tier.
4. **Promotion:** temporary conditional benefit applied when eligibility and trigger rules are met.
5. **Coupon:** buyer-presented token that activates or qualifies for a promotion.
6. **Rebate:** retrospective benefit earned across a period or accumulated purchases; its accounting treatment is external.
7. **Bundle/package:** commercial offer containing multiple products or choices under a defined price/benefit.
8. **Manual override:** authorized human intervention, with reason and audit trail.

These have different lifecycles, evaluation semantics, audit needs and external accounting consequences.

## 3. Evaluation context

Every evaluation should receive a normalized context, conceptually containing:

- Selling business and branch.
- Buyer organization, purchasing location and buyer identity where relevant.
- Sales channel (direct portal, sales representative, PinMarket, API, etc.).
- Currency and effective timestamp.
- Requested product/SKU lines and quantities.
- UOM/pack information under the agreed product identity contract.
- Applicable customer agreement and eligibility facts.
- Coupon/promotion codes.
- Relevant order-level facts (subtotal, category totals, delivery region if commercially relevant).
- Rule-set/version identifiers.

The context must be explicit. Do not let the engine infer critical facts from UI state or mutable global settings.

## 4. Evaluation pipeline (proposed)

1. **Normalize input:** validate quantities, units, currency, buyer and channel identity.
2. **Check buyer eligibility:** account status, approval, customer group and agreement validity.
3. **Check assortment eligibility:** confirm the buyer/channel may purchase each requested item.
4. **Resolve applicable base/contract price:** select the winning price according to a versioned precedence policy.
5. **Apply quantity rules:** MOQ, order multiples, pack constraints and quantity-tier selection.
6. **Evaluate eligible promotions:** determine triggers, benefits, caps, budgets and exclusions.
7. **Evaluate bundles:** validate composition/choice constraints and bundle benefit.
8. **Resolve stacking/conflicts:** apply an explicit policy; never rely on database ordering or incidental code order.
9. **Apply authorized overrides:** require permission, reason and approval where configured.
10. **Calculate totals:** apply documented rounding and tax-treatment contract; do not invent tax authority.
11. **Explain result:** return selected price source, applied/rejected rules and human-readable reasons.
12. **Persist evaluation evidence:** store rule versions and a reproducible result reference; accepted quote/order stores a full commercial snapshot.

This pipeline is a proposal. Detailed ordering and interaction rules must be validated with decision tables before implementation.

## 5. Price source and precedence

Potential sources:
- Customer-specific contract.
- Customer-specific price list.
- Customer-group price list.
- Channel-specific price list.
- General/base price list.
- Explicit authorized quote price.

A candidate precedence policy is:

`explicit accepted quote terms > active customer contract > assigned customer price list > assigned segment list > channel/base list`

This is **not yet an accepted business rule**. The final policy must answer:
- Can a contract define a fixed price, a discount from list, or both?
- Does quantity-tier pricing override or modify a contract price?
- Can a channel price override a direct customer contract?
- Can a quote price be lower than policy minimum?
- What happens when multiple contracts overlap?
- Are price lists exclusive or composable?
- Which actor may override and which approvals are required?

Never silently select an arbitrary winner when two rules conflict. Return a conflict requiring configuration or an explicit precedence rule.

## 6. Quantity and packaging rules

Commercial quantity constraints may include:
- Minimum order quantity per line.
- Minimum order value for the order.
- Order quantity multiples.
- Case/carton/pack-only purchasing.
- Mixed-case or assortment pack rules.
- Quantity price breaks.
- Maximum quantity per buyer, campaign or period.
- Incremental tiers versus all-units tiers.

For each rule, define:
- Quantity basis and UOM.
- Whether the threshold is per line, SKU, category or whole order.
- Whether quantities across multiple deliveries aggregate.
- Boundary behavior at exact thresholds.
- Rounding and conversion source.
- Error vs warning vs approval-required behavior.

Physical package handling and warehouse units remain owned by the inventory/product-master contract. B2B validates the commercial order quantity and pack offer; it does not create warehouse stock units.

## 7. Promotion model

A promotion should have explicit dimensions:

### Identity and lifecycle
- Name, code/reference, description and owner.
- Draft, pending approval, scheduled, active, paused, exhausted, expired, cancelled.
- Effective start/end timestamps and timezone policy.
- Version and immutable published revision.

### Eligibility
- Buyer, buyer group, contract, channel or geography.
- Products, categories, assortment or bundle.
- Minimum quantity, spend, line count or qualifying combination.
- New/existing buyer or first-order condition where justified.

### Benefit
- Percentage discount.
- Fixed amount discount.
- Fixed promotional price.
- Buy-X-get-Y or threshold reward.
- Bundle price or free/bonus item.
- Shipping benefit only if delivery-cost ownership is defined.

### Limits
- Per-buyer redemption count.
- Global usage cap.
- Budget cap.
- Maximum discount amount.
- Per-order and per-period limits.
- Excluded products/customers/channels.

### Conflict policy
- Stackable or exclusive.
- Priority group and deterministic tie-break.
- Whether promotion applies before/after quantity price.
- Whether discount is allocated to lines or remains order-level.
- Whether coupon is required.
- Whether benefits can be combined with contract prices.

Every applied promotion must be explainable. Every rejected candidate should have a reason useful to the wholesaler operator (e.g. buyer ineligible, date not active, threshold not met, cap exhausted, excluded item, conflicts with higher-priority offer).

## 8. Bundle and sales-package types

Distinguish commercial structure from physical fulfillment.

### Fixed bundle
Predetermined products and quantities sold under one commercial package price or benefit.

### Mixed bundle
Buyer chooses from a permitted set of products/categories, subject to quantity or value constraints.

### Configurable bundle
Buyer selects required and optional components within min/max rules, allowed combinations and price adjustments.

### Volume package
A package/benefit unlocked by total quantity or spend, possibly across eligible products.

### Promotional kit
A commercial promotion containing multiple products. It may require warehouse kitting, but B2B only expresses the commercial composition and sends the fulfillment requirement to the warehouse authority.

For every bundle version preserve:
- Bundle identity and revision.
- Component product references and quantities/constraints.
- Selection rules.
- Pricing method and included benefits.
- Eligibility and effective dates.
- Substitution policy.
- Fulfillment/kitting requirement flag or instruction.
- Accepted order snapshot.

Questions requiring decisions:
- Can a bundle contain another bundle?
- Can components be substituted after order acceptance?
- Is bundle pricing fixed, sum-of-components less discount, or rule-derived?
- How are returns handled for a partially returned bundle?
- Does a free item have a separately recorded commercial value?
- Can warehouse split a bundle across shipments?

## 9. Quote and order price snapshots

At quote issue and especially at acceptance, preserve:
- Buyer and channel context.
- Product/SKU references and display descriptions.
- Quantity, UOM and pack description.
- Unit/list/contract price basis.
- Selected price list, contract and rule revisions.
- Applied discounts and promotion references.
- Bundle composition and version.
- Tax-treatment reference and calculation source.
- Currency, rounding policy and totals.
- Manual overrides, actor, reason and approvals.
- Evaluation timestamp and engine/policy version.

Later changes to catalog, price lists, promotions or contracts must not rewrite accepted terms. Amendments create a new controlled revision and coordinate any already-issued reservation, invoice or fulfillment effects.

## 10. Explainability and simulation

Before publishing a price list or promotion, authorized users should be able to simulate:
- A selected customer and customer segment.
- A product/quantity combination.
- A complete representative order.
- Competing promotions and contract prices.
- Boundary quantities immediately below/at/above a threshold.
- Start/end time boundaries.
- Usage cap exhaustion and customer eligibility.

The engine should show:
- Winning price source and why it won.
- Quantity tier selected.
- Promotions considered, applied and rejected with reasons.
- Bundle composition and price derivation.
- Approval requirements.
- Final buyer-visible result and a breakdown.

Simulation must not consume a coupon, reserve stock, create an order or mutate campaign counters.

## 11. Concurrency, limits and idempotency

Promotions with scarce usage or budgets create concurrent redemption risk. Before implementation, define:
- Atomic reservation/consumption of promotion capacity.
- Whether capacity is held at cart, quote acceptance or order acceptance.
- Release behavior on order cancellation/expiry.
- Idempotency for duplicate order submission and coupon redemption.
- Consistency of global and per-customer caps across concurrent requests.
- Reconciliation for delayed external payment or order failures.

Do not claim a campaign cap is enforced merely because a counter field exists; enforcement needs a concurrency-safe transaction design.

## 12. Initial domain invariants

1. A buyer cannot receive a price or offer for an assortment they are not eligible to purchase.
2. Every price result identifies its source and policy version.
3. Overlapping applicable price rules cannot resolve nondeterministically.
4. MOQ, order multiple and pack constraints are validated server-side.
5. Promotion eligibility and limits are evaluated at a defined instant and context.
6. Promotion stacking/exclusion behavior is explicit and deterministic.
7. Accepted quote/order commercial terms are immutable snapshots.
8. Changes to future price rules do not rewrite past accepted agreements.
9. Manual overrides have actor attribution, reason and configured approval.
10. A commercial bundle is not proof of physical stock availability or warehouse assembly.
11. Simulation has no redemption, reservation or order side effects.
12. Duplicate commands cannot consume a promotion cap or create duplicate commercial orders more than once.

These are proposed invariants and must be refined through scenario and decision-table review.

## 13. First scenario catalogue

Detailed decision tables should be added for:
- Customer contract price versus group price list.
- Quantity tier versus contract price.
- Two overlapping promotions.
- Coupon plus automatic promotion.
- Promotion cap reached by concurrent orders.
- MOQ and order multiple at threshold boundaries.
- Mixed bundle with unavailable component.
- Partial return of fixed or configurable bundle.
- Quote accepted after underlying list price changes.
- Manual override requiring approval.
- PinMarket channel price/fee versus direct-channel price.
- Tax/rounding across line-level and order-level discounts.

## 14. Current status and next steps

- [x] Establish commercial engine scope and separate concepts.
- [x] Draft evaluation pipeline and initial invariants.
- [ ] Decide canonical product/SKU/UOM contract.
- [ ] Define price source precedence using representative business scenarios.
- [ ] Define quantity-tier calculation semantics.
- [ ] Define promotion stacking and discount allocation.
- [ ] Define fixed/mixed/configurable bundle semantics.
- [ ] Define quote/order snapshot schema conceptually.
- [ ] Define promotion capacity concurrency lifecycle.
- [ ] Validate scenarios with wholesalers and external product boundaries.

No code has been implemented and no tests have been run. This document is a proposed domain design for continued discovery.
