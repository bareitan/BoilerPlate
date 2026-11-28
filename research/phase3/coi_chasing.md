# Managed COI Tracking and Chasing: Phase 3 Deep Dive

Date: 2026-11-28. Discovery only. [E] = evidence with URL and confidence; [I] = inference.
Search tool results were summarized by the tool; I could not open most pages directly (see Blocked hosts).

## Verdict
Viability 4/10. Demand for COI tracking is real, but the managed layer is already sold by incumbents (bcs, Vertikal/CertFocus, myCOITracking) at prices that, per vendor, are far below the Phase 1 assumption of $5-10/vendor/mo. It is reachable at $1k net only with roughly 8-15 paying accounts, which means a real outbound sales effort and ongoing human exception handling, plus unpriced error liability.

## Blocked hosts
getbcs.com, vertikalrms.com, getjones.com, www.biggerpockets.com all failed DNS resolution through WebFetch (outside allowed network domains). Their data below comes only from WebSearch snippets (secondary, vendor-written). No Reddit thread surfaced in search. No primary check of TrustLayer, myCOI, Jones price pages was possible.

## 1. Software competitors and public pricing
- [E] bcs self-service about $0.95/vendor/mo (about $11.40/yr), free tier up to 25 vendors; full-service from $17.80/vendor/yr with a $10,000 annual minimum (https://getbcs.com/pricing via search snippet). Confidence: medium (vendor page, not fetched; older blog says $21/vendor/yr).
- [E] Vertikal RMS / CertFocus guide: full-service $13-29/vendor with $10,000 minimum; self-service $6-8/vendor with $7,500 minimum; industry $3-10/insured/yr for enterprise automated platforms, $10-30 with compliance management; entry solutions $800-2,000/yr (https://vertikalrms.com/article/how-much-does-coi-tracking-software-cost-2025-pricing-guide/). Confidence: medium-low (a vendor selling the product; not fetched).
- [E] RiskPartner COI from $49/mo flat (Software Advice via Capterra search result, https://www.capterra.com/p/10016404/RiskPartner-COI/); CertCove from $99/mo, Subdoc $14-38.50/mo, CertFocus from $6/mo, Billy about $3-10/vendor/yr self-service (from Phase 1, https://billyforinsurance.com/resources/best-coi-tracking-software-construction/). Confidence: medium.
- [E] TrustLayer: no public pricing (competitor claim, https://www.trustlayer.io/pages/trustlayer-vs-jones-insurance-ga and Jones blog). myCOI: G2 lists no pricing (https://www.g2.com/products/mycoi/pricing). Jones: priced per record per year, no dollar figure public (https://getjones.com/pricing/). A $25,000/yr Capterra figure for myCOI is ambiguous; do not rely on it. Confidence: medium.
- [E] myCOITracking (mycoitracking.com) markets outsourced certificate tracking ("7 things that could be costing you more than outsourcing"), confirming a human-managed service category exists. Confidence: medium.
- [I] Procore/Levelset-related tools were not priced in my results; enterprise GCs are on myCOI/TrustLayer/Jones/Procore-integrated tools and are not a target.

## 2. What outsourced COI tracking charges
- [E] Managed incumbents: about $13-30/vendor/yr (about $1.1-2.5/vendor/mo) with $7.5-10k minimums (sources above). Confidence: medium.
- [E] VA labor: The Hour offers insurance back-office / COI monitoring VAs from $5.99/hr (https://www.thehour.co/post/automate-certificate-of-insurance-tracking-with-a-remote-team). Generic VA retainers: $140/mo for 10 hrs (MyTasker), $600/mo for up to 10 hrs (Contra listing). Confidence: medium-low.
- [E] In-house wage benchmark: BLS insurance claims/policy processing clerks median about $48,450/yr, about $23/hr (https://www.bls.gov/ooh/office-and-administrative-support/financial-clerks.htm). Confidence: high for the figure; it is a proxy for the role, not a property manager's actual COI clerk.
- [I] Key implication: a human VA doing COI chasing costs a customer about $6-25/hr. A 50-vendor account needs perhaps 3-6 hrs/mo (my estimate), so the customer's alternative costs about $20-150/mo. Our price ceiling is therefore about $100-300/mo for a 50-100 vendor account. Phase 1's $5-10/vendor/mo ($250-500/mo for 50 vendors) is probably above what the market pays.

## 3. Complaints and pain evidence
- [E] BiggerPockets thread "How are you tracking vendor insurance (COI) expirations?" and another on "keep COI tracking simple across every vendor and handyman" (https://www.biggerpockets.com/posts/7328789, https://www.biggerpockets.com/posts/7281241): small landlords track by hand; "no COI, no access" rule. Not fetched; title-level evidence only. Confidence: low-medium.
- [E] Vendor blogs and DEV posts describe expired-COI losses and spreadsheet false confidence (e.g., https://dev.to/robertatkinson3570/your-coi-spreadsheet-is-giving-you-false-confidence-3mha). Claims such as "15-20% of files expired" are unverified. Confidence: low (marketing).
- [E] Insurance-industry sources stress a certificate is not coverage; endorsements bind it, and the description-of-operations box is where errors hide (https://www.insurancejournal.com/magazines/mag-features/2025/09/08/838019.htm, https://www.getbcs.com/blog/how-to-read-a-certificate-of-insurance-a-field-by-field-guide). Confidence: medium.
- Not found: Reddit threads, trade-group complaints, any independent data on how often vendors ignore chasing. Evidence of willingness to pay for managed service from small buyers is absent.

## 4. Buyer and reachable market
- [E] Property management: about 300,000-340,000 US firms (IBISWorld, https://www.ibisworld.com/industry-statistics/number-of-businesses/property-management-united-states/); highly fragmented, mostly very small. Confidence: medium.
- [I] The buyer is a small PM firm (20-500 doors), small/mid GC, HOA/condo manager, or venue operator with 20-150 vendors. Decision maker is the owner/ops manager. Most such firms have under 25 vendors (the bcs free tier covers them) and will not pay, or do it with a spreadsheet. Realistic reachable pool of firms with 30+ vendors, a pain, and a budget: perhaps a few percent of the total, thousands, enough for a handful of customers but demanding outbound.
- [I] Larger customers already have software or an incumbent managed service and want a $10k+ contract with SOC/security paperwork that a one-person AI business cannot supply.

## 5. Legal and liability exposure
- [E] Courts reportedly hold brokers not liable to certificate holders in New York; elsewhere an issuing agent may assume accuracy liability (conflicting sources; https://www.insurancejournal.com/magazines/mag-features/2021/05/03/611997.htm). No source I found addresses a third-party tracker's own liability. Confidence: low.
- [I] If we mark a vendor "compliant" and the policy lacks the endorsement, the customer could blame us after an uninsured loss. Damages could dwarf $200/mo fees. Mitigations: contract that we only compare documents to the customer's written checklist, no coverage opinion, limit liability to 1-3 months of fees, buy tech E&O (cost not researched; I guess $1-3k/yr), and make a human review any failing or ambiguous COI. Possible unauthorized-practice-of-insurance concerns (advising on coverage adequacy) should be avoided by never giving advice; I did not research state rules. Vendor PII and policy docs also bring data-handling duties.

## 6. Acquiring the first 10 customers [I]
1. Free audit hook: take 15-20 of a prospect's vendors, run COIs through the pipeline, send a gap report (expired, missing additional insured, limits below requirement). Costs near zero per prospect.
2. Outbound to small PM firms, condo/HOA managers, specialty GCs, and event venues (list from state license boards and Google Maps); 300+ contacts across 3-4 weeks, expecting 3-5% to reply and 1-2% to pay.
3. Insurance agents/brokers as referral partners (they often chase COIs for their clients); offer a revenue share.
4. Post in BiggerPockets and local landlord groups with the free audit offer.
Expected: 10 paying customers in roughly 4-9 months, not 90 days. Founder or an agent-run outbound must handle objections ("our staff does it").

## 7. Automation vs human work [I]
- Automatable (about 70-80%): inbound email intake, OCR/extraction of ACORD 25 fields, comparison with a checklist, expiry calendars, reminder sequences and escalation, status reports.
- Human required (about 20-30% of effort, concentrated in rare time): endorsement pages (CG 20 10/20 37 etc.) and non-standard forms, vendor phone/broker calls when email is ignored, disputes, onboarding customers' requirement sets, and sign-off on any "fail" or ambiguity. Scales roughly 1-2 hours per account per month in steady state, more in onboarding.
- Email chasing needs a sending domain with good deliverability and customer authorization to chase in their name.

## 8. Scenario model (assumptions explicit) [I]
Assumptions: price is a flat monthly fee per account (about $3-4/vendor/mo, above bcs managed but below a VA); fixed costs $300/mo (tech E&O at about $150, tools/inbox/OCR, domain, payment fees; my estimates); variable cost 10% of revenue (LLM/OCR plus occasional contractor review); founder time not paid.
Break-even formula: customers = (1,000 + 300) / (0.9 x price).
- Conservative: 6 accounts at $120/mo (30-40 vendors), month 9. Revenue $720; net = 720 - 72 - 300 = about $350.
- Realistic: 9 accounts at $175/mo (about 50 vendors), month 9. Revenue $1,575; net = 1,575 - 158 - 300 = about $1,120. Break-even: 9 accounts at $175.
- Optimistic: 20 accounts at $250/mo (about 70 vendors), month 12. Revenue $5,000; net = 5,000 - 500 - 350 = about $4,150.
Break-even by price: $100 needs 15 accounts, $175 needs 9, $300 needs 5.
Sensitivity: if churn is 4%/month, replacing 1 account per 25; if one E&O claim or a lost deductible occurs, the month's net can go negative.

## 9. Failure reasons
1. Price compression: managed incumbents at about $1.5/vendor/mo; software at $0.95/vendor/mo; free tier under 25 vendors.
2. Small buyers see it as an admin chore, not budgeted; sales cycles are long relative to $150/mo tickets.
3. Liability asymmetry: tiny fee vs large uninsured-loss exposure.
4. Vendors (subs) ignore emails; real chasing needs calls, so human cost climbs.
5. Incumbents with $10k minimums leave the micro-segment unattended, which is the opportunity but also a signal of poor unit economics for them.
6. Trust: a stranger AI service handling policy documents.

## 10. Bottom line
Not a clear no, but the needed accounts (about 9 at $175) are plausible only through outbound sales and with a legal wrapper. Compared with the Phase 2 pick, a pre-sale test is cheap: send free audits to 40 prospects, ask for paid commitment at $149/mo; pass if fewer than 3 prepay within 3 weeks.
