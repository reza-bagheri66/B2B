# Fincas — Source-Code Audit

**Audit status:** Initial static audit completed; runtime verification pending  
**Research date:** 2026-11-25  
**Repository:** https://github.com/Logos-Flux/fincas  
**Inspected ref:** `main`  
**Inspected commit:** `05338b8824c3f483fee33d437bddff22c39a9b3c`

## 1. Executive summary

Fincas is a substantial, modular Django ERP with a Qwik headless storefront using the same ERP data through a REST API. The repository contains real accounting, purchasing, inventory, orders, payments, CRM, fulfillment, reporting, and integration code. It is materially more than a tutorial or a bare scaffold.

The project is nevertheless explicitly Beta and documents a one-company-per-instance deployment model. Its accounting has a useful double-entry foundation and a centralized posting service, but balance validation remains an application-level responsibility. The inventory code inspected maintains mutable stock-balance rows and emits adjustment signals; a first-class append-only stock movement ledger was not found in the inspected repository search.

**Initial recommendation:** Study Fincas closely for accounting domain structure, document-to-ledger posting, fiscal periods, pricing, APIs, plugin boundaries, and integrated storefront design. Do not adopt it wholesale as B2B's foundation. Its tenancy model and inventory audit trail require particular attention.

## 2. Identity, maturity, stack, and license

Repository metadata and source files establish:

- Repository: `Logos-Flux/fincas`
- Default branch: `main`
- Inspected commit: `05338b8824c3f483fee33d437bddff22c39a9b3c`
- Latest commit in the inspected metadata: 2026-11-19
- Package version in `pyproject.toml`: `0.4.6`
- License: MIT
- Python: 3.12+
- Django: `>=6.0,<6.1`
- README-supported production database: PostgreSQL 17
- README status: Beta
- Deployment model: one company per instance
- The repository is organized as top-level Django apps and includes a distributable Python package named `fincas`; the import/settings package retains the historical `golden_erp` name.

The README says SQLite is used for local source development and tests; production deployment documentation specifies PostgreSQL. This distinction matters when reviewing locking, constraints, and concurrency behavior.

## 3. Architecture and boundaries

The repository has distinct apps for at least:

- `core`: company, users/profiles, roles, audit, document numbering, API keys, outbox and plugin engine.
- `accounting`: chart of accounts, fiscal periods, journal entries/lines, posting and QBO import.
- `inventory`: warehouses and warehouse stock.
- `products`: products and variants.
- `purchasing`: purchase orders, receipts and supplier-side flows.
- `orders`: quotes, sales orders, invoices and line items.
- `payments`: payment and refund workflows.
- `fulfillment`: pick tickets, shipment/fulfillment support.
- `pricing`: price lists and customer-tier price breaks.
- `customers`, `parties`, `crm`, `reporting`, `webhooks` and related modules.

The dependency direction documented by `accounting/posting.py` is useful: operational apps construct posting legs and call into accounting; the GL posting service does not import operational apps back. This is a good pattern to study for B2B's domain boundaries.

The product also has a Qwik City storefront that calls the ERP REST API rather than maintaining a second product catalog/database. This is a useful reference for optional online commerce integration.

## 4. Accounting review

### 4.1 Positive findings

The inspected `accounting/models.py` defines:

- `Account`: company-scoped chart of accounts, account type/subtype, hierarchy and full-name path.
- `FiscalPeriod`: dated accounting periods and open/closed/locked state.
- `JournalEntry`: journal header with source, date, status, company, provenance and posting identity.
- `JournalLine`: debit/credit legs linked to an account.

Useful design choices observed:

1. Account classification separates the five accounting families from more detailed subtypes.
2. Database checks on journal lines require non-negative values and exactly one positive side (debit or credit).
3. Uniqueness constraints scope account identifiers and posting/import keys by company.
4. The posting service checks that every account leg belongs to the target company.
5. `post_balanced_entry` uses `transaction.atomic()`, locks the company row to serialize posting, and uses a deterministic posting key to make retries idempotent.
6. Fiscal-period checks reject posting into a closed period.
7. The tests include cent-level balance cases and canonical posting examples.

### 4.2 Important limitations and questions

**Balance is not enforced by a database-wide invariant.** The source documentation explicitly says sibling journal lines cannot be checked by a normal row CHECK constraint and that `JournalEntry.validate_balanced()` is the application enforcement point. The central posting service calls it, and the admin formset validates its path. However, this does not protect every possible ORM, bulk-write, script, or future service path automatically.

**Posted-entry immutability is not yet demonstrated.** In the inspected `JournalEntry` model, `save()` enforces the fiscal-period guard, but no general posted-entry immutability guard was observed in the inspected model excerpt. The `JournalLine` model excerpt also does not establish a model/database-level prohibition on editing or deleting lines belonging to posted entries. Admin restrictions, if present, are not equivalent to enforcement across all write paths. This needs a focused follow-up review and adversarial tests.

**Cross-company integrity needs more verification.** The posting service rejects a leg whose account belongs to another company. The model relationship alone does not prove every direct write path is protected. Inspect `accounting/tests/test_models.py`, admin formsets, and all import/bulk paths before assigning a final security grade.

### 4.3 Accounting conclusion

Fincas provides a strong learning reference for GL concepts, fiscal periods, idempotent document posting, QBO import, and operational-to-accounting boundaries. Its application-level balance validation and not-yet-proven posted-record immutability are important gaps relative to the stronger integrity guarantees B2B should target.

## 5. Inventory and purchasing review

### 5.1 Positive findings

The inspected `inventory/models.py` includes:

- Warehouses with a company relationship.
- Warehouse stock per product variant and warehouse.
- Decimal quantity fields for on-hand, reserved, incoming and committed quantities.
- Reorder/safety-stock fields.
- Valuation rate and total value fields.
- An `available_qty` calculation: quantity less reserved and committed amounts.
- A uniqueness rule for a product variant in a warehouse.

The inspected purchasing service documents receiving through one service shared by the back office and API. It uses a transaction, checks that the receiving warehouse belongs to the purchase order's company, updates purchase-order receipt quantities, adds stock, and posts the purchase receipt through accounting.

### 5.2 Important limitation: current balance versus movement ledger

A search of the inspected repository for `StockMovement`, `InventoryMovement`, and related movement model names did not identify a dedicated append-only stock movement model.

Instead, `WarehouseStock.save()` detects a quantity change, synchronizes the product variant's aggregate stock, and emits an `inventory_adjusted` plugin signal. The plugin/webhook event carries a delta and reason field (the inspected model currently emits an empty reason).

This can support notifications and a mutable stock projection, but it is not equivalent to a durable, queryable, append-only movement ledger with source document, actor, warehouse/location, quantity, valuation, and compensating correction records.

**B2B implication:** Do not copy a mutable stock balance as the only authoritative inventory record. A stronger B2B design should record immutable stock movements and maintain balances as transactional projections/reconciliable aggregates.

### 5.3 Valuation

Fincas has valuation-related fields and accounting posting for purchases/landed costs. The inspected excerpts do not establish a complete, consistent FIFO or weighted-average cost engine across receipts, transfers, issues, returns, and adjustments. Do not claim a valuation method is production-complete until its implementation and tests are audited.

## 6. Wholesale and commerce

The README describes:

- Price lists and customer-tier quantity breaks.
- Multiple warehouses.
- Purchase orders and receiving.
- Quotes and sales orders.
- Shipment groups and drop-ship lines.
- Pick tickets, carriers, payments, tax rates and coupons.

These are relevant to B2B. The next pass should inspect the exact price-break model and calculation paths, units-of-measure conversions, minimum order quantities, pack/carton handling, customer-specific price selection, partial fulfillment, and backorders. The README feature list alone is not sufficient evidence that each workflow is complete.

## 7. Security, tenancy, and integration

### 7.1 Tenancy

The README and architecture documentation explicitly state one company per instance. Company-scoped managers and request scoping exist in the code, and company-scoping tests were found for accounting views.

This is compatible with a self-hosted deployment for one business. It is not the same as a shared multi-tenant SaaS deployment. For B2B, the correct choice depends on deployment strategy:

- Per-business isolated deployment: the Fincas approach may be a useful reference.
- Shared hosted platform: tenant isolation, tenant context, query scoping, background-job scoping, and database-level controls need a different and more demanding design.

### 7.2 API and integration

Fincas uses Django REST Framework and documents an OpenAPI schema. Its storefront obtains short-lived, least-privilege tokens, and outbound webhooks use HMAC signatures through an outbox. These are valuable patterns to inspect for optional PinMarket integration.

The README also warns that `LLMHUB_ALLOWED_BASE_URLS` must be configured in production; otherwise staff may direct LLM traffic and ERP prompt data to arbitrary hosts. This is a concrete deployment/security configuration risk to account for, not a reason by itself to reject the project.

## 8. Test and execution evidence

Tests inspected include:

- `accounting/tests/test_double_entry_balance.py`
- `accounting/tests/test_posting.py`
- `accounting/tests/test_company_scoping.py`
- `inventory/tests.py`
- `purchasing/tests/test_receiving.py`

The tests cover balance checks, canonical posting shapes, idempotent posting, company scoping, and receipt workflows.

**Execution status:** No tests were executed as part of this remote static audit. GitHub source and test files were inspected; runtime behavior, full-suite status, PostgreSQL concurrency behavior, and deployment behavior remain unverified. Do not interpret the existence of CI configuration or test files as a passing test run.

## 9. Initial scorecard

Scores are provisional research judgments based on static inspection only, not production certification.

| Area | Score / 10 | Rationale |
|---|---:|---|
| Django architecture | 8.0 | Broad modular app structure, package distribution, explicit service boundaries and API |
| Accounting | 7.0 | Real double-entry GL, period controls, idempotent posting; balance/immutability enforcement needs strengthening |
| Inventory | 5.5 | Multi-warehouse balances and receiving integration; no dedicated append-only movement ledger found |
| Wholesale workflows | 7.0 | Tier pricing, purchasing, multi-warehouse, shipment and fulfillment concepts; detailed UOM/MOQ/pack audit pending |
| Security and tenancy | 6.5 | Company scoping, least-privilege storefront token, outbox/HMAC; one-company-per-instance and write-path integrity require deeper review |
| API/integration | 8.0 | DRF, OpenAPI, API identities, storefront contract, webhooks/outbox |
| Extensibility/maintainability | 8.0 | Plugin system, installable package, docs and separated app domains |

**Overall interpretation:** strong reference project, not a drop-in B2B foundation. Scores may change after the deeper follow-up pass and runtime verification.

## 10. Follow-up work

1. Inspect every write path for journal entries and journal lines; determine whether posted entries can be changed through ORM, bulk update/delete, admin, or scripts.
2. Inspect account/company cross-tenant constraints and direct-write bypasses.
3. Map every stock-changing path (purchase receipt, shipment, return, adjustment, transfer, import, admin, ERP-assist) and identify whether each is traceable and atomic.
4. Inspect pricing, quantity breaks, UOM, packs/cartons, MOQ and customer-tier selection.
5. Inspect order lifecycle, partial shipment, returns, refunds, and inventory/accounting reconciliation.
6. Review CI configuration and latest workflow results; only then report CI status.
7. If execution is feasible, run the project's documented test suite in a controlled environment. Record exact commands, environment, commit and results.

## 11. B2B lessons — provisional

- Keep operational modules dependent on an accounting posting interface, not on accounting importing operational models.
- Make posting idempotent and transactional.
- Model fiscal periods and enforce closed-period rules on every posting route.
- Strengthen accounting integrity beyond service-level validation: posted journal entries and lines need immutable lifecycle rules with controlled reversal/void operations.
- Treat stock movements as authoritative immutable events; balances should be derived or reconciled projections.
- Design the deployment/tenant model explicitly instead of assuming a `Company` foreign key means safe multi-tenancy.
- Keep the marketplace storefront and PinMarket integration optional and API-based.

---
*This report is an initial static source-code audit. It does not assert that Fincas tests passed or that its production behavior has been independently verified.*
