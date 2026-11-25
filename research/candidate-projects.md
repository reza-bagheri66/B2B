# Candidate Project Verification

**Research date:** 2026-11-25  
**Purpose:** Establish exact repository identities before source-code audits.

Names previously mentioned are treated as leads, not verified facts. A candidate is only approved for architecture research when the repository identity is sufficiently clear. Per DEC-002, this phase is static source/document inspection only; candidate test suites are not executed.

## Verified or provisionally identified candidates

| Candidate | Repository | Verification result | License | Initial classification |
|---|---|---|---|---|
| Fincas | [Logos-Flux/fincas](https://github.com/Logos-Flux/fincas) | Confirmed. Django ERP + Qwik storefront; README states Beta and one company per instance. | MIT | Primary accounting/ERP audit |
| DepotLedger | [Temples-Dev/depotledger](https://github.com/Temples-Dev/depotledger) | Confirmed by repository metadata and source tree. Django/DRF + React; inventory/fulfilment focus. | MIT | Inventory architecture and implementation audit |
| Django-ERP | [zhuinfo/Django-ERP](https://github.com/zhuinfo/Django-ERP) | Confirmed. Legacy Django ERP; README documents Python 2.7-era setup. | No license detected in repository metadata | Historical/reference-only pending compatibility and license review |
| POS | [Roko2021/POS](https://github.com/Roko2021/POS) | Exact repository exists, but repository size is only 2 KB and no license is declared. | None detected | Low-priority prototype inspection |
| Spree Commerce | [spree/spree](https://github.com/spree/spree) | Confirmed. Large Ruby commerce platform, not Django. | BSD-3-Clause | B2B commerce workflow reference only |

### Django Ledger — arrobalytics/django-ledger

- Repository: https://github.com/arrobalytics/django-ledger
- Initial source audit: [repository-audits/django-ledger.md](repository-audits/django-ledger.md)
- Inspected commit: `3aebeef8fc74e08446dbdebe54aaa1df3f03c1b7` (2026-11-24)
- Python >=3.11; Django >=4.2; version 0.9.2.3.
- License: GPL-3.0-or-later; architectural research only until legal review approves any proposed reuse.
- Primary value: double-entry accounting engine, entity/ledger/journal/transaction hierarchy, posting/locking and financial reports.
- Not established as a complete multi-warehouse stock movement or FIFO engine.

## Unresolved candidate

### AlphaPK

The earlier name "AlphaPK" does not identify a credible matching Django accounting/inventory repository from the GitHub repository-name search performed on 2026-11-25. Search results included unrelated projects and similarly named repositories. Do not audit or cite one of them as the intended AlphaPK project without stronger evidence.

**Status:** unresolved; exclude from the confirmed queue until an exact URL or owner/repository is identified.

## Ambiguous name: Fincas

The exact repository selected for this audit is [Logos-Flux/fincas](https://github.com/Logos-Flux/fincas). Its README and metadata match the previously described Django ERP, accounting, inventory, and headless storefront features. This identification is based on the actual repository content, not just the name.

## Metadata snapshot

### Fincas — Logos-Flux/fincas

- Default branch: `main`
- Inspected commit: `05338b8824c3f483fee33d437bddff22c39a9b3c`
- Latest commit timestamp returned by GitHub: 2026-11-19T15:13:59Z
- Repository pushed timestamp: 2026-11-19T15:14:02Z
- Declared language: Python
- Declared license: MIT
- README stack: Python 3.12, Django 6.0, PostgreSQL 17
- README product status: Beta
- Deployment model: one company per instance
- Package version in `pyproject.toml`: 0.4.6

### DepotLedger — Temples-Dev/depotledger

- Initial source audit: [repository-audits/depotledger.md](repository-audits/depotledger.md)
- Implementation status at inspected commit: only `backend/apps/catalogue` exists; the planned inventory, procurement, sales and fulfillment apps are not yet present in the source tree.
- Treat architecture documents as design intent, not proof of implemented behavior.
- Default branch: `main`
- Inspected latest commit: `afbf09eca23be2ed7aa30cb491cfae0cbd356beb`
- Latest commit timestamp returned by GitHub: 2026-10-14T09:29:34Z
- Declared language: Python
- Declared license: MIT
- Stack: Django REST Framework, React/TypeScript, PostgreSQL, Redis/Celery
- Scope: inventory, warehouse, procurement, sales and fulfilment
- Explicitly out of scope in its domain document: general ledger/full accounting
- Important qualification: its architecture documents describe intended invariants; the code tree must be checked separately to determine what is implemented.

### Django-ERP — zhuinfo/Django-ERP

- Initial assessment: [repository-audits/django-erp.md](repository-audits/django-erp.md)
- Treat as historical study only; Python 2.7 / Django 1.8-era code, latest inspected commit in 2017, and no declared license.
- Default branch: `master`
- Inspected latest commit: `3e24e73b236552744288c3ae672ade37528f36c3`
- Latest commit timestamp returned by GitHub: 2017-05-02T01:38:47Z
- Repository created: 2015-07-30
- Declared language: Python
- No license declared in repository metadata
- README states the documented development environment is Python 2.7.
- Treat as legacy reference; do not consider code reuse until license and compatibility are resolved.

### Roko2021/POS

- Default branch: `main`
- Repository size reported by GitHub: 2 KB
- No language or license declared in repository metadata.
- Created and last pushed: 2026-09-24.
- Description claims ERP capabilities, but the tiny repository footprint means the claims must not be treated as implemented features.

### Spree — spree/spree

- Default branch: `main`
- Declared language: Ruby
- License: BSD-3-Clause
- Large, actively updated commerce platform.
- Not a Django ERP/accounting candidate; use only to study commerce/B2B workflows where relevant.

### Roko2021/POS — source verification update

- The recursive tree at the inspected `main` ref contains only `README.md` (2,044 bytes).
- The README claims inventory, purchase, sales, manufacturing and account-management features, but no application source code was present in the inspected tree.
- No license is declared. Treat the README as an idea list only; do not score its claimed features as implemented.

### Spree — commerce feature reference

The inspected README describes B2B features including customer groups, companies with locations and contacts, volume-tier price lists, catalogs/assortments by segment, approved-buyer storefronts, and channels with separate catalogs/pricing/order attribution. Spree is Ruby, not Django, and is not a general-ledger/accounting engine. Use it for commerce requirements only.

## Next audit order

1. Complete Fincas accounting, inventory, security and integration review.
2. Audit DepotLedger's implemented code against its detailed inventory architecture documents.
3. Inspect Django-ERP as a historical example, with no assumption that its code is suitable for modern Django.
4. Inspect Spree for selected B2B commerce workflows.
5. Inspect Roko2021/POS only if additional source content justifies the effort.
6. Keep AlphaPK out of the queue until its exact repository is identified.

## Evidence limitation

This inventory is based on GitHub repository metadata, repository trees, README/configuration files, and selected source files. It is not a claim that every candidate has been cloned, installed, or executed locally.


## Research interpretation

Do not label the verified candidates simply as weak or strong. They are heterogeneous references with different domain coverage:

- Fincas: integrated Django ERP and accounting-to-operations patterns; beta and one-company-per-instance limitations must remain visible.
- Django Ledger: specialist double-entry accounting patterns; GPL-3.0-or-later makes code reuse a separate legal decision.
- DepotLedger: inventory architecture/design reference; distinguish planned modules from the limited implementation found at the inspected commit.
- Spree: B2B commerce workflow reference only.
- zhuinfo/Django-ERP: historical reference only.
- Roko2021/POS: README-only at inspected ref, not a substantiated implementation candidate.
- AlphaPK: unresolved identity; exclude until an exact repository is supplied or verified.

The goal is to extract suitable domain patterns and combine them into an independent, coherent B2B architecture. See [DEC-002](../decisions/DEC-002-b2b-research-scope-and-method.md).
