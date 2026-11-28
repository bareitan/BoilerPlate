# Niche B2B lead lists / intent-signal subscriptions (Phase 3 deep-dive)
Date: 2026-11-28. Discovery only. Tags: [E] evidence (URL, confidence H/M/L), [I] my inference, [A] assumption.

## 0. Access limits
- BLOCKED (DNS, not in allowed domains): www.indiehackers.com, www.starterstory.com. So I could NOT read the Cyberleads IH post or Starter Story breakdown directly. Only WebSearch snippets were available; search pages for Apify, VCbacked, Latka etc. were not fetched either (no full-page reads this session).
- Everything below is from search-result summaries. Vendor pages are self-promotional.

## 1. Cyberleads: the "$50k MRR" claim
- [E] IH post title claims "grew to 50k MRR" (https://www.indiehackers.com/post/how-cyberleads-grew-to-50k-mrr-from-building-in-public-137215f230). Content unread. Confidence: title only.
- [E] Starter Story titles it "$500K ARR with 19 failures" (https://www.starterstory.com/cyberleads-breakdown), roughly $42k MRR, so mutually consistent order of magnitude but both are founder-sourced. Latka estimates $644.2K 2024 revenue, 4-person team (https://getlatka.com/companies/getcyberleads), an estimate. Confidence: M-L (self-reported, unaudited).
- [E] Sells lists of recently funded companies (1,000+ per monthly drop) to agencies; launched Product Hunt 14 Feb 2020; free tier = 10 leads weekly via newsletter. Early path: $290 MRR month 1, ~$2k at 6 months (search summary). Price conflicting: $199/mo for 1,000 leads up to $1,997 for 30,000 (Starter Story summary) vs VCbacked comparison $588-$1,788+/yr. Not verified.
- [I] Verdict: the claim is plausible in magnitude but unverified, a 6-year-old brand with founder audience and a build-in-public following (the founder's audience is an asset a new entrant lacks). Timeline to $2k MRR was ~6 months.

## 2. Competitors and price points
| Segment | Vendor/price | Source / confidence |
|---|---|---|
| Funded startups | VCbacked $79/mo or $299/yr | https://www.vcbacked.co/blog/zoominfo-alternatives (vendor, M) |
| Funded startups | Fundraise Insider (price not found); Crunchbase $588+/yr | https://fundraiseinsider.com/blog/cyberleads-vs-fundraise-insider/ (vendor, M) |
| Funded startups | Apify "Funding Fever" actors, pay-per-record | https://apify.com/cuepoint.ai/funding-fever-startup-leads-cheapest (M) |
| New business registrations | DayOneLead from $49/mo; NDLSK $59-149/mo; New Business Source $75/mo; Apify $0.50-5 per 1,000 | https://toolradar.com/tools/dayonelead ; https://serhii-nadolskyi.github.io/ndlsk-b2b-leads/pricing.html ; https://apify.com/scrapemint/new-business-registration-leads (M) |
| New FMCSA authorities | Apify actors ~$39/mo (5.6k carriers) to ~$81/mo (11.5k); $0.8-10.5 per 1,000; TruckerDB $129/mo; insurance-agent flavored "BIPD not filed" leads ~$15/1,000 | https://apify.com/greatwork/fmcsa-new-carriers.md ; https://apify.com/nerolabs/new-trucking-company-leads ; https://apify.com/industrious_emphasis/fmcsa-new-carrier-leads (M) |
| New liquor licences | Apify $3-50 per 1,000; TTB federal permits feed $49/mo; no established paid subscription found | https://apify.com/nexgendata/liquor-license-leads ; https://ustechautomations.com/feeds/ttb-new-permits (M) |
| General DB | ZoomInfo $15k+/yr quote-only; Apollo per-seat (price not confirmed); Salesgenie from $99/mo | https://www.zoominfo.com/compare/apollo-vs-zoominfo ; https://www.salesgenie.com/product/packages-overview/ (M) |
- [I] Key finding: raw "new X" lists are already commoditized at $0.5-5 per 1,000 records and $39-129/mo (dozens of Apify actors for FMCSA and liquor alone). Only the enrichment, matching, and delivery (verified email/phone, scoring, per-buyer territory) can carry a $99+ price. Also overlaps the Devil's Advocate finding that DOT data is free/commodity and J.J. Keller sells monitoring at $45 (phase2/devils_advocate.md, [V]) - but that is a different buyer (carriers), not list buyers.

## 3. Legality
- [E] CAN-SPAM: opt-out regime, no prior consent for B2B; penalties up to ~$51,744 per email; GDPR/UK: legitimate interest with documented balancing test, stricter in Germany (UWG 7); CASL (Canada) requires prior consent (https://instantly.ai/blog/b2b-email-list-compliance-gdpr-canspam ; https://tomba.io/blog/gdpr-vs-can-spam). Sources are cold-email tool vendors with a stake. Confidence M.
- Not covered by search: scraping ToS, database rights, CCPA, TCPA for phone numbers. Not verified.
- [I] Lowest-risk design: US-only, government open-data sources (state registries, FMCSA, state liquor boards), business-role contacts only, sell the list not send the email (liability shifts to the buyer's sending), no personal mobile numbers, no EU/Canada. Re-sale terms of each state portal still need checking. Not legal advice.

## 4. Freshness value and churn
- [E] B2B contact data decays ~20-30%/yr (2.1%/mo), staffing 40-60%, government 10-20% (https://www.cleverly.co/blog/data-decay ; https://apollo.io/insights/how-often-should-i-refresh-or-update-my-lead-lists). Vendor sources, M.
- [I] Trigger-event lists are valuable because the buyer window is short (a carrier needs insurance within days; a new bar buys POS/insurance/supplies in weeks). That justifies a recurring weekly feed and gives value in the first week. But the same logic means churn: buyer works the backlog, or has a bad month and cancels. No churn figure for list businesses found; my [A] range is 8-15%/mo for sub-$150 SMB list subscriptions (per Phase 2 SMB benchmark of 4-10% and lead-feed 10-15% in phase2/devils_advocate.md).

## 5. Best 3 niches (buyer ROI clear)
1. New FMCSA authorities to commercial-truck insurance agents/brokers (and secondarily factoring, ELD, fuel card, truck-financing sellers). [I] ROI: one new carrier policy is typically thousands in annual premium and recurring commission, so one closed deal covers months of the subscription. Weakness: crowded Apify feed and TruckerDB $129; new carriers are flooded with calls (spam-tainted category per Phase 2). Differentiator: only carriers whose insurance filing is not yet on file, enriched with phone/email, delivered daily in territory.
2. New liquor licences/restaurant/bar openings to POS, insurance, equipment, linens, distributors, payments reps. [I] Clear ROI per account, locally sliced by state; competitors are only pay-per-record scrapers, no established subscription found, so less crowded, but coverage is state-by-state work and open-data format varies (more scraper maintenance).
3. Funded startups to agencies/recruiters (Cyberleads' niche). Proven ceiling (the claim) but now VCbacked $79, Fundraise Insider, Crunchbase, Apify; needs a founder audience to win. Not recommended for a cold-start AI-run entrant.

Single best (for this project): niche 1, insurance-agent-targeted new FMCSA authority feed, with niche 2 as the second product. [I] Medium-low confidence; no buyer demand evidence beyond vendor listings.

## 6. First-10-customer channels [I]
- Cold email/LinkedIn DMs to independent commercial-truck insurance agencies (agency lists are public; a free 1-week sample of actual new authorities is the hook; the product is its own proof).
- Facebook/Reddit/forums for trucking-insurance and agent-producer groups; sample posts. Directly offering a 14-day paid trial, not free forever.
- Apify store listing/marketplace as a discovery channel (but price anchors at $39-81).
- Expect 1-3 customers per 100 targeted contacts at best [A]; founder time for outreach and replies is the main human work.

## 7. Break-even and economics
- [A] Monthly costs: hosting/data/enrichment/email-verification credits ~$120-250 (enrichment per-record cost dominates), domain and mail tools ~$30. Use $150 fixed + $2/customer variable.
- Customers needed for $1,000 net: at $99, ~12; at $129, ~9; at $79, ~15.
- With 10% monthly churn, holding 12 customers needs ~1.2 replacement sales per month plus growth; reaching 12 from zero takes ~3-6 months of consistent outreach [A].

## 8. Scenarios (month 12, net before founder labor)
| Case | Assumptions | Customers | Revenue | Costs | Net |
|---|---|---|---|---|---|
| Conservative | $79 ARPU, 2 adds/mo, 15% churn (steady-state ~ 2/0.15 = 13 cap, ~8 by m12), 250 cost | 8 | $632 | $250 | ~$380 |
| Realistic | $99 ARPU, 3 adds/mo, 10% churn (cap 30; m12 ~ 20) -> modeled conservatively 15 | 15 | $1,485 | $180 | ~$1,300 |
| Optimistic | $129 ARPU, 5 adds/mo, 8% churn, second state/niche, ~30 | 30 | $3,870 | $450 | ~$3,400 |
- [I] Realistic is a stretch: it needs ~3 sales/month with no proof of demand. Phase 2 weighting (Conservative ~50%) suggests expected net <$1,000 in month 12. Founder labor excluded; at 15 h/mo x $20 that is -$300.
- Time to $1k: Realistic ~8-10 months [A]; Cyberleads itself took ~6 months to reach ~$2k MRR with an existing build-in-public audience [E, M].

## 9. Automation and human work [I]
- Automatable ~70-80%: ingest government feeds, dedupe, enrich, score, email delivery, billing, support FAQ.
- Human: sales/outreach (dominant, ~10-15 h/mo), data-source breakages (state portals change), complaints about bounces/data quality, legal review once, refund handling.

## 10. Failure reasons
- Commodity data and $0.5-5/1,000 substitutes; buyers DIY via Apify.
- Spammy category and trust deficit; deliverability issues if we send on behalf.
- Churn tied to buyer's backlog and closing luck; no moat.
- Founder-brand dependence of the one proven example (Cyberleads).
- Legal/ToS exposure on scraped sources and contact enrichment; unknown re-sale terms.
- Unverified claims throughout: no first-hand buyer interviews, no verified revenue except self-reported.

## 11. Viability
Score 5/10 (confidence low-medium). Niche list businesses are real and the cheap stack makes cost near zero, but the first-10-customer sales work is manual, the data is commoditized, and no evidence shows buyers retain at $99. Cheapest validation before any building: pre-sell 5 paid trials to insurance agents using a sample feed.
