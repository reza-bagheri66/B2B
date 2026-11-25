# DEC-001: B2B Product Direction and Source-Code Audit Method

- **Status:** Accepted
- **Date:** 2026-11-25
- **Repository:** `reza-bagheri66/B2B`
- **Branch:** `main`
- **Decision owners:** Product owner and architecture collaborator

## 1. Context

PinMarket needs a standalone business-management product for retailers and wholesalers. Before committing to an implementation architecture, candidate open-source projects will be inspected to learn from proven designs, identify reusable concepts, and avoid inheriting unsuitable architectural constraints.

This decision records the agreed product direction and the method for evaluating candidate codebases. It does not approve copying or incorporating any third-party source code.

## 2. Product direction

1. B2B must be usable as an **independent product**, including by a store or wholesaler that is not registered with or participating in the PinMarket marketplace.
2. The initial offering is intended to be free and useful for small and medium-sized businesses.
3. The architecture must allow a controlled evolution toward professional and enterprise capabilities without requiring a fundamental rewrite.
4. Accounting and inventory must have a reliable standalone core. PinMarket marketplace connectivity is an optional integration, not a prerequisite for operating the product.
5. The product should serve both retailers and wholesalers; wholesale workflows must therefore be evaluated as first-class requirements rather than treated as incidental extensions.
6. The strategic opportunity is to create value for businesses independently while making optional participation in the wider PinMarket ecosystem attractive.
7. Research and architecture work in this repository must not modify the separate PinMarket application repository.

## 3. Source-code audit approach

Candidate projects will be evaluated from their actual repositories and source code, not from project descriptions alone.

### 3.1 Verification before audit

For every candidate, record and verify:

- Canonical repository URL and owner.
- Repository existence, visibility, default branch, and latest inspected commit SHA.
- License and its practical implications for reuse or distribution.
- Project activity, maintenance signals, framework/runtime versions, and dependency status.
- Whether the repository is a functioning application, a prototype, an educational sample, or an abandoned project.

Previously mentioned candidate names and descriptions are leads only. They are not verified facts until checked against the repository.

### 3.2 Technical inspection areas

Inspect relevant implementation and tests for:

- **Django architecture:** app boundaries, models, services, APIs, validation, migrations, and test quality.
- **Accounting:** double-entry bookkeeping, balanced journal entries, posting lifecycle, immutable posted records, accounts receivable/payable, payments, refunds, and transaction atomicity.
- **Inventory:** stock movements, multiple warehouses and branches, reservations, transfers, available stock, stock adjustments, and valuation methods such as FIFO or weighted average.
- **Wholesale:** units of measure and conversions, packs/cartons, minimum order quantities, tier pricing, discounts, customer-specific pricing, and bulk purchasing/sales.
- **Security and tenancy:** tenant isolation, authorization boundaries, data leakage risks, audit trails, and concurrency safety.
- **Integration:** API boundaries and synchronization of products, prices, stock, customers, orders, fulfillment, returns, and cancellations with PinMarket.
- **Extensibility:** ability to add professional/enterprise capabilities without coupling the standalone core to marketplace-specific assumptions.

### 3.3 Evidence levels

Each audit must distinguish clearly between:

1. Static source-code inspection.
2. Tests inspected versus tests actually executed.
3. Scenario behavior verified by execution versus behavior inferred from code.

Never report a test as passing unless it was actually run and its result observed. Record environment limitations and unverified assumptions explicitly.

## 4. Evaluation and reporting

Each candidate receives a concise report with:

- Repository identity and inspected commit SHA.
- License and reuse assessment (with legal uncertainty flagged rather than guessed).
- Project maturity and maintenance assessment.
- Evidence-backed strengths, weaknesses, risks, and relevant implementation patterns.
- Scores from 0 to 10, with brief justification, for:
  - Django architecture
  - Accounting
  - Inventory
  - Wholesale workflows
  - Security and multi-tenancy
  - API/integration readiness
  - Extensibility and maintainability
- A separate overall recommendation: study as reference, consider selected patterns, investigate further, or reject.

Scores are comparative research aids, not proof of production readiness.

## 5. Candidate research queue

The following names were mentioned in earlier discussion and must be re-verified before audit. No repository URL, feature claim, framework version, maintenance status, or license is accepted as fact until independently checked.

1. **Fincas** — previously suggested as an accounting/ERP or commerce-related reference.
2. **AlphaPK** — previously suggested for Django/DRF purchasing, sales, returns, inventory, and FIFO workflows.
3. **DepotLedger** — previously suggested as an inventory/reservation reference.
4. **Django-ERP** (`zhuinfo/django-erp` was mentioned) — previously described as an older educational/reference project.
5. **Roko2021/POS** — previously mentioned as a small POS example.
6. **Spree Commerce** — a non-Django commerce platform; consider only as a feature/workflow reference unless a separate technical comparison is justified.

The queue may be corrected, expanded, or reduced based on repository verification. Do not fabricate replacements or treat similarly named repositories as the intended project without checking.

## 6. Research sequence

1. Verify all candidate identities, repository URLs, licenses, and basic project metadata.
2. Publish the verified candidate inventory and mark unavailable or unsuitable candidates with reasons.
3. Begin the detailed audit with **Fincas only if its identity and repository are successfully verified**; otherwise document the verification failure and select the next verified candidate.
4. Apply the same audit template and evidence standard to each candidate.
5. Produce a comparative analysis after enough candidates have been inspected.
6. Translate findings into B2B architecture decisions in this repository.

## 7. Reuse and implementation boundary

The objective is to learn from architecture, workflows, domain models, and engineering practices—not to copy an entire application.

No third-party code will be copied, adapted, or incorporated until its license and compatibility have been checked. Any proposed reuse must identify the source, license, affected components, obligations, and alternatives. When in doubt, document the design insight and implement an independent solution.

## 8. Repository and change-control rules

- This repository is the documentation and architecture workspace for the B2B product.
- Keep B2B research and decisions separate from the PM application repository.
- Record durable architecture choices as numbered decision records under `decisions/`.
- Keep candidate-specific evidence in `research/repository-audits/` and cross-project conclusions in `research/comparative-analysis.md`.
- Update the relevant documents as decisions evolve; do not silently overwrite a prior decision's history.
- Do not claim local execution, test results, or repository changes that have not actually occurred.

## 9. Initial documentation layout

The following is the intended starting structure; files should be added as their content becomes useful:

```text
B2B/
├── README.md
├── decisions/
│   └── DEC-001-b2b-source-code-audit.md
├── research/
│   ├── candidate-projects.md
│   ├── comparative-analysis.md
│   └── repository-audits/
└── architecture/
    ├── vision.md
    ├── accounting.md
    ├── inventory.md
    ├── wholesale.md
    ├── multi-tenancy.md
    └── pinmarket-integration.md
```

---

## Decision summary

B2B will be designed as a free-to-start, standalone accounting and inventory product for retailers and wholesalers, with a path to professional and enterprise growth and optional PinMarket integration. Candidate repositories will be verified and audited using source-level evidence, explicit test evidence, license review, and a consistent scorecard. Research artifacts and architecture decisions will be maintained in this B2B repository, independently of PM.
