# Comparative Analysis — Initial Findings

**Status:** Preliminary; based on static source/document inspection  
**Date:** 2026-11-25

## 1. Executive conclusion

The candidates do not provide one complete, ready-made foundation for PinMarket B2B.

- **Fincas** is currently the strongest implemented Django ERP/accounting reference. It has real accounting, purchasing, orders, pricing, warehouse balances, fulfillment, APIs and plugins. Its one-company-per-instance model, application-level journal balance enforcement, unproven posted-entry immutability, and lack of a clearly identified append-only inventory movement ledger are important limitations.
- **Django Ledger** is the strongest specialized accounting engine inspected so far. It provides entity/ledger/journal/transaction structure, debit-credit verification, posting/locking and financial statements. Its GPL-3.0-or-later license is a major code-reuse constraint, and it is not a complete warehouse engine.
- **DepotLedger** has the strongest explicit inventory lifecycle design among the candidates inspected. However, the implementation is still a small catalogue foundation; its inventory, reservation, purchasing, sales and fulfillment modules are not present in the inspected source tree. Treat it as a design reference, not as a completed inventory engine.
- **zhuinfo/Django-ERP** is a historical ERP example, but its Python 2.7 / Django 1.8-era code, old APIs and missing declared license make it unsuitable for reuse.
- **Spree** is not Django and is not an accounting/inventory ERP. Its B2B commerce concepts are useful as a separate reference.
- **Roko2021/POS** contains only a README at the inspected ref; feature claims are not supported by source implementation.
- **AlphaPK** remains unresolved because the earlier name did not identify a credible matching repository.

## 2. Side-by-side view

| Project | What exists in code | Best research value | Main limitation | Current disposition |
|---|---|---|---|---|
| Fincas | Broad Django ERP with GL, purchasing, sales, inventory balances, APIs and storefront | Accounting boundaries, document posting, pricing, APIs, plugins | Beta; one company per instance; GL integrity and stock movement audit need deeper proof | Continue deep audit |
| Django Ledger | Dedicated Django accounting package with entities, ledgers, journals, transactions, statements and inventory-linked items | Double-entry accounting and financial reporting | GPL-3.0-or-later; not a full multi-warehouse stock ledger | Accounting reference only pending license review |
| DepotLedger | Django/DRF catalogue app; React shell; extensive architecture docs | Inventory domain invariants, movement-ledger lifecycle, reservation/dispatch design | Planned core inventory and commerce apps are not implemented in inspected tree | Revisit as code matures |
| zhuinfo/Django-ERP | Legacy admin-centric ERP modules for inventory, purchase, sale, organization and workflow | Historical domain vocabulary and workflow patterns | Python 2.7 / Django 1.8 era, old code style, no declared license | Historical study only |
| Spree | Large Ruby headless commerce platform | B2B pricing, customer groups, companies/locations, catalogs, channels, approved-buyer storefronts | Not Django; commerce rather than full GL/inventory ERP | Feature reference |
| Roko2021/POS | README only | None beyond stated feature ideas | No implementation files; no license | Do not score as implemented software |
| AlphaPK | No exact matching project verified | Unknown | Repository identity unresolved | Excluded pending exact URL |

## 3. Lessons for B2B architecture

### 3.1 Accounting core

Fincas demonstrates useful patterns:
- Operational apps call a central accounting posting interface.
- Posting is atomic and idempotent.
- Fiscal-period controls are part of posting.
- Accounts and journal entries retain source/provenance fields.

B2B should strengthen these patterns:
- Journal entries and lines must be immutable after posting, except through explicit reversal/void workflows.
- Balance and cross-company invariants must not depend only on callers remembering to invoke a service.
- Subledger-to-GL reconciliation should be explicit and testable.
- Auditability must survive direct ORM, bulk update, imports, admin, background jobs and future API writers.

### 3.2 Inventory core

DepotLedger's documented design is a strong starting point:
- Append-only stock movements as the historical source of truth.
- Balances as projections.
- Separate on-hand, reserved, available, backordered and in-transit quantities.
- Explicit dispatch as the physical stock deduction point.
- Compensating movements for corrections.
- Atomicity, locking and idempotency for concurrent operations.

B2B should verify and implement these properties rather than simply copy the model names.

### 3.3 Tenancy and deployment

Both Fincas and DepotLedger currently describe a single-company deployment model. This can be compatible with a self-hosted installation per business, but it is not equivalent to shared multi-tenant SaaS.

B2B should make an explicit deployment decision:
- A standalone business installation must work without PinMarket.
- If a centrally hosted service is planned, tenant isolation must be designed and tested at every boundary, including API queries, background jobs, files, caches, reports, integrations and database access.
- A Company/Organization foreign key by itself is not proof of safe multi-tenancy.

### 3.4 Wholesale commerce

Spree's README identifies useful B2B commerce primitives to investigate:
- Customer groups and companies with locations and contacts.
- Volume-tier price lists.
- Catalogs and assortments by buyer segment.
- Approved-buyer storefront access.
- Channels for separate catalogs, prices and order attribution.

These are commerce concepts. They do not replace the accounting, inventory valuation, purchasing or warehouse lifecycle required by B2B.

## 4. Current provisional ranking by research use

1. **Django Ledger:** first choice for specialized double-entry accounting concepts; no code reuse before GPL review.
2. **Fincas:** first choice for integrated, implemented Django ERP patterns and accounting-to-operations posting.
3. **DepotLedger:** first choice for inventory-domain design documents; revisit source implementation after core milestones.
4. **Spree:** first choice for B2B commerce feature research.
5. **zhuinfo/Django-ERP:** historical vocabulary only.
6. **Roko2021/POS:** no source implementation to audit at present.
7. **AlphaPK:** unresolved.

This ranking is about research value, not a recommendation to adopt any candidate as the B2B codebase.

## 5. Evidence limitations

- All reviews recorded so far are static remote source/document inspections.
- No candidate test suite has been executed in this audit.
- No runtime, deployment, concurrency or penetration tests have been performed.
- Feature claims in READMEs are not treated as proof of complete implementation.
- Candidate scores are provisional and may change after deeper code review.

## 6. Next work

1. Complete Fincas deep audit: posted-entry immutability, all journal write paths, inventory adjustments/shipments/returns, valuation, UOM and wholesale pricing.
2. Keep DepotLedger on a revisit list and compare future code against its documented invariants.
3. Extract Spree's B2B commerce workflows into a requirements checklist, without adopting its Ruby architecture.
4. Search for additional actively maintained Django accounting and inventory projects with explicit licenses.
5. Convert the strongest verified lessons into B2B architecture decisions only after cross-project comparison.
