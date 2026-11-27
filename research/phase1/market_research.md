# Phase 1 Market Research: AI-run B2B services in underserved/regulated niches

Date: 2026-11-27. Method: web searches only (aggregated results; few pages opened in full). Labels: **[E]** = evidence (source URL), **[I]** = my inference. Prices are mostly vendor/marketing pages, so treat as directional. Targets: >= $1,000/mo net profit, mostly agent-run. Common risks: licensed-practice rules (CA/attorney/customs broker/HIPAA), liability for errors, and customer acquisition. Humans are needed for sign-off, sales, and legal accountability in most of these.

## 1. Managed DOT/FMCSA compliance for owner-operators and small fleets
- **Offer:** Monthly service for UCR, MCS-150, IFTA/IRP quarterly prep, driver qualification (DQ) file audits, and expiry alerts.
- **Customer:** Fleets of 1-20 trucks.
- **Pain:** Missed filings lead to fines and out-of-service orders. Owners are drivers, not admins.
- **Today / price:** [E] Full-service packages $150-400/mo (https://otrucking.com/services/compliance/). [E] J.J. Keller authority monitoring $45/DOT number/mo (https://www.JJKeller.com/shop/Product/DOT-Authority-Monitoring-Service). [E] Trucking Comply from $20/driver/mo (https://sourceforge.net/software/product/Trucking-Comply/).
- **Recurring model:** Monthly subscription per DOT number or per driver.
- **Why AI:** [I] Document intake, DQ file gap detection, deadline tracking, and filing-draft prep are structured and rule-based. A human or the owner must submit and sign, and there are portal-automation limits.
- **Price point:** $59-149/mo. Break-even is about 15-25 clients [I].
- **Score:** 6/10. **Confidence:** med.

## 2. Parcel/freight invoice audit and refund recovery for small shippers
- **Offer:** Connect carrier invoices, find duplicate charges, late-delivery refunds and wrong surcharges, file claims, and take a contingency fee.
- **Customer:** E-commerce and small manufacturers with $100k-$3M parcel/freight spend.
- **Pain:** Carrier invoices are opaque and nobody has time to claim.
- **Today / price:** [E] Contingency 15-25% of recovered savings or per-invoice fee; outsourcing typically pays off above about $3M freight spend (https://racklify.com/encyclopedia/inbound-freight-audit-costs-savings-and-who-pays-pricing-models-and-roi/). [E] Parcel audit recovery estimated at 1.5-3% of annual FedEx spend (https://www.shipscience.com/fedex-audit/).
- **Recurring model:** Contingency on a continuous monthly audit; no cost to the customer if nothing is recovered.
- **Why AI:** [I] Invoice parsing, anomaly detection, and claim-filing. Carrier portal access and automation are the weak point.
- **Price point:** [I] 20% of recoveries; at $1k net/mo, roughly $60-100k of annual parcel spend per client across several clients. Stated numbers imply small clients yield little: 2% of $500k is $10k/yr, 20% is $2k/yr per client.
- **Score:** 6/10. **Confidence:** med-low (small-shipper economics are unproven in sources).

## 3. Property tax appeal prep for one region (residential + small commercial)
- **Offer:** Pull assessments and comparables, generate an evidence packet, and file the protest or appeal.
- **Customer:** Homeowners and small commercial owners in a high-tax, appeal-friendly jurisdiction.
- **Pain:** Over-assessment; owners don't know that the process is cheap to file.
- **Today / price:** [E] Contingency typically 25-50% of first-year savings (https://www.appealdesk.com/blog/best-property-tax-appeal-services; Ownwell reported 25-35% via https://www.moneycrashers.com/ownwell-review/; O'Connor terms 50% https://www.poconnor.com/wp-content/uploads/2023/06/Our-Terms.pdf). [E] Flat-fee competitor AppealDesk exists (https://www.appealdesk.com/).
- **Recurring model:** Annual cycle, re-file each year. Revenue is seasonal.
- **Why AI:** [I] Comparable-sales analysis and packet drafting are automatable; hearings may need a human or a representative.
- **Price point:** Contingency or a $49-149 flat fee [I].
- **Score:** 5/10. **Confidence:** med. Crowded by funded players; regional focus is the differentiator [I].

## 4. Government bid/RFP discovery and first-draft response for micro-contractors
- **Offer:** Daily matched opportunities from SAM.gov and state portals, with compliance matrix and draft response.
- **Customer:** Small trades and service firms entering government work.
- **Pain:** Solicitations are long and complex; proposal writers are expensive.
- **Today / price:** [E] Marketplace gigs are low-priced; one Upwork listing has tiers of $50/$150/$300, scope unspecified (https://www.upwork.com/services/product/writing-translation-a-winning-bid-proposal-response-to-rfp-rfq-rfi-1770781203614121984). [E] Proposal software and consultants exist (https://www.govdash.com/blog/understanding-the-role-of-government-proposal-consultants). I found no reliable per-proposal benchmark.
- **Recurring model:** Monthly alert/matching subscription plus per-proposal fees.
- **Why AI:** [I] Extraction of requirements, matrix building, and drafting from the client's past-performance text are strong LLM tasks.
- **Price point:** [I] $49-99/mo plus $200-500 per draft.
- **Score:** 5/10. **Confidence:** low-med. Win-rate accountability and crowded freelance market.

## 5. Managed certificate-of-insurance (COI) compliance for small contractors and property managers
- **Offer:** We chase subs and vendors, review COIs against requirements, and flag gaps.
- **Customer:** General contractors, small property managers, event venues.
- **Pain:** Uninsured subs create liability, and manual review is tedious.
- **Today / price:** [E] Software: CertCove from $99/mo, Subdoc $14-38.50/mo, CertFocus from $6/mo (https://www.capterra.ca/software/1109350/CertCove, https://www.softwareadvice.com/product/559835-Subdoc/). [E] Billy about $3-10/vendor/yr self-service, managed costs more (https://billyforinsurance.com/resources/best-coi-tracking-software-construction/).
- **Recurring model:** Per vendor or flat per month for managed review plus chasing.
- **Why AI:** [I] Document OCR/reading, requirement comparison, and email chasing are well suited.
- **Price point:** [I] $5-10 per vendor/mo managed; about 150+ vendors for $1k.
- **Score:** 5/10. **Confidence:** med. Low price points because software is cheap; value is in the managed layer.

## 6. FSMA 204 traceability record-keeping service for small food suppliers
- **Offer:** Lot/critical-tracking-event records, supplier data collection, and 24-hour records export on request.
- **Customer:** Small food manufacturers, distributors, and packers on the Food Traceability List.
- **Pain:** Required recordkeeping with spreadsheet-level tooling.
- **Today / price:** [E] ReciPal $50/mo (https://www.recipal.com/blog/resources/best-food-traceability-software); Wherefour from $600/mo; Prelytiq $899/mo flat (https://www.capterra.com/p/10045950/Prelytiq/); iFactory blog tiers under $500 and $500-1,200/mo (https://ifactoryapp.com/industries/food-manufacturing/best-traceability-software-for-small-food-manufacturers).
- **Recurring model:** Monthly managed subscription.
- **Why AI:** [I] Document and invoice ingestion into CTE/KDE records.
- **Price point:** [I] $150-400/mo managed.
- **Score:** 5/10. **Confidence:** low-med. The compliance date is uncertain; one source cites a July 2028 date, which I did not verify against fda.gov. Do not rely on it.

## 7. AI-assisted GST reconciliation/filing prep for micro-SMEs in India
- **Offer:** Invoice/purchase-bill ingestion, ITC reconciliation, GSTR-1/3B draft, and deadline alerts; a CA signs and files.
- **Customer:** Small traders and shops, under 50 invoices/mo.
- **Pain:** Monthly deadlines, mismatch notices, ITC leakage.
- **Today / price:** [E] CA-assisted about Rs 1,000-2,500/mo for under 50 invoices (https://www.aiaccountant.com/blog/gst-return-filing-services-ahmedabad); Rs 2-3k/mo CA, Rs 800-1,500/mo managed, DIY software Rs 2-8k/yr (https://taxgarden.in/blog/gst-filing-cost-small-business-india-2026); plans from Rs 299-499 in some listings (https://www.indiafilings.com/gst-return-filing/charges).
- **Recurring model:** Monthly subscription per GSTIN.
- **Why AI:** [I] Highly structured data and rules. WhatsApp-based document intake.
- **Price point:** Rs 800-1,500/mo (about $10-18) means roughly 70-100+ clients for $1k net [I].
- **Score:** 5/10. **Confidence:** low-med. Price compression and a licensed-professional sign-off are the main risks.

## 8. CBAM reporting service for small EU importers
- **Offer:** Collect supplier emissions data, build the CBAM declaration, and track certificate obligations.
- **Customer:** Small and mid-size EU importers of steel, aluminium, fertiliser, cement.
- **Pain:** New, complex regime; verification bottleneck.
- **Today / price:** [E] Big-4 and vendors offer services without published prices (https://www.deloitte.com/nl/en/services/tax/services/eu-carbon-border-adjustment-mechanism-cbam.html). [E] First quarterly certificate price EUR 75.36/t (https://www.flexport.com/blog/2026-cbam-update-eu-commission-published-the-first-cbam-certificate-price/index.md). [E] Sources disagree on a 50-tonne exemption (https://ecustoms.sgs.com/?p=14369), which could remove the smallest customers.
- **Recurring model:** Quarterly/annual retainer.
- **Why AI:** [I] Data collection and form-filling; emissions verification still needs accredited humans.
- **Price point:** [I] Unknown; no price benchmarks found.
- **Score:** 4/10. **Confidence:** low.

## 9. Claim denial appeal letters for small medical/therapy practices
- **Offer:** Ingest denials/EOBs, draft appeals with payer-specific rules, and track outcomes; contingency fee on recovered money.
- **Customer:** Small private practices (PT, behavioral health, chiropractic).
- **Pain:** Denials go unworked.
- **Today / price:** [E] Billing outsourcers charge about 4-10% of collections, typically 5-7%; per-claim fees $3-10 (https://www.carepatron.com/blog/medical-billing-for-private-practice). [E] Another cites 5-8% for small practices (https://neolytix.com/articles/what-is-the-going-rate-for-medical-billing-services/). I found no per-appeal pricing.
- **Recurring model:** Percentage of recovered or collected amounts, monthly.
- **Why AI:** [I] Appeal letter drafting from payer policies and clinical notes.
- **Price point:** [I] 15-25% of recovered amounts.
- **Score:** 5/10. **Confidence:** low-med. HIPAA/BAA burden and PHI handling raise the barrier to agent-run operations.

## 10. Tariff classification and duty-savings review for small importers
- **Offer:** HTS classification, country-of-origin and duty-drawback/exclusion checks, and an audit-ready file for importers using brokers.
- **Customer:** Small importers and Amazon/Shopify sellers.
- **Pain:** Tariff churn and classification errors.
- **Today / price:** [E] Per-entry broker fees $150-350 for a formal entry, or $75-175 bundled with classification; $5 per extra classification (https://clearitusa.com/customs-clearance-pricing-rates/, https://racklify.com/encyclopedia/what-does-a-customs-broker-charge-typical-fees-billing-models-and-cost-drivers/). Vendor-written source; not CBP.
- **Recurring model:** Monthly plan by SKU volume.
- **Why AI:** [I] Product-description to HTS mapping is a strong LLM task, with the legal liability on the importer; a licensed broker must be used to file.
- **Price point:** [I] $79-199/mo.
- **Score:** 5/10. **Confidence:** low. Liability and an overlap with AI-classification tools.

## Cross-cutting observations (inference)
- Best fits for lean agent operation: 1 (DOT), 2 (freight audit), 5 (COI managed).
- Nearly all customer-facing prices found were for software or low-end gigs; true managed-service price anchors are scarce.
- Not researched in depth: agriculture subsidy help (no pricing found; USDA provides free help: https://www.usda.gov/node/53404) and liquor-permit expediting (only government fee schedules found, no expediter pricing). Not included in the 10.
