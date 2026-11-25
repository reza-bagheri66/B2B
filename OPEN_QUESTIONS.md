# B2B Open Questions and Decision Register

**Status:** Living register  
**Last updated:** 2026-11-25

These questions are intentionally unresolved. They must be investigated and decided explicitly rather than silently assumed in code or architecture.

## Product and deployment
1. **Deployment model:** Is B2B installed independently for each wholesaler, offered as shared multi-tenant SaaS, or required to support both?
2. **Business hierarchy:** Can one legal business own multiple wholesale brands, branches, warehouses and sales channels?
3. **User identity:** Is identity local to B2B, shared through an identity provider, or optionally federated with PinMarket?

## Product and catalog identity
4. **Product master:** Which system creates and owns canonical product, SKU, variant and barcode identities?
5. **UOM and packaging:** Where are base units, conversions, case/pack hierarchies and rounding rules mastered?
6. **Catalog ownership:** Can a wholesaler enrich an externally mastered product with its own description, media and attributes?
7. **Substitutions:** Who approves equivalent/substitute products and how are buyer permissions/preferences applied?

## Commercial rules
8. **Price precedence:** What is the exact precedence among contract price, customer price list, segment price, promotion and base price?
9. **Price basis:** Are quantity breaks based on line quantity, order quantity, category spend or total order value?
10. **Tax display:** Does B2B calculate tax, request a quote from a tax service, or display accounting-provided tax results?
11. **Discount stacking:** Which discounts may combine, and which are mutually exclusive?
12. **Rebates:** Are retrospective rebates part of B2B commercial agreements or handled entirely by accounting?
13. **Bundle semantics:** Which bundles are commercial-only, and which require warehouse kitting/assembly?
14. **Commercial currency:** Is multi-currency needed at initial release? How are exchange rates and rounding governed?

## Customer and credit
15. **Credit authority:** Does accounting own credit limits and available credit, or does B2B own commercial eligibility policy using accounting-provided balances?
16. **Payment terms:** Which system owns agreed terms, due dates, deposits and payment milestones?
17. **Buyer approval:** What business verification is required before a store can place orders?
18. **Customer hierarchy:** Can a head office negotiate terms for multiple stores while each store orders and receives independently?

## Order and fulfillment
19. **Order acceptance:** Is an order accepted before stock reservation, after reservation, or conditionally subject to availability?
20. **Partial fulfillment:** Can a buyer accept partial delivery, substitutions, backorders or split shipments?
21. **Amendments:** Which changes are allowed after reservation, picking, dispatch or invoice issuance?
22. **Cancellation race:** What happens when buyer cancellation and warehouse dispatch happen concurrently?
23. **Delivery orchestration:** Is carrier selection and delivery planning owned by B2B, warehouse, PinMarket or a logistics product?
24. **Proof of delivery:** Which system stores evidence and declares delivery complete?
25. **Returns:** Who decides commercial eligibility, physical condition/disposition and financial credit independently?

## Accounting and payment integration
26. **Invoice authority:** Does B2B create a commercial invoice request or issue a legally relevant invoice through accounting?
27. **Payment lifecycle:** How are payment intent, provider settlement, refund and accounting allocation distinguished?
28. **Failure handling:** What is shown to users when accounting is unavailable after order acceptance?
29. **Credit notes:** Which event triggers a credit-note request and how is it reconciled with returned quantities?

## PinMarket and channels
30. **Listing authority:** Does PinMarket own marketplace listing presentation, while B2B supplies commercial catalog/offer data?
31. **Price authority:** Can marketplace-specific fees or promotions change the buyer-visible price without changing the wholesaler's direct price?
32. **Order identity:** How are marketplace order IDs mapped to B2B commercial orders?
33. **Payments and commissions:** Which system calculates marketplace fees, settles funds and records commission?
34. **Channel conflict:** What happens if a product/price/offer is changed in B2B while a marketplace order is being placed?

## Governance
35. **Audit retention:** Which commercial events must be retained, for how long, and who may view them?
36. **Approval matrix:** Which price overrides, discounts, customer credit exceptions and order changes require approval?
37. **Localization/legal:** Which jurisdictions, tax rules, invoice rules, languages and currencies are in the initial market scope?

## Decision log
- 2026-11-25: Initial questions extracted from DEC-003 and the first architecture charter.
- When a question is decided, move its resolution to a numbered DEC record and keep a short pointer here rather than deleting its history.
