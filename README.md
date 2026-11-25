# PinMarket B2B

Independent business-management product for retailers and wholesalers.

B2B is intended to be useful without PinMarket marketplace membership. Its accounting and inventory core must operate independently; PinMarket connectivity is optional.

## Current work

- [DEC-001 — Product direction and source-code audit method](decisions/DEC-001-b2b-source-code-audit.md)
- [DEC-002 — B2B-only research scope and architecture-pattern method](decisions/DEC-002-b2b-research-scope-and-method.md)
- [Candidate project verification](research/candidate-projects.md)
- [Fincas source-code audit](research/repository-audits/fincas.md)
- [DepotLedger implementation audit](research/repository-audits/depotledger.md)
- [Legacy Django-ERP assessment](research/repository-audits/django-erp.md)
- [Django Ledger accounting-engine audit](research/repository-audits/django-ledger.md)
- [Spree B2B commerce feature scan](research/repository-audits/spree-commerce.md)
- [Preliminary comparative analysis](research/comparative-analysis.md)

## Research principles

1. Verify repository identity, license, default branch, and inspected commit before drawing conclusions.
2. Separate repository claims and architecture documents from behavior demonstrated by implementation.
3. This research phase is static architecture inspection only; candidate test suites are not executed.
4. Do not copy third-party code without a license and compatibility review.
5. Keep this repository independent from the PM application repository.
