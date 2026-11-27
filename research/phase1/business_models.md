# Phase 1: Recurring-Revenue Business Models (AI-run, target >= $1k/mo net)

Researched 2026-11-27. Method: web search only (search snippets, mostly not full-page reads). Evidence = something a source said, with URL. Inference = my reasoning. Revenue figures on Indie Hackers/TrustMRR are self-reported. Nothing here is verified by audit.

## Honest limits of the research
- Searches for tender-alert, regulatory-alert, and recall-alert indie businesses found NO public revenue figures. For those niches the evidence is only that competing paid services exist (proving demand, not income).
- Hard revenue proof found is mostly in adjacent models: job board ($5k MRR), lead-list subscription (Cyberleads ~$50k MRR), social-listening alerts ($11k/mo), newsletters ($6k-$14k/mo, some vendor-sponsored), permit-lead subscriptions (price points only).
- Reddit-lead-tool space is crowded, and GummySearch's shutdown shows platform-API dependency risk.

## Cross-cutting evidence
- Job board, solo dev, ~$5k MRR, hosting ~$6/mo, Discord bot alerts, self-hosted scraper after an RSS source removed location data (data-source dependency lesson): https://www.indiehackers.com/post/my-job-board-has-passed-5k-mrr-after-3-years-of-building-527416c1c1
- Alertly social listening, $11k/mo, first customers from Indie Hackers posts (paywalled): https://www.indiehackers.com/post/9Al4ytu3R4Q0EHEawDqZ
- Cyberleads lead lists for agencies, ~$50k MRR per post title: https://www.indiehackers.com/post/how-cyberleads-grew-to-50k-mrr-from-building-in-public-137215f230
- Leadverse social lead finder, $3.3k MRR, LLM API ~90% of costs: https://www.indiehackers.com/post/launching-countless-apps-until-one-gained-momentum-and-hit-3-3-k-mrr-U9btJ44RYRcAaukCqHoj
- Small-SaaS exit multiples (secondary content-marketing source; Acquire.com asks avg ~2.6x revenue, ~10.7x profit; median closed ~3.9x SDE): https://bigideasdb.com/state-of-saas-valuations-2026
- Acquire.com listing, five-newsletter portfolio, 515k subs, ~$45.8k trailing net at ~65% margin, asking $174k: https://app.acquire.com/public/to81u6q4wh-portfolio-of-five-profitable-newsletters-with-515k-subscribers
- Newsletter case roundups (some vendor-sponsored): https://www.indiehackers.com/post/uz5xOP2l8vdQMguhUpNn ; https://www.indiehackers.com/post/creators/crossing-25k-mrr-on-a-newsletter-that-he-launched-72-hours-after-getting-laid-off-kvfqKOe3nwxkWntdALEN ; https://www.beehiiv.com/blog/case-study-extra-points
- TrustMRR (self-reported revenue directory) for verifying comps: https://trustmrr.com/startup/gummysearch

## The 10 opportunities

Scores: viability 1-10 reflects probability of >= $1k/mo net within ~6-9 months, with AI-agent operation, low cost, reachable customers. Confidence = confidence in the score.

### 1. Local building-permit lead feed for contractors (by metro)
- Offer: daily filtered new-permit lists (roofing, solar, HVAC, remodel) for one or a few counties, delivered by email/CSV, scored by AI.
- Customer: small roofing/solar/HVAC/remodel contractors.
- Revenue model: $99-$499/mo tiers by lead count; month-to-month.
- Evidence: DataSignal AI lists $99 (50 leads), $249 (150), $499 (300 exclusive) month-to-month for Florida roof permits (https://datasignalai.pages.dev/contractors). Apify actors sell permit leads per record, $7-$50 per 1,000 (https://apify.com/nerolabs/building-permit-leads). ConstructConnect from $199/mo per market (https://www.constructconnect.com/pricing?product=ccto). These prove paid price points, not revenue.
- Inference: 10-15 customers at ~$99-$249 = $1k+; costs are hosting + scraping. Many counties publish open-data permit portals.
- Gross margin: ~85-90% (inference). Automation fit: high (scrape, dedupe, score, email, billing). Weakness: outreach/sales to tradespeople; county portal changes break scrapers.
- Viability 7. Confidence medium.

### 2. Government tender/bid alert digest for a narrow vertical
- Offer: curated daily/weekly alerts of public tenders in one niche (e.g., IT, cleaning, architecture, SLED in one US state or UK sector) with AI summaries and fit scoring.
- Customer: micro/small suppliers and consultancies.
- Revenue model: $29-$99/mo.
- Evidence: many paid competitors exist: Supply2Gov for micro businesses with monthly and biannual plans (https://www.bipsolutions.com/?p=5269), ContractRadar (Mar 2026) monitoring 50+ sources (https://www.producthunt.com/products/scoutbid-find-government-contracts/launches/contractradar), Getwinnable (https://f4.fund/startups/getwinnable-co). No revenue figures found.
- Inference: crowded generically; wins only via narrow vertical + language/region. Public data sources are free.
- Margin ~90%. Automation: high. Viability 6. Confidence low-medium.

### 3. Niche job-board with alert subscriptions and paid postings
- Offer: aggregated + AI-categorized jobs in one niche, Discord/email alerts, employers pay for featured posts.
- Customer: employers (posting fees) and optionally job seekers.
- Revenue model: $50-$300 per post; optional sponsor slots.
- Evidence: solo job board at ~$5k MRR, hosting ~$6/mo (https://www.indiehackers.com/post/my-job-board-has-passed-5k-mrr-after-3-years-of-building-527416c1c1). Took 3 years though.
- Inference: slow SEO ramp; ongoing quality control by agents is feasible. First $1k likely 6-12 months.
- Margin ~90%+. Automation high. Viability 6. Confidence medium.

### 4. Intent-signal lead lists for a single B2B niche (funded companies, hiring, new registrations)
- Offer: monthly/weekly lists of companies with a trigger event (funding, new hire, new business license) matched to a service category.
- Customer: agencies and freelancers selling to that trigger.
- Revenue model: $49-$299/mo subscription, or per-list.
- Evidence: Cyberleads ~$50k MRR with lead lists for agencies (https://www.indiehackers.com/post/how-cyberleads-grew-to-50k-mrr-from-building-in-public-137215f230); Lancer $149/mo with 5 leads plus $19 each extra (IH search result summary; lead-gen pay-per-lead marketplace pitch at $9-$29/lead https://www.indiehackers.com/post/i-built-a-pay-per-lead-marketplace-that-makes-money-now-im-selling-the-kit-for-97-099afda622, self-promotional).
- Inference: data sources largely public/scrapable; deliverability and compliance (GDPR/CAN-SPAM) matter.
- Margin ~80-90%. Automation high. Viability 7. Confidence medium.

### 5. Social/Reddit "buyer-intent" alerts for one vertical
- Offer: alerts of posts where people ask for a specific product/service, pre-qualified by AI, for one niche (e.g., accountants, web designers).
- Customer: freelancers/SMBs in that niche.
- Revenue model: $19-$49/mo.
- Evidence: Alertly $11k/mo (https://www.indiehackers.com/post/9Al4ytu3R4Q0EHEawDqZ); Leadverse $3.3k MRR; Syften $19.95-$39.95/mo; but ~100 competitors per one founder (https://www.indiehackers.com/post/built-a-tool-to-find-customers-on-reddit-11-months-later-im-surrounded-by-100-competitors-f7f4400def); GummySearch shut down after Reddit API loss (https://trustmrr.com/startup/gummysearch).
- Inference: crowded, platform risk, LLM costs are large (Leadverse says 90%). Needs ~40 subscribers for $1k.
- Margin ~50-70%. Automation high. Viability 4. Confidence medium.

### 6. Paid niche B2B newsletter + database (regulatory/pricing/industry tracker)
- Offer: weekly AI-researched, human-style-edited intelligence newsletter for a narrow professional niche, with a searchable archive/database in the paid tier.
- Customer: professionals in that niche (employer-expensed).
- Revenue model: $10-$30/mo or $100-$300/yr plus sponsorships.
- Evidence: CFO-focused newsletter priced $15/mo, $150/yr (Beehiiv/Niche Pursuits result); Extra Points ~$14k/mo estimate (sponsored case study https://www.beehiiv.com/blog/case-study-extra-points); newsletter portfolio on Acquire at ~65% margin (link above); "Side Dish" local newsletter ~$6k/mo via sponsorships (search result summary). A generic estimate says $300-$5k/mo in year one (low-quality source; ignore as a benchmark).
- Inference: audience building is the bottleneck; AI-generated content quality and trust are risks. Sponsorship needs outreach.
- Margin ~85%. Automation medium-high. Viability 5. Confidence medium-low.

### 7. Price/stock/listing change monitoring for a niche marketplace (productized)
- Offer: monitor a defined set of competitor product pages or listings (e.g., Etsy sellers, hotel rates, parts prices) and email changes + weekly report.
- Customer: small e-commerce sellers.
- Revenue model: $15-$79/mo.
- Evidence: not found with revenue in this research. Adjacent: alert-style SaaS comps above (Alertly). Treat as unproven.
- Inference: many entrenched competitors; anti-bot costs rise; best as an agent-run vertical wedge.
- Margin ~70%. Automation high. Viability 4. Confidence low.

### 8. Compliance/regulatory change alerts for a small regulated trade
- Offer: plain-English alerts when rules change for a specific small profession (e.g., food truck permits in one state, cannabis, daycare, home inspectors), sourced from agency sites and official registers, with compliance calendar.
- Customer: small operators and the associations/consultants who serve them.
- Revenue model: $29-$99/mo, or $200-$500/mo to consultants as white-label.
- Evidence: Indie founders are building compliance tools (FTC checker, HIPAA assistant) but no revenue shown (https://www.indiehackers.com/post/show-ih-built-an-ftc-compliance-checker-for-influencer-marketing-after-watching-brands-get-blindsided-by-53-088-fines-heres-what-i-learned-52cd85803e). No revenue evidence for this exact model.
- Inference: high willingness to pay when fines are at stake; liability risk, so disclaimers and human review of high-stakes items needed.
- Margin ~85%. Automation medium-high. Viability 5. Confidence low.

### 9. Productized back-office subscription (e.g., invoice/receipt chasing, bookkeeping categorization, listing updates) for micro-businesses
- Offer: fixed-scope monthly subscription done by AI agents with human QA (e.g., AR follow-ups, review replies, GBP posting).
- Customer: local service businesses, solo professionals.
- Revenue model: $99-$299/mo flat.
- Evidence: weak. Indie example: cleaning-services SaaS grown to $3M/yr (https://www.indiehackers.com/post/suhsqkDZB1zIwRmXxrFm) shows vertical niche value, not this model. No direct comp found.
- Inference: easy to price, but needs sales, onboarding, and access to customer systems, which weakens autonomy; trust and error liability.
- Margin ~60-75%. Automation medium. Viability 5. Confidence low.

### 10. Micro-SaaS acquired and run by agents (buy-and-operate)
- Offer: buy a small profitable SaaS/newsletter on Acquire.com/Flippa and use agents for support, content, and maintenance.
- Customer: existing customer base.
- Revenue model: inherited MRR. At ~3-4x profit closed (median 3.9x SDE on Acquire per bigideasdb), $1k/mo net costs roughly $40-50k up front.
- Evidence: https://bigideasdb.com/state-of-saas-valuations-2026 (secondary source); Acquire newsletter listing above. IH reports of acquiring micro-SaaS to $120k MRR (https://www.indiehackers.com/post/uC42WHXCFk9lKt3HTPK0).
- Inference: fastest path to revenue but conflicts with "low startup cost"; due-diligence and churn risk; agents handle support and code well only for simple apps.
- Margin varies 60-90%. Automation medium-high. Viability 5 (capital-dependent). Confidence medium.

## Ranking by viability
1. Permit lead feed (7), 4. Intent-signal lead lists (7), 2. Tender alerts vertical (6), 3. Niche job board (6), 6. Newsletter+database (5), 8. Compliance alerts (5), 9. Productized back-office (5), 10. Buy-and-operate (5), 5. Reddit intent alerts (4), 7. Price monitoring (4).

## Common risks
Distribution/sales is the real bottleneck for all of these, not production. Scraped-source breakage, ToS/legal and data-privacy rules, and email deliverability apply to most. Best test: a paid pre-sale (a landing page + $29-$99 first month) before building scraping infrastructure.
