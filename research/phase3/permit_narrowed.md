# Phase 3: Permit feed narrowed to downstream trades/suppliers
Date 2026-11-28. Discovery only. Method: 8 WebSearch snippet calls + 2 failed fetches. EVIDENCE = a search snippet said it (URL, confidence). INFERENCE = my reasoning. No first-hand forum/Reddit evidence found (Reddit not reachable via search).
Blocked/unreachable: shop.constructionmonitor.com and www.producthunt.com (WebFetch DNS fail, not in allowed network list); earlier phase: datasignalai.pages.dev, constructconnect.com, Reddit. Many pages were seen only as search snippets, not read in full.

## Verdict: viability 4.5/10 (unchanged vs phase 2 generic 4.5; narrowed variant ~5). Demand for downstream use is plausible but still unproven; competitor already markets exactly this.

## 1. Do downstream trades buy permit leads, and at what price?
EVIDENCE
- Construction Monitor sells a dedicated "Pool Permit Intelligence" product, pitched at pool builders, electricians/plumbers, insurance agents, and pool supply/service companies; nationwide, daily refresh, API/FTP, filters by permit type/date/value/county/contractor. https://shop.constructionmonitor.com/pool-permit-data (search snippet; could not fetch; no price seen). Confidence medium. This directly validates the niche AND shows an incumbent already in it.
- Apify actors tag permits by trade incl. pool and fence_deck: Nero Labs ~$10 per 1,000 leads (7 cities); "Construction Permit Leads" $50 per 1,000. https://apify.com/nerolabs/building-permit-leads ; https://apify.com/oldbie/construction-permit-leads . Confidence medium (vendor). Commodity price floor.
- Permit Ledger (Product Hunt) sells filtered permit CSVs to inbox; "Daily Permit Leads for Contractors" also on Product Hunt. https://www.producthunt.com/products/permit-ledger/reviews (snippet only; no price/traction seen). Confidence low.
- Lead marketplaces: no per-lead fence/pool prices on Angi/HomeAdvisor/Thumbtack found; only an undated third-party "$15-100 per HomeAdvisor lead" blog claim (unverified, low). Pool Google LSA $20-40/lead (pooldial.com vendor article, low-medium). Pool-fence job averages $4,000-6,100 (Angi/Thumbtack, consumer cost) so a single won job pays many months of a $99 feed. https://www.angi.com/articles/pool-fence-cost.htm ; https://www.thumbtack.com/p/pool-fence-cost
- NOT FOUND: any forum/Reddit/trade-group post of a landscaper, fence or pool-supply owner saying they buy permit lists; any retention or customer count for any vendor. Willingness to pay stays UNPROVEN.
INFERENCE
- Downstream trades get a timing edge (new pool permit = landscaping, fence (pool barriers are code-required), pavers, pool service, equipment, screen enclosures all follow within weeks), better than the permit-pulling trade itself, whose job is already awarded.
- Construction Monitor's existence suggests sellers see demand; but it is enterprise priced and likely not marketed to a 2-person fence shop, which is the gap.

## 2. Best free permit APIs (3 metros)
EVIDENCE is thin: field lists come from third-party Apify descriptions; must be verified on the portals themselves.
1. Chicago (Socrata ydr8-5enu): city page says contractor type, name, contact included, up to 15 contractors per permit. https://chicago.gov/city/en/dept/bldgs/dataset/building_permits.html . Confidence medium-high (official). Pool permits are a small share in a cold-climate city (INFERENCE) -> weak for pool, ok for fence/landscape/flooring/solar.
2. Austin (Socrata 3syk-w9eu): contractor + applicant reported, per-record links; owner field unconfirmed. Apify listings. Confidence medium-low. Austin has many pools (INFERENCE, sun-belt, high new-home volume).
3. Seattle (data.seattle.gov): contractor named on about 1/6 of building permits, most trade permits (third-party description). Confidence low. Cincinnati: nothing found. Not verified: San Antonio/Phoenix/Houston-area pool volume, Florida counties (mostly portals w/o APIs per phase 2).
- Valuation field name varies by city (estprojectcost, valuation, etc.); LA lacks contractor/owner, DC lacks valuation. Freshness: Socrata often daily (phase 2, low-medium).
INFERENCE: Austin is the best test metro (pool + fence + landscaping demand, new construction, free API, contractor). Verify pool-specific work-class codes exist before committing.

## 3. Legal (NOT authoritative; searches returned almost nothing; lawyer needed)
EVIDENCE
- Florida 713.135 requires permit applications to list owner and contractor names/addresses; Hillsborough removed some records after 119.071 exemptions. https://www.flsenate.gov/Laws/Statutes/2022/0713.135 ; https://hcfl.gov/businesses/development-services-records/building-permitting-records-searches . Medium.
- Commercial resale of permit data is common (Cotality/ATTOM/Black Knight/Construction Monitor sell it), and some datasets carry own terms (Baltimore Metro BPDS license agreement; Boulder County open data terms). Could not read the terms. Low-medium.
- Not found by search: state laws restricting solicitation use of permit data; CCPA "publicly available" scope; TCPA/CAN-SPAM specifics.
INFERENCE (from general knowledge, unverified here)
- CAN-SPAM covers B2B email too: needs accurate sender, physical address, working opt-out; no opt-in needed. Email to the contractor/supplier is the lower-risk path.
- TCPA/state DNC applies mainly to calls/texts; B2B calls to a business line have fewer limits, but texting homeowners or cell lines is risky; telemarketing registration rules vary by state.
- Safer design: sell data/insight to the trade (customer does own outreach); avoid including homeowner phone/email; owner name/address are in public record but CCPA-style rules and some state laws (e.g., limits on redistributing personal info, Florida exemptions) mean exclude or minimize owner PII. Aggregating permit data for sale may still hit data-broker registration laws (CA, TX, VT, OR) if consumer personal info is sold; a data-broker check is a must.

## 4. Strongest combo to test
New residential pool permits + pool-barrier fence/pavers/landscaping/screen-enclosure and pool-equipment/service companies in Austin TX (alt: a Phoenix or Florida metro if API/scrape feasible). Why: code-required follow-on work (fence barrier), high job value ($4-6k fence), free Socrata, contractor field. Offer: weekly digest of new pool permits (address, valuation, builder, status) for $79-149/mo. Needs ~8-13 customers for $1,000 net (phase 2 math). Austin metro size of pool-permit volume UNKNOWN: first check is count of pool permits/month; if <50/mo, kill.

## 5. Competitors with public pricing
- Construction Monitor: pool product, contact-sales pricing (not public). Enterprise.
- Apify actors: $3-50 per 1,000 records (public).
- DataSignal AI: $99/$249/$499 Florida roofing (phase 2, medium). WhoPulledPermit NYC $299-999 (phase 2).
- Shovels/PermitStack developer APIs $399-599 (phase 2, low).
- Marketplaces Angi/Thumbtack: pay per lead, undisclosed publicly.
Gap: nobody found packaging pool-permit feed for small downstream trades at <$150; but absence in search is weak evidence.

## 6. Next cheap tests (no build)
Count Austin pool permits per month via public Socrata page; interview 10 fence/landscape/pool-service owners; landing page + Stripe pre-sale of a sample feed; lawyer check on data-broker/TCPA.
