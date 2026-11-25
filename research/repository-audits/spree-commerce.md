# Spree Commerce — B2B Feature Reference Scan

**Review type:** README/product-scope scan; not a source-code audit  
**Research date:** 2026-11-25  
**Repository:** https://github.com/spree/spree  
**Inspected ref:** `main`  
**License:** BSD-3-Clause  
**Technology:** Ruby / Rails ecosystem, not Django

## 1. Why it is included

Spree is a large headless commerce platform. It is not a Django ERP or accounting engine, so it is not a candidate implementation foundation for B2B. It is included to study commerce requirements and B2B buyer workflows separately from accounting and inventory.

## 2. B2B features described by the repository README

The inspected README identifies these B2B/wholesale primitives:

- Price lists with volume tiers.
- Customer groups.
- Companies with locations and contacts.
- Tax exemptions.
- Catalogs and assortments assigned to buyer segments.
- Storefront access restricted to approved buyers.
- Channels that can have separate catalogs, pricing, payment methods and order attribution.

The README also describes marketplace features such as seller onboarding, split orders, commission engine, payout ledger and seller panel. These are relevant to marketplace commerce but should not be confused with B2B accounting or warehouse management.

## 3. B2B requirements to evaluate for PinMarket

Use these ideas as a checklist, not as an automatic design decision:

1. Customer organizations and multiple purchasing contacts.
2. Buyer approval and account activation workflow.
3. Customer groups and contract-specific price lists.
4. Volume/tier pricing and minimum order quantity.
5. Catalog visibility and assortment rules by buyer segment.
6. Separate channels for web, mobile, POS, marketplace and direct sales.
7. Tax status/exemption and company-level billing/shipping locations.
8. Order attribution by channel and buyer organization.

For each capability, B2B must decide its own domain model, permissions, lifecycle and integration contract.

## 4. Limitations and disposition

- Spree is Ruby-based, not Django.
- The inspected README does not establish a full double-entry accounting engine.
- The inspected README does not establish a full warehouse movement ledger, valuation engine, or multi-warehouse stock allocation model.
- This scan is based on the README only; no detailed source-code audit has been performed.

**Disposition:** B2B commerce feature reference only. Do not copy code or assume feature completeness from the README.
