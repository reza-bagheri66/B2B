# B2B Domain Glossary

**Status:** Initial vocabulary — definitions will be refined with workflows  
**Last updated:** 2026-11-25

| Term | Working definition | Boundary note |
|---|---|---|
| Wholesaler | Business selling goods in commercial quantities to business buyers | B2B tenant/business context; deployment model remains open |
| Buyer organization | Retail store or other business purchasing from wholesaler | May contain multiple users and purchasing locations |
| Buyer contact | Person acting for a buyer organization | Not necessarily the account owner |
| Assortment | Products a particular buyer/channel is allowed to see or purchase | Commercial visibility, not stock availability |
| SKU | Sellable product variant identifier | Canonical identity authority is open |
| Unit of measure (UOM) | Quantity unit used to price/order a product | Conversion authority and pack hierarchy require contract |
| Pack/case | Commercial packaging quantity such as a case of 12 | Must not be confused with warehouse handling unit |
| MOQ | Minimum order quantity for a product/order context | Commercial rule |
| Order multiple | Allowed quantity increment, e.g. multiples of 6 | Commercial validation rule |
| Price list | Set of prices applicable under defined conditions | Effective dates and precedence must be explicit |
| Contract price | Negotiated price/term for a customer or agreement | Accepted terms are snapshotted on order |
| Quantity break | Price/discount threshold based on purchased quantity | Must define line-level vs aggregate basis |
| Promotion | Rule granting a commercial benefit under conditions | Not every promotion is a permanent price |
| Coupon | Redeemable code referencing an offer/campaign | Must define usage and eligibility limits |
| Bundle | Commercial offer containing multiple products | Physical assembly/stock consumption belongs to warehouse |
| Fixed bundle | Bundle with predetermined contents | Composition version must be preserved |
| Configurable bundle | Buyer selects components within allowed rules | Validation must be server-side |
| Quote | Time-bounded commercial proposal awaiting acceptance | Not yet an accepted order |
| Sales order | Buyer's accepted commercial commitment | Does not prove stock dispatch or accounting invoice |
| Order amendment | Authorized change to an accepted order | Must preserve history and coordinate external effects |
| Reservation | Warehouse authority's temporary/committed allocation of stock | B2B stores reference/status, not stock ledger |
| Fulfillment | Process of preparing and sending goods | Physical execution belongs to warehouse/logistics authority |
| Shipment | Consignment or delivery movement reference | Not equal to dispatch or proof of delivery |
| Return request | Customer's request to return goods | Physical receipt and credit posting are external |
| Rebate | Retrospective commercial benefit based on agreed performance | Accounting treatment must be decided with accounting product |
| Channel | Route through which buyer interacts or order arrives | Direct B2B and PinMarket are distinct channels |
| External ID | Identifier assigned by another product/system | Must be mapped to stable internal identity |
| Commercial snapshot | Immutable record of accepted prices, quantities and terms | Protects historical agreement from later master-data changes |

## Vocabulary rules

- Avoid using “invoice”, “order”, “payment”, “dispatch” and “delivery” interchangeably.
- Distinguish commercial package from physical kit.
- Distinguish product assortment from inventory availability.
- Use “buyer organization” for the business account and “buyer contact/user” for people acting for it.
- When a term has legal/accounting meaning, validate it for the target jurisdiction before implementation.
