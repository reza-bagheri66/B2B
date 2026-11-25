# B2B Architecture Principles

**Status:** Initial principles  
**Last updated:** 2026-11-25  
**Related:** DEC-003 and `architecture/target-product-boundaries.md`

## Product and modularity
1. Standalone first; PinMarket connectivity is optional.
2. B2B owns wholesale commercial intent, not accounting or physical inventory truth.
3. Organize around business capabilities and bounded contexts, not merely technical layers.
4. Prefer a modular monolith initially; extract services only for demonstrated scale, isolation or team-ownership reasons.
5. A module exposes explicit application contracts; other modules must not write its tables directly.
6. Keep domain rules independent from UI, HTTP framework and vendor SDKs.

## Domain correctness
7. Price evaluation must be deterministic, explainable, versioned and centralized.
8. Accepted quotes/orders preserve immutable snapshots of agreed commercial terms.
9. Product bundles are commercial constructs; physical kitting belongs to warehouse authority.
10. Distinguish quote, accepted order, invoice, payment, shipment, dispatch and delivery.
11. Every important state transition has an authorized actor, preconditions, timestamp and audit history.
12. Never treat cached stock or financial data as authoritative.

## Integration resilience
13. No cross-product database writes.
14. Use versioned contracts, stable external IDs and explicit mapping.
15. Commands and event consumers must be idempotent.
16. Use durable outbound delivery (outbox or equivalent), inbound deduplication, retries and visible dead-letter handling.
17. Correlate workflows across products and provide reconciliation tools.
18. Define behavior for timeout, duplicate, out-of-order, rejected and delayed messages.
19. Do not assume distributed transactions across independent products.
20. Optional integrations must be disableable without disabling core B2B operations.

## Security and governance
21. Apply organization/customer scoping and authorization to APIs, jobs, imports, reports and integrations.
22. Record material commercial changes, approvals, overrides and sensitive reads where justified.
23. Protect secrets and verify integration identities/signatures.
24. Separate user permissions from business approval policies.

## Data and evolution
25. Define one authoritative owner for every business fact.
26. Store snapshots/references/projections only with clear freshness and ownership semantics.
27. Use explicit schema and contract versioning.
28. Make migrations and data lifecycle changes backward-aware.
29. Avoid premature abstraction; generalize after real variation is understood.
30. Document decisions, alternatives, consequences and revisit triggers.

## Evidence labels
- **Accepted:** explicit product-owner decision.
- **Proposed:** architecture recommendation awaiting validation.
- **Open:** unresolved decision.
- **External authority:** owned by a connected product/provider.
