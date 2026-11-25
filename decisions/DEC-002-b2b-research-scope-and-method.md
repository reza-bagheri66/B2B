# DEC-002: B2B Research Scope and Architecture-Pattern Method

- **Status:** Accepted
- **Date:** 2026-11-25
- **Repository:** `reza-bagheri66/B2B`
- **Branch:** `main`
- **Supersedes:** No prior decision; clarifies the research execution method in DEC-001.

## 1. Decisions

1. **B2B is the only active project repository for this work.** The separate PM repository is outside scope. Do not inspect, modify, or use PM as a work target during B2B research unless the product owner explicitly changes this boundary.
2. **The objective is architecture research, not software adoption or operational certification.** Study source code and architecture documents to identify strong domain models, boundaries, invariants, workflows, security patterns, and trade-offs.
3. **Do not execute candidate test suites.** Runtime installation, test execution, benchmarking, deployment verification, and penetration testing are not part of this research phase. Source tests may be read as evidence of intended contracts, but must be labelled as inspected—not executed.
4. **Distinguish implementation from design intent.** For every finding, identify whether it is implemented in source, described only in documentation, or inferred as a proposed pattern.
5. **Do not rank heterogeneous projects as if they were interchangeable products.** Classify each candidate by the domain it can inform: accounting, inventory/warehouse, ERP integration, wholesale commerce, or historical reference.
6. **Prefer extracting architecture patterns over copying code.** No third-party source code or dependency is to be adopted as part of this research decision. License compatibility must be assessed separately before any future reuse proposal.
7. **Build an independent B2B architecture.** The final architecture must be coherent as one product, even when lessons are drawn from multiple specialist projects.

## 2. How candidate quality will be described

Avoid a single label such as “good” or “weak” without a stated purpose. Each project must be assessed separately on:

- Domain relevance to B2B requirements.
- Architectural quality of the specific subsystem being studied.
- Implementation maturity versus documented roadmap.
- Clarity of domain boundaries and invariants.
- Security and data-integrity design.
- Maintainability and extensibility.
- License constraints, independently of technical merit.

A project may be weak as a complete product but valuable as a reference for one specific subsystem. A mature accounting engine may still be unsuitable as the B2B foundation because it does not solve warehouse management or wholesale commerce.

## 3. Candidate research categories

- **Accounting engine:** journal lifecycle, double-entry integrity, subledgers, close, reconciliation and financial reporting.
- **Inventory/warehouse engine:** stock ledger, reservations, availability, valuation, transfers, receiving, picking, dispatch and returns.
- **Integrated ERP:** the boundaries and posting contracts connecting operations to accounting.
- **Wholesale commerce:** customer organizations, buyer roles, contract pricing, price tiers, catalogs, MOQ, order channels and approval flows.
- **Historical/reference-only:** useful domain vocabulary or historical lessons, but not a modern implementation base.

## 4. Evidence rules without test execution

For each finding, record one of these evidence labels:

- **Implemented — static source evidence:** relevant implementation was found in the inspected code.
- **Documented — design intent:** the concept appears in architecture/requirements documents but is not demonstrated by inspected implementation.
- **Inferred — architecture recommendation:** a proposed lesson for B2B derived from analysis; not a claim about the candidate.
- **Not established:** evidence was not found in the inspected material.

Do not claim that tests pass, runtime behavior is verified, or concurrency/security guarantees have been proven by execution.

## 5. Next research direction

1. Continue deeper static architecture inspection of Fincas and Django Ledger for accounting and ERP integration patterns.
2. Study DepotLedger's inventory design documents as a source of candidate invariants, while keeping its unimplemented modules clearly marked.
3. Identify additional maintained, clearly licensed projects specialized in inventory/warehouse and wholesale commerce.
4. Produce domain-specific pattern catalogs before drafting B2B's target architecture.
5. Record architecture decisions only after comparing alternatives and identifying trade-offs.

---

## Decision summary

The B2B research is architecture-pattern extraction only. Work stays exclusively in the B2B repository. Candidate tests will not be run. Heterogeneous projects will be assessed by domain-specific research value, implementation evidence, and architectural trade-offs—not by a simplistic overall “good/weak” label.
