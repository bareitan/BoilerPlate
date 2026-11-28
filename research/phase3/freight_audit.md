# Phase 3 Deep-Dive: Parcel/Freight Invoice Audit + Refund Recovery (contingency)

Date: 2026-11-28. Discovery only. Tags: [E] = evidence (URL, confidence), [I] = inference.
Source note: nearly every source is an audit vendor or vendor-affiliated comparison blog (marketing-grade). No independent benchmark found. Reddit threads were NOT surfaced by search (WebSearch returned none); seller-complaint evidence is limited to eBay/Shopify forums and trade press.

## Blocked hosts (WebFetch failed with DNS/allowlist error; only WebSearch snippets used)
- www.shipscience.com, ustechautomations.com, www.ups.com. If deeper reading is wanted, these must be allowed in the session network settings. All figures from these hosts below are search-snippet only (lower confidence).

## 1. Incumbents, fees, minimum shipper size
| Player | Evidence | Conf. |
|---|---|---|
| Refund Retriever | Contingency only, no monthly/setup fee/contract. Pricing page tiered by annual shipping spend: up to $250K, $500K, $1M, "contact us" above. Third-party listing (Software Advice) states 50% of refunds at entry tier, 45% next tier; a comparison blog (ustechautomations) lists 50% <=$250K, 45% <=$500K, 40% <=$1M. Capterra 4.9/5 on 57 reviews. Lowest tier is a ceiling, so no stated minimum. Integrates with BigCommerce, partners with Payability (Amazon sellers). https://www.refundretriever.com/pricing/ ; https://www.bigcommerce.com/apps/refund-retriever ; https://www.capterra.com/p/181112/Refund-Retriever/reviews/ | med (rates third-party) |
| Shipware (Audit+Pay) | Says businesses spending >$100K/yr on small parcel qualify for its audit-and-pay service free of charge (gainshare model). https://get.shipware.com/demo-audit-pay | med-low (snippet) |
| AuditShipment | Comparison lists 40% share for $500K-$1M spend, 35% for $1M+. https://www.capterra.ca/software/187424/auditshipment (listing); rate via ustechautomations | low |
| ShipScience, Sifted/SiftedAI, LateShipment, Lojistic, Cost Analysts, Shippers Advocate, EasyPost blog | Exist; contingency or software; ShipScience claims auto-dispute filing under an SOW; ShipScience claims 1.5-3% of FedEx spend. https://www.shipscience.com/fedex-audit/ | low-med (vendor claims) |
| Generic market pricing | "Typically 25-50% of recovered dollars" or plan fee; flat plan beats share when annual fee under ~$6k (illustrative); audits "pay once you ship ~1,000+ packages/mo". https://www.easypost.com/blog/parcel-audit-software/ ; https://www.fulfill.com/blog-posts/parcel-audit-guide | med-low |
| Freight (LTL) | Contingency commonly 20-50%; outsourcing typically pays above ~$3M freight spend per Phase 1 cite. https://racklify.com/encyclopedia/inbound-freight-audit-costs-savings-and-who-pays-pricing-models-and-roi/ | low-med |
| ShipPay / Auditsmith | Search returned nothing usable. Not verified. | none |

[I] Incumbents already serve the $100K-$1M band at 35-50% contingency. A 20-30% fee undercuts them, which implies either lower service quality, margin compression on a thin recovery pool, or a pure price war. It also signals the market is crowded in exactly the segment we target.

## 2. Recovery rates (as % of spend)
- 1.5-3% of annual FedEx spend (recovery plus some operational savings) - ShipScience, vendor. https://www.shipscience.com/fedex-audit/ (low-med)
- "2-5% for most ecommerce" - LateShipment, vendor; "2-7%" Refund Retriever per third-party listing (low).
- "More than 3%" via audit services - parcel-audit vendor snippets (low).
- Freight+parcel combined 3-10% (Tompkins Ventures, quoted by a vendor estimator, https://www.wearewarp.com/tools/freight-audit-savings-calculator) (low). LTL vendor claims up to 8% (AFS) and 15% spend reduction (GLT; broader than audit) (low).
- [I] Recovery rates quoted include things (rate renegotiation, operational savings, pre-audit) that a refund-only contingency bot would not capture. For refund-only claims (late-delivery guarantee, duplicates, address-correction, DIM disputes) a realistic range is ~0.5-2% of spend. This is inference, not sourced.

## 3. What small sellers do themselves / carrier rules
- UPS: guaranteed-service refund request via Billing Center/invoice "Dispute", within 15 days of scheduled delivery date; exclusions for force majeure and non-compliant parcels. https://www.ups.com/us/en/fragments/support-portal-fragments/refund-for-service-guarantee-ss (snippet, med)
- FedEx: refund request within 15 calendar days of ship date/invoice date (sources differ on start). https://support.goshippo.com/hc/en-us/articles/34847881025563-Shipping-Delays-Carrier-Provided-Money-Back-Guarantees (med). Ground Economy has no guarantee. Some negotiated contracts waive guarantee refunds (fulfill.com, low-med). Many sellers/carriers have partially suspended guarantees in past (e.g., "Time for UPS and FedEx to fully reinstate money back guarantees" https://parcelindustry.com/print-article-5932-permanent.html) (med).
- Labels purchased via platforms (Shopify Shipping FedEx, eBay, Shippo/EasyPost aggregator accounts) are governed by the platform's account; refunds processed by carrier, platform may exclude guarantees. https://community.shopify.com/t/psa-for-shopify-merchants-who-use-fedex-through-shopify-shipping/579125 (single poster, low). Shippo states eligibility is carrier's decision (med).
- Pain: small sellers lack time to track late shipments (EcommerceBytes https://www.ecommercebytes.com/tag/ups-guarantee/ ; older NBC piece) (low-med). eBay forum: sellers can't find the guarantee refund button. https://community.ebay.com/forum/shipping-57923/topic/success-story-needed-how-did-you-get-your-ups-service-guarantee-refund-for-a-late-ebay-label-473511/ (low).
- [I] DIY is feasible for sellers with their own carrier accounts (a 15-day clock is the hard constraint), so the addressable value is those who ignore it. Sellers on platform-resold rates are largely unreachable.

## 4. Third-party claim filing and data access
- FedEx: qualifying parcel shippers get invoices via EDI; third-party use requires NDA plus customer Letter of Authorization (LOA). https://fedex.com/en-us/billing-online.html ; https://www.fedex.com/content/dam/fedex/us-united-states/services/Air_Ground_X12-4060_New_Customer.pdf ; https://www.fedex.com/pr/account/fbo/ (med). FedEx publishes CSV/EDI invoice specs.
- Lojistic: third-party auditing of UPS/FedEx invoices is widely accepted practice. https://www.lojistic.com/shipping-faqs/ups-fedex-audit-questions (low-med, vendor)
- ShipScience claims auto-filing of disputes with customer authorization (vendor, low).
- NOT FOUND: UPS API/third-party invoice access terms, power-of-attorney mechanics. Inference: UPS invoice data via the customer's Billing Center CSV/PDF download or customer-run EDI; claims filed by logging into the customer's UPS/FedEx portal (credentials delegation) or per-customer authorization. Portal automation is likely against ToS and brittle; needs verification before any plan. Realistically the agent works from CSV exports/emailed invoices and a human (or the customer) submits disputes in the portal.

## 5. Economics: shippers needed for $1,000 net
Assumptions: fixed monthly cost $150 (LLM/tools/accounting/insurance, no salary). Need $1,150 gross fee/mo = $13.8K/yr. At 25% contingency, annual recoveries needed = $55.2K.
| Recovery rate | Total spend needed | At $250K avg | At $500K avg | At $1M avg |
|---|---|---|---|---|
| 1.0% | $5.5M | 22 | 11 | 5.5 |
| 1.5% | $3.7M | 15 | 7.4 | 3.7 |
| 2.0% | $2.8M | 11 | 5.5 | 2.8 |
| 3.0% | $1.8M | 7.4 | 3.7 | 1.8 |
(At 20% fee needs 25% more; at 30% about 17% fewer.) Phase 2's "3-5 clients" holds only at 2-3% recovery and ~$500K+ spend; with refund-only 1% recovery it is 11+ clients.
Client yields per year at 25%: $500K spend at 1.5% = $1,875/yr ($156/mo). So each small client is worth ~$100-300/mo to us. [I]
Reachable shipper reality: $100K-$1M spend means roughly $8K-$80K/mo carrier bills, mid-size DTC brands. Those already often have Refund Retriever-type services (35-50% fees) or use ShipStation/ShipBob features. [I]

## 6. Net profit scenarios (steady state, month ~12, clients assumed paying; includes $150/mo fixed; ignores founder time)
- Conservative: 3 clients, avg $300K, 1.0% recovery, 25% fee. Gross = 3x300K x1% x25%/12 = $188/mo; net = $38/mo. (Late-claim windows missed, churn to incumbents, small shippers.)
- Realistic: 6 clients, avg $500K, 1.5%, 25%. Gross = $938/mo; net ~ $790/mo.
- Optimistic: 8 clients, avg $750K, 2.5%, 25%. Gross = $3,125/mo; net ~ $2,975/mo.
Probability weighting [I]: Conservative 50%, Realistic 35%, Optimistic 15% -> expected net ~$370/mo at month 12. Realistic scenario requires landing 6 signed clients within ~12 months; also note recovery lags (invoice-to-credit 30-60+ days), so first cash arrives ~2 months after onboarding.

## 7. Sales cycle and finding the first 10
- [I] Sales cycle 2-8 weeks: free sample audit of one invoice export (~1 hr/prospect per Phase 2) then LOA/EDI or CSV data sharing. Data-sharing trust and a finance/ops buyer slow it. Contingency means zero buyer risk but also zero urgency.
- Channels [I]: (1) Shopify/BigCommerce merchants with $1-10M revenue found via StoreLeads/BuiltWith-type lists, cold email to ops/finance (compliant email); (2) Shopify/eCommerceFuel/Reddit r/ecommerce, r/shopify communities (value-first posts); (3) 3PL/fulfillment partners referral for rev share; (4) Amazon FBM sellers (but often marketplace-rate labels, low eligibility); (5) LinkedIn outreach to ops managers; (6) manufacturers/distributors with LTL billing. Realistic yield from cold outreach 1-3% of contacts reaching a signed deal [I]; 10 clients need ~400-800 touches.

## 8. Automation split
- Automatable ~60-70% [I]: invoice CSV/EDI ingestion, anomaly detection (late delivery vs. guaranteed date via tracking, duplicates, DIM/address correction, residential surcharge), claim packet drafting, outreach, reporting.
- Human remaining ~30-40% [I]: carrier-portal dispute submission (if credential delegation is disallowed or CAPTCHA/MFA), carrier pushback/appeals, LTL reclass/reweigh evidence, contract/LOA onboarding, negotiating the first clients, accounting for commissions, legal (LOA, data handling). Estimated 5-10 hr/week at 6 clients.

## 9. Failure reasons
1. Crowded: incumbents (Refund Retriever 4.9/5, Shipware free audit+pay, ShipScience, Sifted, Lojistic) already cover $100K-$1M at 35-50%.
2. Small recovery pool per client; 15-day claim windows missed means leakage; contract waivers and platform-label exclusions reduce eligible refunds.
3. Carrier access: no found UPS API for third-party; portal automation likely violates ToS/MFA; FedEx requires NDA/LOA/EDI relationships.
4. Trust/data sharing sales friction; clients can DIY or leave after learning how, termination without paying tail.
5. Contingency cash timing and clawbacks (carriers can reverse credits).
6. Needs real customer wins; no demand evidence of a stranger paying us (consistent with Phase 2 note).

## 10. Viability: 4/10
Fits "contingency, no buyer risk" and low fixed cost, but evidence says the pool is thin and well served. Reaching $1,000 net needs ~6+ mid-size clients at 1.5-2.5% recovery, which is only the realistic-to-optimistic case. Validate cheaply first: free analysis of 5 prospects' invoice exports (Phase 2 gate: 2 signed contingency agreements with >= $1K estimated annual recovery each).
