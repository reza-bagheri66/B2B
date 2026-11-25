# DepotLedger — Source-Code Audit

**Audit status:** Initial implementation-vs-architecture audit completed; runtime verification pending  
**Research date:** 2026-11-25  
**Repository:** https://github.com/Temples-Dev/depotledger  
**Inspected ref:** `main`  
**Inspected commit:** `afbf09eca23be2ed7aa30cb491cfae0cbd356beb`

## 1. Executive summary

DepotLedger is a Django REST Framework + React/TypeScript project aimed at wholesale distributors with multiple warehouses. Its architecture and domain documents are unusually explicit about inventory correctness: immutable stock movements, balance projections, reservations, backorders, expiry, partial fulfillment, dispatch commit points, transfers, idempotency, and transaction boundaries.

However, the inspected source tree shows a substantial implementation gap. Under `backend/apps/`, the only business app currently present is `catalogue`. The code tree does not contain the planned inventory, procurement, sales, fulfillment, or transfer apps described in the architecture documents. The database design document itself states that it is a logical design, not a final migration specification.

**Initial recommendation:** Keep DepotLedger as a high-value inventory-domain design reference and a project to revisit as implementation progresses. Do not treat its architecture documents as evidence that its inventory ledger, reservations, concurrency controls, or fulfillment workflows are already implemented.

## 2. Identity and metadata

- Repository: `Temples-Dev/depotledger`
- Default branch: `main`
- Inspected commit: `afbf09eca23be2ed7aa30cb491cfae0cbd356beb`
- Latest commit timestamp returned by GitHub: 2026-10-14
- License: MIT
- Backend: Django + Django REST Framework
- Frontend: React + TypeScript + Vite
- Database target: PostgreSQL
- Background processing: Celery + Redis
- Backend package requires Python `>=3.13`
- README recommends Docker Compose for the full stack.

## 3. Architecture documents: strong design intent

The repository contains detailed documents for:

- Architecture overview
- Domain model
- Database design
- Inventory lifecycle
- Security and permissions
- API specification
- Implementation roadmap

The domain model explicitly separates inventory ownership from other business domains. Inventory alone is intended to commit physical stock changes. Other modules should request stock operations through inventory application services.

The documented inventory model uses:
- Immutable stock movement ledger.
- Current stock balance as a projection.
- Availability derived from on-hand minus reserved quantity.
- Separate backorder demand and in-transit quantity.
- Compensating movements rather than editing posted movement history.
- Atomic business records, balance updates, movement records and audit/outbox events.
- Idempotency for retryable operations.
- Explicit state transitions for orders, reservations, purchase orders, shipments and transfers.

The lifecycle document is especially useful because it defines concrete examples for partial fulfillment, reservation expiry, dispatch, transfer, returns, and stock adjustments.

These are design requirements and architectural intent. They must not be reported as implemented behavior until corresponding code and tests exist.

## 4. Actual implementation inspected

### 4.1 Backend app tree

The recursive Git tree for the inspected `main` ref contains only:

- `backend/apps/catalogue`

No separate `inventory`, `procurement`, `sales`, `fulfillment`, or `transfers` app was present in the inspected tree.

The catalogue app currently contains models for:
- Product categories
- Products
- Product barcodes
- Warehouses
- Storage locations
- Customers
- Suppliers

The models use UUID identifiers and decimal sales price fields. Product SKU and barcode uniqueness are represented in the schema. Warehouse locations have a uniqueness constraint scoped to their warehouse.

### 4.2 Implementation gap

The repository's architecture documents describe a much broader application than the current source tree implements. The implementation roadmap itself lists inventory core, reservations/backorders, procurement/receiving, sales orders, fulfillment/dispatch, transfers/returns/adjustments, and deployment hardening as successive milestones.

This is not necessarily a design failure; it is an early-stage project whose documents are ahead of its code. It does mean source-level capability scores must remain low or marked not yet implemented for those modules.

## 5. Security and tenancy findings

The architecture security document specifies deny-by-default authorization, least privilege, separation of duties, warehouse-scoped access, backend enforcement, and traceability.

The implemented shared permission class inspected (`backend/common/permissions.py`) only checks that a user is authenticated and active.

The inspected catalogue viewsets apply this permission class. The corresponding queryset methods filter by query parameters such as active state and category, but the inspected implementation does not show tenant or warehouse-level scoping.

The inspected `Warehouse` model has no company/organization foreign key. The architecture documents explicitly describe version one as a single-company deployment and warn that an organization record alone would not make the application safe for multi-tenant operation.

**Conclusion:** The current implementation is a single-company foundation with minimal permission checks. The detailed role/warehouse authorization architecture is not yet demonstrated by the code inspected.

## 6. Database and correctness posture

The database design document calls itself a logical design and says field types, Django models, and constraints still need validation during implementation.

Positive design intentions include UUID keys, Decimal/Numeric for money and fractional quantities, deliberate foreign-key deletion policies, database constraints for row-level invariants, and transactional domain services plus locking/tests for cross-row invariants.

These are good principles for B2B. At the inspected commit, however, the inventory transaction boundaries and movement constraints cannot be verified in code because the inventory application is not present.

## 7. Tests and execution evidence

Tests inspected include:
- Catalogue product tests
- Catalogue warehouse/location tests
- Shared permission tests
- API error envelope and health tests
- Production settings tests
- Frontend component tests

The shared permission tests cover anonymous, inactive, and active users. They do not establish role-based or warehouse-scoped authorization.

**Execution status:** No tests were executed in this remote static audit. Test files and CI configuration were inspected, but no passing test result is claimed.

## 8. Initial scorecard

Scores reflect implemented source code at the inspected commit, not the quality of the architecture documents. Scores are provisional.

| Area | Score / 10 | Rationale |
|---|---:|---|
| Django architecture | 5.0 | Django/DRF foundation and catalogue app exist; domain modules are not yet implemented |
| Accounting | 0.5 | Full general ledger explicitly out of scope for v1; no accounting app present |
| Inventory | 2.5 | Catalogue contains warehouse/location master data; planned stock ledger and inventory workflows are not present in code |
| Wholesale workflows | 2.0 | Wholesale/distribution is the target domain, but procurement, orders, reservations and fulfillment code is not present in the inspected tree |
| Security and multi-tenancy | 2.0 | Architecture is detailed, but current permission class is active-user-only and no tenant/warehouse scoping was found in inspected catalogue views |
| API/integration | 4.0 | DRF catalogue API and API specification exist; broader integrations and idempotent business operations remain planned |
| Extensibility/maintainability | 5.0 | Modular-monolith direction and detailed docs are promising; implementation is still very early |

**Overall interpretation:** architecture reference, not a usable implementation reference for the core workflows yet.

## 9. B2B lessons — provisional

1. Keep stock ownership inside a dedicated inventory domain; sales and purchasing should request operations rather than editing stock balances directly.
2. Treat immutable stock movements as the audit source of truth and balances as projections.
3. Model reserved, available, backordered, damaged/quarantined, and in-transit quantities separately.
4. Define the exact dispatch event that decreases physical stock.
5. Make reservation expiry and all retryable inventory operations safe under repeated and concurrent execution.
6. Document the distinction between single-company deployment and real shared multi-tenant isolation.
7. Keep architecture claims and implementation evidence separate in every project audit.

## 10. Follow-up

Revisit DepotLedger after its roadmap adds the inventory core and reservation workflows. At that point inspect:
- Inventory models and application services.
- Movement append-only enforcement.
- Row locks and concurrency tests.
- Receipt/dispatch/transfer atomicity.
- Tenant and warehouse authorization.
- Reconciliation and audit/outbox behavior.

---
*This is an initial static audit. It does not claim the planned inventory workflows exist in code or that tests have passed.*
