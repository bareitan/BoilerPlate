# Phase 5 slice: Content and media assets monetised passively

Scope: niche directories, programmatic-SEO sites, comparison/affiliate sites, niche newsletters, faceless YouTube, data/price-tracking sites, niche job boards. Judged against BRIEF.md: no cloud, <=5 h/week after setup, mostly AI-run, demand comes to the product, $1k/month net, <$2k startup.

Labels: **[E]** = evidence with a URL (self-reported unless noted). **[I]** = my inference. No money was spent, nothing was built, and no searches mentioned the founder.

---

## 1. The 2025-2026 traffic environment (read this first)

### Evidence
- **AI Overviews cut CTR.** Ahrefs (Dec 2025 GSC data, 300k keywords, published Feb 2026): when an AIO appears, the position-1 page gets about 58% lower CTR. That was 34.5% in its April 2025 study. The drop is -50.8% at position 2 and -19.4% at position 10. This is a correlation, not proof of cause. https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/ [E]
- Pew (900 US adults, March 2025): CTR is 15% without an AI summary and 8% with one. Authoritas (UK, submitted to the CMA): close to 50% lost per query. DMG Media: up to 89%. Google disputes these figures. https://pressgazette.co.uk/media-audience-and-business-data/google-ai-overviews-publishers-report-clickthroughs-authoritas-report/ , https://www.emarketer.com/content/google-ai-overviews-decrease-ctrs-by-34-5-per-new-study [E]
- **Zero-click searches.** Similarweb: news searches ending without a click rose from 56% to 69% (May 2024 to May 2025). Organic visits to news sites fell from more than 2.3B to under 1.7B. https://www.seroundtable.com/similarweb-google-zero-click-search-growth-39706.html [E]
- **LLM answer engines do not make up the loss.** Ahrefs (Feb 2026): Google sends 190x more traffic than ChatGPT. Its benchmark puts AI assistants at about 0.46% of traffic versus 27.55% from search. A 100-site GA4 study found ChatGPT at 0.62% of Google organic sessions, and ChatGPT referral growth stalled from about Aug 2025. https://ahrefs.com/blog/chatgpt-has-12-percent-of-googles-search-volume/ , https://ahrefs.com/benchmarks/ai-vs-search , https://searchengineland.com/chatgpt-traffic-google-study-473811 [E]
- **March 2026 core update (27 Mar to 8 Apr 2026):** aggregators, directories and comparison/affiliate sites lost the most. Official and brand sites gained. SISTRIX Germany: 134 losers against 32 winners. One third-party analysis says 71% of the affiliate sites it tracks lost visibility; I could not verify that figure. https://searchengineland.com/march-2026-google-core-update-what-changed-474397 , https://www.amsive.com/insights/seo/google-march-2026-core-update-winners-losers-analysis/ , https://searchenginejournal.com/google-march-core-update-left-4-losers-for-every-winner-in-germany/571639/ [E]
- **Scaled content abuse.** The policy dates from March 2024. Reported manual actions started around June 2025. A March 2026 spam update hit templated and AI pages at scale, reportedly with no Search Console message. https://www.searchenginejournal.com/it-works-until-it-doesnt-ai-content-strategies-that-backfire/ , https://www.digitalapplied.com/blog/programmatic-seo-after-march-2026-surviving-scaled-content-ban [E, weaker sources]
- **Hebrew is no longer a shelter from AI search.** AI Overviews have been live in Israel since May 2025 (Google help page lists Israel). Hebrew was in the AI Mode language expansions of Oct 2025 and Feb 2026. https://support.google.com/websearch/answer/14901683 , https://www.seroundtable.com/google-ai-mode-expands-40232.html , https://seroundtable.com/google-expands-ai-mode-to-53-new-languages-40958.html [E]
- **Exit-market data.** Flippa H1 2026: content-site sales fell 39%, the steepest drop of any business model. Content sites averaged 2.32x annual profit (top quartile 4.68x). Empire Flippers: content multiples fell three years running, to about 24x monthly in 2025, down from 35-40x in 2021. https://flippa.com/blog/the-new-era-of-digital-ma-flippas-h1-2026-insights-report/ , https://jeangalea.com/guide-buying-websites/ , https://empireflippers.com/you-can-sell-your-business-for-life-changing-money-in-2025-heres-the-secret/ [E]

### Inference
- Informational traffic monetised by display ads or affiliate links is structurally shrinking in English and in Hebrew. The Hebrew language edge is now mainly less competition and thinner AIO source material. It does not protect against AI answers. [I]
- The models that still work have one of three traits. They own a list (newsletter). They sell **placement** to vendors rather than clicks to readers (directory featured spots, job posts, sponsorships). Or they publish **fresh structured data** that AIO cannot easily copy (prices, jobs, listings). Content that only answers questions is the most exposed. [I]
- AI-written bulk content is now a known liability. It is still fine for enrichment (summaries of real listings, tagging, newsletter curation) but not as the core asset. [I]

---

## 2. Model-by-model assessment (ranked)

### Rank 1. Niche B2B newsletter (curated, AI-assisted), monetised by sponsorships, beehiiv ad network and a small paid tier
- **Evidence of $1k+:** Rate benchmarks are vendor-sourced. Consumer newsletters get $15-35 CPM; B2B, finance and tech get $50-150+; primary placements in high-value niches get $40-80. Lists under about 5k subscribers usually charge flat fees of $75-200 per issue. https://www.paved.com/blog/newsletter-sponsorship-rates/ , https://dupple.com/blog/advertising-in-newsletters [E]. The beehiiv ad network pays publishers more than $1M/month (https://www.emarketer.com/content/beehiiv-doubles-ad-sales-team-newsletter-monetization-heats-up). One small-list data point: about $138 of ad earnings from roughly 1,300 subscribers (https://www.beehiiv.com/blog/how-much-money-can-you-make-from-1-000-newsletter-subscribers-in-2025, plus a creator review) [E, weak].
- **Arithmetic for $1k/month [I]:** weekly issues at a $50 effective CPM on opens need about 5k opens, which is a list of roughly 10-12k at 40-50% open rate. A list of about 3-5k can reach $1k with flat-fee sponsors, but that usually takes some sponsor outreach, which conflicts with the brief. The beehiiv ad network covers part of that gap without outreach.
- **Time to $1k:** 9-24 months [I]. Growth comes from beehiiv Boosts, Recommendations and SEO archive pages. The usual paid acquisition costs ($1-3 per subscriber) are from my knowledge, not verified here.
- **Hours/week after setup:** 2-4 with AI curation and a human edit pass [I].
- **AI content risk:** low to medium. Readers punish slop and Google is not involved. Curation of real sources is the defensible format [I].
- **Under-served niches [I]:** Hebrew B2B digests such as Israeli tenders for non-cloud trades, regulatory changes for Israeli accountants or contractors, Israeli real-estate or planning-committee decisions, or new Israeli consumer-law and tax rulings. Hebrew sponsors are fewer and CPMs are likely lower than in the US.
- **Viability 5/10. Confidence: medium.** It is the only model whose demand channel does not depend on Google CTR once the list exists. The weak point is the slow early growth.

### Rank 2. Niche directory with paid featured listings and sponsorships
- **Evidence:** OpenAlternative reported $57,361 revenue in 2025 and passed $6k MRR in Dec 2025, with featured listings at $197/month plus sponsorships. https://www.indiehackers.com/post/79k-from-side-projects-in-2025-my-year-in-review-e145b2fa95 , https://dirstarter.com/blog/openalternative-case-study [E]. SaaSHub reportedly makes about $10k MRR from around 108 featured listings at $99 (https://www.indiehackers.com/post/2-directory-sites-earning-10-000-per-month-725e7a290b) [E]. A local classifieds site reports more than $25k MRR after 5 years (https://www.indiehackers.com/post/five-years-in-how-a-boring-local-classifieds-site-quietly-crossed-25k-mrr-4d2395fb81) [E]. These are survivorship-heavy, self-reported cases, often from founders who also sell directory boilerplates.
- **Headwind:** directories were named losers in the March 2026 core update [E, section 1]. Vendor-pays-for-placement revenue is less CTR-sensitive than ads [I].
- **Time to $1k:** 6-18 months. One case study says about a year to meaningful revenue [E]. **Hours/week:** 2-4 (moderating submissions, AI enrichment) [I].
- **AI content risk:** medium. Thin AI listing pages risk scaled-content enforcement; real data, reviews and owner-claimed listings reduce that [I].
- **Under-served niches [I]:** Hebrew or Israel B2B vendor directories where buyers search in Hebrew and vendors already pay for leads. Examples: certified contractors by license class (data from the Registrar of Contractors), accessibility-compliance consultants (Israeli accessibility regulations), kosher-certified suppliers, English-speaking professionals in Israel, Israeli AI-tool directories in Hebrew. Getting vendors to pay without sales calls is the main risk.
- **Viability 5/10. Confidence: medium-low.**

### Rank 3. Niche job board (paid posts, auto-ingested listings)
- **Evidence:** a remote job board reached $5k MRR after 3 years (https://www.indiehackers.com/post/my-job-board-has-passed-5k-mrr-after-3-years-of-building-527416c1c1). An AI-trainer board reached $1k/month in 6 months and $4.7k in one month by months 7-8 (https://www.indiehackers.com/post/from-ai-job-board-to-talent-pool-and-hitting-1k-mo-in-6-months-cc99c09d89 , https://www.indiehackers.com/post/case-study-4-7k-in-one-month-from-ai-training-job-board-months-7-8-aae6cd692d). An Irish accountants board reached €700 MRR after a year and noted that LinkedIn-heavy fields are hard. Two automated boards earned $92.50 in their first paid month. https://www.indiehackers.com/post/i-launched-two-job-boards-and-earned-92-50-in-my-first-month-of-charging-fully-automated-9105160b52 [E]. Israel example: Secret Tel Aviv runs an active anglo job board; a third-party estimate puts the whole company at about $342k/year (https://prospeo.io/c/secret-tel-aviv) [E, modeled].
- **Time to $1k:** 6-24 months. **Hours/week:** 1-3 if scraping and ingestion are automated [I]. Google for Jobs supplies demand even with AIO [I].
- **AI content risk:** low. The listings are real data.
- **Under-served niches [I]:** English-language and remote roles for olim (Secret Tel Aviv dominates the general case), Hebrew boards for a specific trade such as caregivers, kindergarten staff, or security/shmira, jobs for Israel-based EU-remote workers. AllJobs, Drushim and LinkedIn are strong incumbents.
- **Viability 4/10. Confidence: medium-low.** Results vary widely, and many boards stall below $1k.

### Rank 4. Data / price-tracking site (affiliate plus ads plus alerts)
- **Evidence:** thin. I found no verified 2025-26 small-operator price tracker at $1k+. The nearest is a comparison site at about $2.5k/month after 7 months with about 10k visitors, mostly from inbound sponsors (likely pre-2025). https://www.goodreads.com/author_blog_posts/25115821-his-side-project-2500-month-after-7-months [E, weak]
- **Inference:** fresh, structured, time-series data is the content type AIO handles worst, and it gives a reason for repeat visits and alert or newsletter signups. Israel's food price-transparency rules require chains to publish price files. This is from my own knowledge and I did not verify it this round. That makes AI-run ingestion feasible, but incumbents already exist (supermarket price-comparison sites and apps) and Israeli retail affiliate programs are thin [I].
- **Time to $1k:** 12+ months. **Hours/week:** 1-3 once scrapers are stable; scrapers break [I]. **AI content risk:** low.
- **Viability 4/10. Confidence: low.**

### Rank 5. Niche comparison / affiliate content site
- **Evidence:** affiliate and comparison sites lost the most in the March 2026 update [E]. Flippa content sales fell 39% and the average multiple is 2.32x annual [E]. Commentary describes affiliates squeezed by both organic loss and higher paid costs (https://hellopartner.com/2026/05/26/as-the-new-ai-reality-bites-affiliates-winners-are-already-emerging/) [E]. Small AI-tool affiliate self-reports run in the hundreds of dollars a month (dev.to posts, low quality) [E, weak].
- **Time to $1k:** 12-24 months, often never [I]. **Hours/week:** 3-6 [I]. **AI content risk:** high.
- Hebrew: lower competition, but few Hebrew affiliate programs pay well, and Hebrew AI Mode/AIO are live [I/E].
- **Viability 3/10. Confidence: medium.**

### Rank 6. Faceless YouTube channel (AI-assisted)
- **Evidence:** the YPP "inauthentic content" policy (a rename and clarification of the repetitious-content rule) took effect 15 July 2025 and targets mass-produced or templated videos. https://www.searchenginejournal.com/youtube-targets-mass-produced-content-in-monetization-update/550337/ [E]. Reports of widespread demonetisation in early 2026 have no primary source [E, weak]. Vendor-claimed RPMs are $2 for entertainment and $10-30 for finance; one example is a Reddit-story channel with 45k subscribers at $2.2k/month (https://fluxnote.io/blog/how-much-faceless-youtube-channel-earns-2026) [E, weak, AI-tool vendor blogs].
- **Time to $1k:** 6-18 months. YPP needs 1,000 subscribers and 4,000 watch hours, from my own knowledge [I]. **Hours/week:** 5-10 to make non-slop videos, which exceeds the brief [I]. **AI content risk:** high and platform-discretionary.
- Hebrew YouTube RPMs are likely far below US tier-1 rates [I].
- **Viability 3/10. Confidence: medium.**

### Rank 7. Programmatic-SEO site
- **Evidence:** scaled-content-abuse manual actions from mid-2025 and a March 2026 spam update aimed at templated pages. A case study describes 12,000 pages that ranked and then collapsed. https://www.searchenginejournal.com/scaled-ai-content-often-fails-googles-crawl-economics-explain-why/ , https://searchengineland.com/seo-shortcuts-gone-wrong-452831 [E]
- It works only when each page carries unique proprietary data, which makes it a feature of models 2-4 rather than a separate model [I].
- **Time to $1k:** unpredictable. **AI content risk:** very high.
- **Viability 2/10. Confidence: medium.**

---

## 3. Bottom line
- [I] None of these content models scores above 5/10 under the brief. The best shapes combine a few things: a **small vertical directory or job board** with paid placement, a **list (newsletter)**, and **real, auto-ingested data**. Hebrew/Israel B2B is the right place to look for low competition, but expect lower sponsor and affiliate budgets and AIO/AI Mode already in Hebrew.
- [I] Realistic time to $1k/month net is 9-24 months. Survivorship bias in the IH/TrustMRR cases is severe. These suit a slow "asset" bet better than a reliable $1k path.
- Evidence gaps: no verified Hebrew-site revenue data was found; a search returned only generic AdSense guides plus one forum anecdote that sites sell at about 35x monthly profit (https://www.hasolidit.com/kehila/threads/%D7%A9%D7%99%D7%A2%D7%A8%D7%95%D7%9A-%D7%94%D7%A9%D7%95%D7%95%D7%99-%D7%A9%D7%9C-%D7%90%D7%AA%D7%A8-%D7%A0%D7%99%D7%A9%D7%94-%D7%99%D7%99%D7%97%D7%95%D7%93%D7%99.33311/). There is also no independent benchmark for beehiiv earnings at 5k subscribers, and Secret Tel Aviv's revenue is modeled, not reported.
