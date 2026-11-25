# Django-ERP (zhuinfo) — Legacy Source-Code Audit

**Audit status:** Initial static legacy assessment completed; no runtime execution  
**Research date:** 2026-11-25  
**Repository:** https://github.com/zhuinfo/Django-ERP  
**Inspected ref:** `master`  
**Inspected commit:** `3e24e73b236552744288c3ae672ade37528f36c3`

## 1. Executive summary

`zhuinfo/Django-ERP` is a real, older Django ERP repository with modules for organization, master data, workflow, inventory, purchasing, sales, and HR. It is useful as a historical example of how a traditional admin-oriented ERP grouped business modules.

It is not a suitable modern code foundation for B2B. The settings file says it was generated for Django 1.8; the README documents Python 2.7; source code uses Python-2-era syntax and APIs; the configured database is MySQL; no license is declared in the repository metadata; and the repository's latest commit in the inspected metadata dates to 2017.

**Initial recommendation:** Historical study only. Do not copy code into B2B. License uncertainty alone prevents assuming reuse is permitted; technical modernization would also be substantial.

## 2. Verified repository facts

- Repository: `zhuinfo/Django-ERP`
- Default branch: `master`
- Inspected commit: `3e24e73b236552744288c3ae672ade37528f36c3`
- Latest commit timestamp returned by GitHub: 2017-05-02
- README describes a Django ERP for sales, purchasing, inventory, organization, workflow approval, project cost aggregation, and bulk import.
- No license declared in repository metadata.
- README says the documented development environment uses Python 2.7.
- `mis/settings.py` identifies Django 1.8 and configures MySQL.
- No modern packaging metadata (`pyproject.toml` or `setup.py`) was found in the inspected root tree.

## 3. Module structure

The repository includes apps/directories such as:
- `basedata`
- `organ`
- `workflow`
- `selfhelp`
- `hr`
- `invent`
- `purchase`
- `sale`
- `syscfg`

This is useful as a historical example of a broad, admin-centric ERP decomposition.

## 4. Inventory and purchasing implementation observations

The inspected `invent/models.py` defines a current `Inventory` record with organization, warehouse, material, unit, quantity, batch, and price. It also defines an `InitialInventory` workflow that imports opening inventory from CSV and creates related items.

The inspected purchase and sales model files contain document headers, line items, invoices/payments/collections, and business-specific calculations. However, the code style is tightly coupled to Django model `save()` overrides, direct SQL updates, and legacy admin workflows.

The inspected code does not establish a modern append-only stock movement ledger with compensating movements, a robust reservation/allocation lifecycle, or explicit concurrency-safe stock services.

## 5. Technical and security concerns

The inspected `mis/settings.py`:
- Identifies Django 1.8.
- Sets `DEBUG = True`.
- Contains a hard-coded `SECRET_KEY`.
- Uses a MySQL database configuration with a sample root user/password.
- Uses `MIDDLEWARE_CLASSES` and legacy middleware APIs.
- Sets `USE_TZ = False`.

These settings are historical development defaults and must not be copied into a current application.

The inspected `common/generic.py` includes a raw SQL helper that catches broad exceptions and prints them rather than reliably propagating failures. This is a dangerous pattern for financial or inventory-critical writes because a caller may not receive a failure signal.

The source uses legacy constructs such as Python 2 exception syntax and older Django APIs. Porting this code would require a deliberate rewrite rather than a simple dependency upgrade.

## 6. License and reuse

No license was declared in the repository metadata inspected. Do not assume that public availability grants permission to copy, modify, redistribute, or incorporate the code. Treat the repository as read-only research until the rights holder supplies an applicable license or other explicit permission.

## 7. Initial scorecard

Scores reflect the inspected historical source, not a judgment of the original authors' effort.

| Area | Score / 10 | Rationale |
|---|---:|---|
| Django architecture | 2.0 | Historical Django 1.8/Python 2.7 structure; tightly coupled model/admin logic |
| Accounting | 1.0 | Purchase/sales/payment records exist, but no modern double-entry general ledger was established in inspected code |
| Inventory | 3.0 | Basic inventory, opening balances, warehouse/material/quantity concepts exist; movement ledger and modern reservation integrity not established |
| Wholesale workflows | 3.0 | Purchasing, sales, partner and material flows are useful historical references |
| Security and tenancy | 1.0 | Legacy settings and no verified modern tenant isolation or authorization boundaries |
| API/integration | 0.5 | No modern API architecture established in inspected source |
| Extensibility/maintainability | 1.5 | Legacy codebase and runtime dependencies make safe extension costly |

## 8. B2B lessons — limited

- Keep organization, warehouse, product/material, purchase and sales concepts explicit.
- Avoid hiding critical stock and money recalculation inside model `save()` methods.
- Never swallow database errors in financial or inventory workflows.
- Do not rely on mutable inventory totals as the only historical record.
- Separate the useful domain concepts from legacy implementation details.

---
*Static inspection only. No test suite was executed. This repository is a historical reference and is not approved for code reuse.*
