# Phase 4 — Cloud-ecosystem services for small software companies / startups / MSPs

Date: 2026-11-28 · Discovery only (no code, no spend) · Slice: services that use the founder's cloud buying/billing/partner-programme knowledge.
Convention: **[E]** = evidence with URL (mostly search-result snippets of vendor/partner pages; pages themselves were not always fetchable). **[I]** = inference by this agent. Nothing below is first-hand buyer evidence.

Blocked hosts this round (DNS/allowlist failures on WebFetch): `allcloud.io`, `d1c9r1n2ov1yut.cloudfront.net` (an article titled "finops-israeli-startups"), `www.upwork.com`, `fiverr.com`. Upwork/Fiverr data below therefore comes from search snippets only (prices in titles/snippets, not the full listing pages).

---

## Headline finding (read first)
The founder's specific edge (knowing how cloud vendors' credits, discounts, partner programmes and billing work) is **already given away free** to small startups by vendor-funded partners and resellers. They are paid by the cloud vendor or earn a resale margin, not by the startup. And every one of these services touches the employer's commercial relationships, so **conflict-of-interest risk is high for (a), (b) and (c)**. None of the four areas clears the bar of "buyers already pay $500-2,000/mo, a solo operator can match it, and the conflict risk is acceptable."

## Ranking
| Rank | Service | Viability (1-10) | Conflict risk | Confidence |
|---|---|---|---|---|
| 1 | (d2) Azure CSP / cloud-resale billing reconciliation for small MSPs, done as an outsourced service | 4 | Medium (High if the employer is Microsoft) | L |
| 2 | (a) FinOps / cost reduction for startups spending $5k-50k/mo, paid as a % of savings | 3.5 | High on the employer's cloud; Medium on others | M |
| 3 | (b) Marketplace listing and private-offer operations for small ISVs | 3 | High on the employer's marketplace; Med-High on others | M |
| 4 | (d1) Fractional DevOps / cloud ops retainer | 3 (for this founder) | Medium | M |
| 5 | (c) Navigating startup credits and partner programmes, as a service | 2 | High | M |

---

## (a) Cloud cost reduction (FinOps) for startups spending $5k-50k/mo

**Buyer:** a CTO or founder at a seed to Series B startup with a $5k-50k/mo AWS, GCP or Azure bill.

**What buyers pay today / incumbent minimums [E]:**
- ProsperOps takes a share of realized savings, with no public rate. A competitor's blog says ProsperOps recommends at least ~$10k/mo of cloud spend (unverified): https://www.nops.io/blog/prosperops-pricing/ · https://www.prosperops.com/pricing/
- nOps: share of savings, "no minimum spend requirements", "if nOps doesn't generate savings you don't pay": https://www.nops.io/blog/nops-alternatives/ · https://nops.io/sharesave-faqs
- Vantage (a tool, not a service): free up to ~$2,500/mo of tracked spend, paid tiers roughly $30-250/mo (sources conflict): https://vantage.sh/pricing · https://www.cloudzero.com/blog/vantage-alternatives/
- DoiT: $0 "Essentials" tier, Enhanced $3,500/mo (Capterra). It acts as reseller with "no markup" and earns through Flexsave and services (third-party claim): https://www.capterra.com/p/264871/DoiT/pricing/ · https://spendark.com/blog/doit-international-alternative/
- AllCloud (Israel, AWS Premier partner): advertises AWS cost optimization "at no charge", "up to 35%" savings (search snippet; page blocked): https://allcloud.io/?p=39609 · CloudZone (Israel, Matrix company) lists cost optimization among its services: https://www.jpost.com/business-and-innovation/tech-and-start-ups/article-890937
- Cloudvisor (EU/CEE, startup-only AWS partner): its resale programme is "free to join", with "no extra fees": https://cloudvisor.co/for-startups
- Spendbase: 25% of AWS savings, no upfront cost, 30-day notice (press-release snippet): https://www.companionlink.com/blog/2026/05/how-startups-can-get-aws-discounts-through-spendbase/
- Consultancies: Future Processing takes ~20% of identified savings; Redress takes 25% contingency; Armanino charges a $10k base plus a %: https://www.future-processing.com/services/cloud/cloud-cost-optimisation/ · https://redresscompliance.com/aws-optimization-service · https://www.armanino.com/software/integrations-toolkits/cloud-cost-analysis-assessment/
- Duckbill: clients typically cut spend 15-20%; sells assessments and blocks of hours on AWS Marketplace: https://www.finops.org/?p=19370 · https://aws.amazon.com/marketplace/pp/prodview-pbtfbqpojmfvi
- AWS's own free tools and guidance for startups (Cost Explorer, Budgets, Savings Plans): https://aws.amazon.com/startups/learn/quick-cloud-cost-optimization-strategies-for-early-stage-startups

**Willingness to pay [E]:** Upwork posts (from snippets) include an AWS cost audit at $15-50/hr, a DevOps role at $75-100/hr that includes cost reduction, and a one-time $1,500 fixed job to remove a ~$1,500/mo OpenSearch cost: https://www.upwork.com/freelance-jobs/apply/AWS-Cost-Audit-Needed-for-Photo-Finder-App-SageMaker-Hosting-Costs-Too-High_~022075264999366543737/ · https://www.upwork.com/freelance-jobs/apply/AWS-devOps-engineer-for-EC2-cost-optimization-security-hardening_~022064720593355819686/ . Many Fiverr gigs offer "reduce your AWS bill" (URLs listed in search results; prices not retrievable).

**Are small startups ignored? [I]** No. The ~$10k/mo minimum applies only to ProsperOps. nOps has no minimum, Vantage is free at small sizes, and resellers (AllCloud, Cloudvisor, DoiT) actively court small startups for free. Demand is mostly for **one-off audits** on Upwork, not retainers.

**Economics [I]:** A $20k/mo bill with 20% savings gives $4k/mo saved. A 20-25% share is $800-1,000/mo, so 1-2 clients would reach $1,000. But savings decay after the first pass, commitment automation (Savings Plans/RIs) is already sold by software, and a free reseller undercuts any fee. A realistic outcome is project fees of $500-1,500 each, not recurring income.

| Field | Value |
|---|---|
| Founder fit | Billing and discount knowledge helps. Hands-on rightsizing needs engineering skill the brief does not claim [I]. |
| Conflict | **High** on the employer's cloud: the founder would be reducing the employer's revenue and possibly advising the employer's own accounts. **Medium** on a rival cloud: still the same industry, and insider pricing knowledge is transferable. Israeli case law treats using the employer's customers, business relationships or time as a breach of loyalty, and senior staff owe a heightened duty: https://www.afiklaw.com/caselaw/20790/19 · https://www.mondaq.com/Employment-and-HR/585426/Employer-Awarded-Damages-For-Employee-Breach-Of-Trust-And-Bad-Faith |
| Customers for $1k net | 2-3 at a ~20% share (startups with ~$20k/mo bills) [I] |
| Automation | ~50-60% (bill ingestion, anomaly reports, recommendations) [I] |
| Human work | Read-only IAM onboarding, engineering changes or persuading the client's engineers, trust building |
| Failure reasons | Free resellers and partners; one-off savings, so clients churn after month 1-3; savings disputes; conflict of interest |
| Viability / confidence | **3.5 / M** |

## (b) Cloud-marketplace listing and operations for small ISVs

**Buyer:** a B2B SaaS company selling to enterprises that want to buy through AWS, Azure or GCP Marketplace and spend down their cloud commitments.

**What buyers pay today [E]:**
- Tackle: Cloud GTM platform "starts at $22,500 + implementation per listing"; Accelerate package $10,000/yr; Vendr median $32,464/yr (range $12,250-94,724); TrustRadius mentions a $0 option for qualified startups: https://aws.amazon.com/marketplace/pp/prodview-cfofnlysi75ug · https://go.tackle.io/tackle-accelerate.html · https://www.vendr.com/marketplace/tackle-io · https://www.trustradius.com/compare-products/tackle-io
- Labra: Starter tier free (limited time) up to $100k of marketplace revenue on one listing: https://aws.amazon.com/marketplace/pp/prodview-mgbo45xvjcga4
- Suger: custom pricing; a "Professional" plan for early-stage companies: https://toolradar.com/tools/suger/pricing
- Clazar: says listing itself is free and AWS takes its cut only on transactions: https://clazar.io/blog/aws-marketplace-fees
- Service providers: VeUP lists and activates SaaS products "in four weeks, for free"; OpsGuru and CONNACT sell listing services; one service listing shows a fixed $4,500 price: https://aws.amazon.com/marketplace/pp/prodview-oidofjejm6dye (and related listings in search results)
- AWS fee: 3% for SaaS public offers and for private offers under $1M: https://docs.aws.amazon.com/marketplace/latest/userguide/listing-fees.html

**Willingness to pay:** I found no Upwork job posts specifically for marketplace listing work (searches returned none). The evidence for paid demand is the Tackle/Suger/Labra pricing, which targets ISVs that already have enterprise deal flow [E/I].

| Field | Value |
|---|---|
| Founder fit | Strong on knowing marketplace and co-sell mechanics. Weak on the SaaS metering/API integration that listings require [I]. |
| Conflict | **High** on the employer's marketplace: the founder would act as a seller-side intermediary toward their own employer, and insider knowledge of private offers and co-sell is exactly what the employer pays them for. **Med-High** on rival marketplaces. |
| Customers for $1k net | 2 at ~$500-750/mo ops retainers, or ~1 listing project per month at $1-4.5k [I] |
| Automation | ~40% (listing copy, private-offer paperwork, ACE pipeline entry) [I] |
| Human work | Partner Central admin, coordinating integration engineering, deal desk |
| Failure reasons | Free tiers (Labra, VeUP, Tackle $0 for startups); few small ISVs close marketplace deals, so most churn; AWS's agentic co-sell tooling shrinks the operations work (https://aws.amazon.com/blogs/apn/sell-smarter-with-aws/); conflict of interest |
| Viability / confidence | **3 / M** |

## (c) Navigating startup credits and partner programmes, as a service

**Programmes (official) [E]:**
- AWS Activate: Founders $1k; Portfolio up to $100k or $200k depending on the page (needs a provider Org ID, pre-Series B). Providers "must not position Activate Credits as a guaranteed benefit": https://aws.amazon.com/activate/portfolio-detail/requirements/ · https://aws.amazon.com/startups/credits
- Google for Startups Cloud Program: up to $350k for AI-first, VC-backed startups. Credits "cannot be shared, split, or resold": https://cloud.google.com/startup/ai · https://cloud.google.com/startup/faq
- Microsoft for Startups: Founders Hub retired July 2025; the largest credits now need an investor referral: https://learn.microsoft.com/en-us/startups/changes-microsoft-for-startups · https://www.techradar.com/pro/microsoft-pulls-program-that-gave-generous-azure-boost-to-ai-startups
- Well-Architected review: partners offer the review free or fee-offset, with $5k AWS credits if ~45% of high-risk findings are fixed: e.g. https://aws.amazon.com/marketplace/pp/prodview-o57rovr6alsrc

**Who already does it [E]:** Cloudvisor (claims 2,000+ clients and $20M+ in credits, free, funded by resale): https://cloudvisor.co/free-aws-credits/ · Spendbase ("up to $100k" in credits, paid via a 25% share of savings): https://www.spendbase.co/aws-credits/ · DoiT (architects at no extra cost): https://startuplithuania.com/partners-offers/doit/ · also VCs and accelerators, which hand out Org IDs themselves.

**[I]** Credits are a one-time event and the market already prices the service at $0 (a reseller lead magnet). There is no recurring $500-2,000/mo fee.

| Field | Value |
|---|---|
| Founder fit | Highest of the four on paper. That is exactly the problem. |
| Conflict | **High**: it monetises insider knowledge of the employer's own programmes, and it could breach programme rules on positioning, sharing or reselling credits |
| Customers for $1k net | Not achievable as a recurring fee; would need roughly 2-4 one-off success fees per month [I] |
| Automation | ~70% (eligibility checks, application drafts) [I] |
| Failure reasons | Free competitors; one-off events; programme rule changes (e.g. Microsoft 2025); employer conflict |
| Viability / confidence | **2 / M** |

## (d) Other recurring cloud-adjacent tasks

**(d1) Fractional DevOps / cloud ops retainer [E]:** Retainers of $2k-8k/mo are typical (vendor guides); a Contra listing offers $2,000/mo for up to 40 hours of AWS work; GoFractional puts senior DevOps at $6.7-11.2k/mo: https://cloudhousetechnologies.com/blog/devops-support-pricing-cost-guide-2026 · https://contra.com/s/QlBM6lbb-launch-and-scale-your-saas-on-aws-deploy-monitor-cut-costs · https://www.gofractional.com/insights/rates/devops-architect . Real budgets exist, but the work requires hands-on engineering, which an account manager's background does not supply, and it is mostly human work (~30% automatable) [I]. **Viability 3 for this founder, conflict Medium, confidence M.**

**(d2) Cloud-resale (Azure CSP / Pax8) billing reconciliation for small MSPs [E]:** MSPs with 50+ tenants get reconciliation files with "hundreds of thousands of usage entries". Unreconciled Azure is called a major source of revenue leakage; MSPs struggle to see their Azure margin after the NCE change: https://www.cloudbolt.io/azure-expert-msp/azure-csp-billing/ · https://www.meetgradient.com/resources/why-azure-billing-is-the-msp-revenue-gap-nobody-is-talking-about · https://techcommunity.microsoft.com/discussions/cloudservicesproviderspartners/direct-csp-azure-margin/4090267/replies/4093937 . Software exists (Gradient, Work365, MSPbots Pax8 app), but **I found no price for an outsourced reconciliation service** and no job posts. [I] Billing knowledge is the founder's strongest fit here, and the work is ~70% automatable (CSV matching and margin reports). Monthly work is genuinely recurring. A plausible price is $300-800/mo per MSP, so about 2-4 MSPs would reach $1k (unverified). Risks: software at a lower price, MSPs doing it in their PSA tool, and Microsoft-side conflict if the employer is Microsoft. **Viability 4, conflict Medium (High if Microsoft), confidence L.**

---

## Bottom line
- In this slice the founder's advantage is real but **not saleable at $500-2,000/mo to small startups**: vendors and resellers already provide it free, and it collides with the employer.
- The only lead worth a cheap test is **(d2) MSP resale billing reconciliation**, and only if the founder's employer is not that cloud's vendor. Its key unknown, whether any MSP pays a human for it, is unverified.
- Before any of this, the employment contract must be checked with an Israeli employment lawyer. That check is a prerequisite, not a formality.
