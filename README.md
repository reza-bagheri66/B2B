# PinMarket B2B

A standalone, modular wholesale sales and commercial-management product for wholesalers selling to retail stores and other business buyers.

B2B must work independently of PinMarket. It owns the wholesale commercial lifecycle—customer relationships, assortments, pricing, offers, sales packages, quotes, orders and fulfillment coordination. Accounting and inventory/warehouse management are separate products and remain authoritative for their respective domains. PinMarket is an optional marketplace/channel integration.

## Product and planning documents

- [Product vision](PRODUCT_VISION.md)
- [Product scope and ownership boundaries](PRODUCT_SCOPE.md)
- [Capability map](CAPABILITIES.md)
- [Architecture principles](ARCHITECTURE_PRINCIPLES.md)
- [Domain glossary](DOMAIN_GLOSSARY.md)
- [Roadmap — living document](ROADMAP.md)
- [Open questions and decision register](OPEN_QUESTIONS.md)

## Architecture documents

- [DEC-003 — Wholesale product scope and system boundaries](decisions/DEC-003-wholesale-product-scope-and-boundaries.md)
- [Initial target product boundaries and architecture charter](architecture/target-product-boundaries.md)
- [Commercial engine: pricing, offers and sales packages](architecture/commercial-engine-pricing-offers-bundles.md)

## Research and evidence

- [DEC-001 — Product direction and source-code audit method](decisions/DEC-001-b2b-source-code-audit.md)
- [DEC-002 — B2B-only research scope and architecture-pattern method](decisions/DEC-002-b2b-research-scope-and-method.md)
- [Candidate project verification](research/candidate-projects.md)
- [Fincas source-code audit](research/repository-audits/fincas.md)
- [DepotLedger implementation audit](research/repository-audits/depotledger.md)
- [Legacy Django-ERP assessment](research/repository-audits/django-erp.md)
- [Django Ledger accounting-engine audit](research/repository-audits/django-ledger.md)
- [Spree B2B commerce feature scan](research/repository-audits/spree-commerce.md)
- [Preliminary comparative analysis](research/comparative-analysis.md)

## Research and design principles

1. B2B is researched and designed as an independent wholesale product; PinMarket is optional.
2. Accounting and inventory/warehouse are separate authoritative products, not duplicated B2B subsystems.
3. Keep business ownership explicit and integrate through versioned contracts, stable external IDs, idempotency, durable delivery, retries and reconciliation.
4. Verify repository identity, license, default branch, and inspected commit before drawing conclusions.
5. Separate implemented behavior from documented design intent and our own recommendations.
6. This architecture-research phase is static inspection and design only; candidate test suites are not executed.
7. Do not copy third-party code without a license and compatibility review.
8. Prefer a modular monolith with strict domain boundaries until there is evidence to justify service extraction.

## Document governance

- Root-level product documents are the current navigation and planning index.
- `ROADMAP.md`, `CAPABILITIES.md`, `OPEN_QUESTIONS.md` and `DOMAIN_GLOSSARY.md` are living documents.
- Detailed domain decisions belong in `decisions/`; detailed designs belong in `architecture/`.
- Documenting a capability does not mean it is implemented or verified.
