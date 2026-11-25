# Django Ledger — Source-Code Audit

**Audit status:** Initial static source audit completed; runtime verification pending  
**Research date:** 2026-11-25  
**Repository:** https://github.com/arrobalytics/django-ledger  
**Inspected ref:** `master`  
**Inspected commit:** `3aebeef8fc74e08446dbdebe54aaa1df3f03c1b7`

## 1. Executive summary

Django Ledger is a substantial, actively maintained Django accounting engine focused on double-entry bookkeeping and financial reporting. It has a clear Entity → Ledger → Journal Entry → Transaction hierarchy, chart-of-accounts support, invoices, bills, purchase orders, customers/vendors, units of measure, closing entries, and financial statements.

Its accounting lifecycle is more developed than a generic ERP sample: journal entries are verified for balance, can be posted, and posted entries are treated as locked. It also provides explicit entity/user scoping through queryset APIs.

The project includes inventory-related item records and received quantity/value totals, with an average-cost calculation. However, the inspected source does not establish a full multi-warehouse stock movement ledger or FIFO engine. It should be evaluated as a financial engine and possible accounting-domain reference, not as a complete wholesale inventory platform.

**Major constraint:** The project is licensed GPL-3.0-or-later. This is a strong copyleft license. Do not incorporate or adapt its code into a distributed B2B product without a deliberate legal/license compatibility review. Studying its design and independently implementing similar domain ideas is a separate matter, but the boundary should be handled carefully.

## 2. Identity, activity, stack, and license

- Repository: `arrobalytics/django-ledger`
- Default branch: `master`
- Inspected commit: `3aebeef8fc74e08446dbdebe54aaa1df3f03c1b7`
- Latest commit timestamp returned by GitHub: 2026-11-24
- Package version in `pyproject.toml`: `0.9.2.3`
- License in repository metadata and `pyproject.toml`: GPL-3.0-or-later
- Python requirement: `>=3.11`
- Django dependency: `>=4.2`; classifiers include Django 4, 5 and 6.
- The repository contains migrations, model modules, forms, views, reports, and tests for entities, fiscal periods, journal entries, transactions, inventory, invoices, bills, purchase orders and other financial workflows.

## 3. Core accounting architecture

The repository documents and implements a hierarchy:

`EntityModel → LedgerModel → JournalEntryModel → TransactionModel`

- **EntityModel** represents a company/legal entity/person operating a business. It supports parent/child entity structures and consolidated reporting use cases.
- **LedgerModel** is an accounting unit containing journal entries.
- **JournalEntryModel** groups debit/credit transactions.
- **TransactionModel** represents the debit or credit leg against an account.

This is a useful separation between a business entity, its ledgers, the journal document, and the individual accounting lines.

### 3.1 Balance verification and posting

The inspected `journal_entry.py` describes and implements a verification process that checks:
- A journal entry has transactions.
- Debit and credit totals balance.
- The chart-of-accounts roles are valid.

Posting is an explicit lifecycle action. `mark_as_posted()` can verify the entry and optionally force-lock it. The model treats a posted entry as locked; `can_edit()` and `can_delete()` consult lock/post state. Explicit unposting exists and is guarded by `can_unpost()`, so this is a controlled lifecycle rather than absolute append-only immutability.

This is a stronger accounting lifecycle reference than a model that simply stores a status string. B2B should inspect the exact unpost permissions and period guards before borrowing the design.

### 3.2 Financial reporting and close

The repository contains report modules for:
- Balance sheet
- Income statement
- Cash flow statement

It also includes fiscal-year/period behavior, closing-entry models and tests for fiscal period guards. These are relevant areas for B2B's general ledger and reporting architecture.

## 4. Multi-entity and authorization

The Entity queryset provides `for_user()` filtering to restrict entities to the administrator or managers, with an explicit opt-in for superuser access. Journal entries and transactions also expose user-scoped queryset behavior based on the owning entity's admin/manager relationships.

This is a useful pattern for business-level isolation, but it is not proof of complete application security. A deeper audit must inspect every view, manager, service, background task and direct ORM path to ensure scoping is consistently applied.

The entity hierarchy also supports related companies and consolidation concepts. B2B should distinguish:
- One business with multiple branches/locations.
- A legal group with multiple related companies.
- A SaaS platform hosting unrelated customer tenants.

These are different domain relationships and should not be collapsed into one generic Company foreign key.

## 5. Inventory, items, and units

The inspected `items.py` contains:
- `ItemModel` and item classification for products/services/expenses/inventory.
- `UnitOfMeasureModel`.
- `ItemTransactionModel` for quantities and costs associated with bills, invoices, purchase orders and estimates.
- Inventory-related account references.
- `inventory_received` and `inventory_received_value` totals.
- `get_average_cost()`, which derives average cost from received value divided by received quantity.
- Checks that prevent invoicing more inventory than the recorded received quantity.

This provides a useful accounting connection between purchase documents, item quantities, inventory accounts, sales/invoice flows and cost of goods sold.

### 5.1 Important limitations for B2B

The inspected implementation uses entity-level received quantity/value totals and an average-cost calculation. A repository search did not identify a FIFO implementation. The inspected model set also did not establish a first-class multi-warehouse/location stock movement ledger comparable to a dedicated warehouse management system.

Therefore:
- Do not treat Django Ledger as a full warehouse-management engine.
- Do not assume its average-cost approach satisfies all B2B valuation requirements.
- Do not assume it supports stock reservations, backorders, transfers in transit, bin-level picking or warehouse-scoped allocation.
- Evaluate inventory integration and accounting posting separately.

## 6. Wholesale documents

The project contains models and workflows for:
- Purchase orders
- Bills
- Invoices
- Estimates
- Customers and vendors
- Item quantities and units of measure

These are useful accounting document patterns, but they do not establish a complete wholesale order-management or multi-warehouse fulfillment system.

## 7. Tests and execution evidence

The repository contains test modules for base behavior, entity fiscal periods and guards, OFX imports, and many view workflows including journal entries, transactions, inventory, purchase orders, receipts, invoices, bills, units, customers, vendors and financial statements.

**Execution status:** No tests were executed in this remote static audit. Test presence and source code were inspected only; no passing test result is claimed.

## 8. License and reuse assessment

The repository declares GPL-3.0-or-later in `pyproject.toml` and includes the GPLv3 license text.

This is a strong copyleft license. If B2B distributes a combined or derivative work incorporating this code, GPL obligations may affect the distribution and source-availability terms. The exact treatment depends on the technical integration and legal facts; obtain qualified legal review before any incorporation.

**Current disposition:** Approved for read-only architectural research. Not approved for code copying/adaptation or dependency adoption pending legal review.

## 9. Initial scorecard

Scores reflect static inspection of the current repository and its declared purpose.

| Area | Score / 10 | Rationale |
|---|---:|---|
| Django architecture | 8.0 | Mature Django package, model hierarchy, managers/querysets, migrations and extensive workflows |
| Accounting | 9.0 | Dedicated double-entry engine, verification, posting/locking, entities, ledgers, periods and statements |
| Inventory | 5.5 | Inventory item/account integration and average-cost totals; no FIFO or full multi-warehouse movement engine established |
| Wholesale workflows | 6.0 | Purchase orders, bills, invoices, estimates, vendors/customers and units; limited warehouse/fulfillment scope |
| Security and tenancy | 7.0 | Entity-level user scoping exists; full application-wide isolation needs deeper verification |
| API/integration | 5.5 | Django app APIs/imports and OFX support exist; not a marketplace/warehouse integration platform |
| Extensibility/maintainability | 8.0 | Modular package, clear domain hierarchy, active maintenance and extensive docs/tests |

## 10. B2B lessons — provisional

1. Separate the business entity, accounting ledger, journal entry and debit/credit transaction layers.
2. Make journal verification and posting explicit lifecycle transitions.
3. Posted records should be locked; any correction should follow an explicit, authorized unpost/reversal process with audit history.
4. Keep entity/user authorization in reusable queryset and service boundaries, then test every access path.
5. Link inventory-related items to accounts and purchasing/sales documents so stock valuation and COGS can reconcile to the GL.
6. Treat inventory quantity/cost tracking as a separate domain with stronger warehouse movement and reservation semantics where required.
7. Do not choose an implementation dependency before the GPL-3.0-or-later implications are resolved.

## 11. Follow-up

1. Inspect transaction and journal-entry constraints in detail, including direct update/delete paths and unpost authorization.
2. Inspect inventory recount and receipt workflows, and how average cost changes after returns/adjustments.
3. Inspect unit-of-measure semantics and whether conversion ratios are supported or only one UOM per item.
4. Inspect all entity scoping in views, forms, APIs, imports and background tasks.
5. If runtime verification becomes available, run the project's documented tests and record exact results.
6. Keep the project in the accounting-reference category unless further review establishes broader warehouse capabilities.

---
*Initial static audit only. No tests were run. This report is not legal advice and does not approve third-party code reuse.*
