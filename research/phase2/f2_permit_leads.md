# Finalist 2: Building-Permit Lead Feed for Contractors (Phase 2 deep dive)

Date: 2026-11-27. Discovery only. Method: web search snippets plus aggregator summaries. Two fetches (datasignalai.pages.dev, constructconnect.com) failed because the hosts are not in the session's allowed network list, and Reddit is blocked for the search tool. I therefore found NO first-hand contractor forum evidence. Labels: EVIDENCE = a source said it; INFERENCE = my reasoning; ESTIMATE = my number, untested. Confidence is given per claim.

## Verdict: 4.5/10 (hold, not kill)
Demand for permit data is real and the data is cheap, but the data is a commodity, price points are low, and I found no proof that contractors keep paying for it. Only a niche wedge plus a paid pre-sale test can raise this. Phase 1 scored it 7; deeper research lowers that for the reasons below.

## 1. Paying customer
- Roofing, solar, HVAC, pool, window and remodel contractors, plus suppliers and adjacent trades. EVIDENCE: vendors target them (https://apify.com/nerolabs/building-permit-leads, https://datasignalai.pages.dev/contractors via search snippet). Confidence medium.
- INFERENCE (important, unverified): a pulled permit usually means a contractor was already hired. So "permit leads" are weak for the trade that pulled the permit, and stronger for (a) adjacent downstream trades and suppliers, (b) owner-pulled permits, (c) competitor intelligence. A search result said small repairs often never need a permit, so roofing coverage is partial (JLC / RoofPredict snippets; RoofPredict is vendor marketing, confidence low).

## 2. Problem
Finding new projects without paying shared-lead marketplaces. EVIDENCE: shared leads criticized as recycled and contested (https://99calls.com/learn/shared-leads-vs-exclusive-leads, vendor-affiliated, confidence low-medium). A JLC article describes a remodeler paying for a permit-data subscription instead of tracking records by hand (https://www.jlconline.com/business/sales-marketing/pulled-permits-as-a-source-of-leads/, confidence medium, single anecdote, undated in snippet). RoofPredict claims 10-20% conversion on permit leads vs 5-10% on lists; this is an unverified vendor claim and I treat it as unreliable.

## 3. How it is solved today
Shared-lead marketplaces (Fixr example $120 per shared lead; call leads $100-$900 per vendor blogs, e.g. https://activeprospect.com/blog/roofing-leads-cost/), door knocking, canvassing, manual city portal lookups, and permit-data vendors. Confidence medium (vendor sources).

## 4. What they pay (EVIDENCE, all vendor-stated, not revenue)
- DataSignal AI: $99 (50 leads) / $249 (150) / $499 (300), month-to-month, non-exclusive, Florida roof permits. https://datasignalai.pages.dev/contractors (search snippet). Confidence medium.
- WhoPulledPermit NYC: $299 / $599 / $999 per month (https://www.capterra.com/p/10040001/WhoPulledPermit-NYC/ snippet). Confidence medium.
- Shovels from $599/mo and PermitStack $399/mo (both as stated by competitor comparison page https://www.zabalist.com/developers/pricing; confidence low, they are developer APIs not contractor products).
- Construction Monitor and ConstructConnect: public prices not confirmed (Construction Monitor says contact sales, https://shop.constructionmonitor.com/). The Phase 1 claim "ConstructConnect from $199/mo per market" came from a page I could not re-fetch.
- Commodity floor: Apify scrapers sell permits at $3-$50 per 1,000 records (https://apify.com/lowlanddata/building-permit-monitor, https://apify.com/nerolabs/building-permit-leads). Contractors can self-serve cheaply, which caps what a thin feed can charge.
- Interest vs willingness to pay: published price lists show vendors ASK for $99-$599. I found zero evidence on how many pay, for how long. Willingness to pay is UNPROVEN.

## 5. Competitors
Enterprise: Construction Monitor, ConstructConnect, BuildZoom, Shovels (1,800+ jurisdictions, API). Small: DataSignal AI, WhoPulledPermit NYC, many Apify actors (19+ listings found), PermitStack. The space is crowded at both ends; the cheap end is near zero marginal cost.

## 6. Data: open vs scraped, legal, cost
- EVIDENCE: major cities publish permits on Socrata open-data portals with free APIs (Chicago, Austin dataset 3syk-w9eu, LA pi9x-tg5x per Apify listings; https://dev.to/salimsquared/how-to-get-building-permit-data-for-any-us-city-free-from-official-open-data-3ehc). Fields vary: LA/SF/Seattle/Austin reportedly lack contractor names; NYC lacks valuation (aggregator listings, confidence low-medium, verify on portals).
- Many counties (esp. suburban/Florida) use Accela/Tyler/OpenGov-style portals with no API, requiring scraping (INFERENCE; breakage and CAPTCHAs are the main maintenance cost).
- Legal: I found no authoritative answer on commercial reuse, scraping ToS, or solicitation limits. Florida Ch. 119 exempts some personal data (https://hcfl.gov/businesses/development-services-records/building-permitting-records-searches, snippet). Also, outreach by phone/text to homeowners triggers TCPA/DNC exposure for the CUSTOMER; selling data only is lower risk (INFERENCE). Need a lawyer check before launch. Confidence low.
- Freshness: Socrata datasets often update daily (PermitIQ listing); portals vary, lag of days to weeks possible.

## 7. Differentiation: defensible niche (hypothesis)
Option A (recommended to test): one metro on open-data or easily scraped portals, focused on NEW POOL / NEW CONSTRUCTION / SOLAR permits, sold to DOWNSTREAM trades and suppliers (landscape, fence, pavers, screen enclosures, pool service, equipment) with AI-written "who/where/value/likely next need" and a weekly digest. Why defensible: enterprise players do not serve tiny trade-specific segments; the moat is local curation, cleanliness and relevance, not data. Moat is weak; anyone can copy it. Option B: contractor-name tracking by competitor (where rivals are pulling permits). Both untested.

## 8. First 10 customers (all ESTIMATES, untested)
- Channel 1: manual-free cold email from public business license/permit contractor lists to 300-500 matching tradespeople. Cost ~$30-60 (email tool, domain). Reply ~2-5%, trial-to-paid ~15-25% => ~2-5 customers. Deliverability risk.
- Channel 2: Facebook/Reddit/trade-group posts offering free sample feed for one zip. Cost $0; low conversion ~1-3 customers; moderation risk (cannot verify Reddit posts, blocked).
- Channel 3: local SEO landing pages "[city] new pool permits list" ($0-20). Slow: 3-6 months.
- Channel 4: $50/mo Google/Facebook local ads (~$200 over 4 months), est. CAC $60-150 per paying customer. Needs trial/payment page.
- Realistic: 10 customers in 3-6 months with human-reviewed outreach. AI cannot reliably close tradespeople who want phone contact.

## 9. Price and customers needed for $1,000 net
Price test: $99 and $149/mo (single metro, trade-filtered), annual $990. Fixed costs ~$150/mo + ~3.2% + $0.30 per payment.
- At $129: (1,000+150)/(129-4.5) = 9.2 => 10 customers.
- At $99: 1,150/95 = 12.1 => 13 customers.
- At $149: ~8 customers.

## 10. Itemized monthly operating expenses (ESTIMATES)
Hosting/serverless $10-25; domain $1-2; transactional + outreach email $20-40; scraping proxies/CAPTCHA $0-40 (Socrata free); LLM scoring/summaries $15-60 (small volume, cheap models); monitoring/error alerts $0-10; accounting/legal amortized $20-40; Stripe 2.9%+$0.30 per payment. Total fixed ~$100-220 plus fees. No salary assumed.

## 11. Automation: ~75-80% (ESTIMATE)
Automatable: ingest, dedupe, scoring, delivery, billing, dunning, first-line support, outreach drafting. Human remains: scraper repairs when portals change (the top recurring chore, est. 2-5 hrs/month per ~5 portals), legal/compliance review, sales calls and trial follow-up, reviewing outreach for spam compliance, handling refunds and disputes.

## 12. Scenarios (monthly, steady-state at about month 9; assumptions stated; ESTIMATES)
| | Conservative | Realistic | Optimistic |
|---|---|---|---|
| Paying customers | 4 | 12 | 30 |
| Avg price | $99 | $129 | $159 |
| Revenue | $396 | $1,548 | $4,770 |
| Expenses (fixed+fees+ads) | $140 | $190 | $330 |
| NET profit | ~$256 | ~$1,358 | ~$4,440 |
Assumptions: Conservative = one metro, weak conversion, 10%+ monthly churn, goal not met. Realistic = niche resonates, ~8% churn, a couple of metros added. Optimistic = 3-4 metros, upsell tier, low churn. Probability weighting (my judgment): Conservative ~50%, Realistic ~35%, Optimistic ~15%. Churn assumptions are guesses; no churn data found for this product class.

## 13. Top failure reasons
1. Commodity data: Apify at $3-50 per 1,000 and free Socrata make willingness to pay low (EVIDENCE of supply, INFERENCE on pricing power).
2. Permits often signal the job is already awarded; lead freshness/"already hired" problem (found no direct complaints either way).
3. Sales to tradespeople is human-heavy; cold outreach low-yield; spam/deliverability.
4. Scraper breakage and county coverage gaps; missing contractor fields in big cities.
5. Legal/TCPA exposure and unclear commercial-use terms.
6. High churn on month-to-month plans for non-recurring lead needs.
7. Enterprise vendors (Shovels, Construction Monitor) extend downmarket.

## 14. Must test with real customers (before building anything)
- Do 10 tradespeople in ONE niche pay $49-$99 upfront for a sample 30-day feed (landing page + Stripe link)? Pre-sale target: 3 of 30 contacted.
- Which trade values it (adjacent trades vs permit-pulling trades)? Interview 10.
- Actual conversion of permit contacts to jobs, and how stale the data is at delivery.
- Retention at month 2 and 3.
- Cost/time of maintaining 3-5 portals (spike one real county portal before committing).
- Legal review of reuse and of what customers may do with homeowner info.
- Price sensitivity vs DIY Apify actors.

## 15. Sources
https://apify.com/nerolabs/building-permit-leads ; https://apify.com/lowlanddata/building-permit-monitor ; https://datasignalai.pages.dev/contractors ; https://www.capterra.com/p/10040001/WhoPulledPermit-NYC/ ; https://www.zabalist.com/developers/pricing ; https://shop.constructionmonitor.com/ ; https://activeprospect.com/blog/roofing-leads-cost/ ; https://99calls.com/learn/shared-leads-vs-exclusive-leads ; https://www.jlconline.com/business/sales-marketing/pulled-permits-as-a-source-of-leads/ ; https://dev.to/salimsquared/how-to-get-building-permit-data-for-any-us-city-free-from-official-open-data-3ehc ; https://hcfl.gov/businesses/development-services-records/building-permitting-records-searches
