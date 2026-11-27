# Finalist 4: "SOC 2 Lite" (policy pack + AI-answered security questionnaires + trust page), $99-299/mo
Date: 2026-11-27. Method: WebSearch summaries plus one failed fetch (trycomp.ai not reachable from this session). No Reddit/HN threads were retrieved directly. Nothing was tested with real customers.
Labels: EVIDENCE = sourced (URL, confidence). ESTIMATE = my assumption. Most price sources are competitor/vendor blogs, so treat as directional.

## 1. Who pays, and for what
- Customer (inference, medium): 2-20 person B2B SaaS/AI startups whose prospects send security questionnaires or ask "do you have SOC 2?" before signing. Buyer is the founder/CTO.
- Problem (evidence, medium): Many buyers proceed without a SOC 2 report if given compensating evidence (questionnaire, pen-test summary, policies, dated roadmap); some treat SOC 2 as a hard gate. https://secureframe.com/blog/soc-2-vs-security-questionnaires.md , https://soc2auditors.org/guides/is-soc-2-worth-it-for-pre-seed-startups/ (both vendor/competitor sources). A SOC 2 report does not remove questionnaires: most firms still answer them for larger buyers. https://sprinto.com/blog/security-questionnaires-for-startups/
- Interest vs willingness to pay: there is evidence the pain exists (vendors build whole products around it). There is NO direct evidence that a startup will pay $99-299/mo to a non-audited provider. Founders' own posts (Indie Hackers "soc2 as a solo founder", a Tildes thread where one poster said Drata/Vanta quoted $16k) show price sensitivity, but I only saw search snippets, not the posts. https://www.indiehackers.com/post/soc2-as-a-solo-founder-868b173ed4 , https://tildes.net/~tech/1ipy/data_security_help_soc2ish (confidence low-medium).

## 2. How it is solved today and what they pay
| Option | Price (source) | Confidence |
|---|---|---|
| Vanta | Unpublished; third-party est. ~$10k-$20k/yr platform, audit extra (~$12k example); renewals reportedly 30-50% higher | https://soc2auditors.org/insights/vanta-pricing/ medium-low |
| Secureframe/Drata | From ~$7.5k/yr (phase 1 note; unverified) | low-medium |
| Oneleet | est. $12k-$30k/yr incl. audit | https://www.complyjet.com/blog/oneleet-pricing-exposed low (competitor) |
| ComplyJet | "from $5,000/yr" with bundled questionnaire automation | https://www.complyjet.com/blog/best-security-questionnaire-automation low (self-promo) |
| Comp AI (open-source), Delve | Comp AI: no published price on G2; Delve: no price found | low |
| Questionnaire tools: Conveyor | usage-based, entry paid ~ $9,600/yr; free tier excludes questionnaire automation | https://www.conveyor.com/pricing , G2 summary; medium-low |
| Vendict | 12-month contracts; $30k and $50k tiers listed; entry tier 60 questionnaires/yr | AWS Marketplace listing; medium |
| Vanta questionnaire add-on | paid add-on, volume-capped | complyjet review; low |
| Free/cheap: UpGuard Trust Exchange free (1 import/mo, 1 trust center); Sprinto 5 free questionnaires | | vendor pages via search; low-medium |
| vCISO | startup tier est. $1.5k-$5k/mo; $200-400/hr | https://mentorcruise.com/fractional-ciso/ , https://www.startupdefense.io/blog/what-is-a-vciso (vendor blogs) low-medium |
| DIY templates | $9.99 (pre-filled questionnaire pack), $27, $147-$249, $599 toolkits; free TSC-mapped sets exist | search listings; low |
Read: the $99-299/mo band sits in a real gap between $10-20 template packs and $5k+/yr platforms, BUT it is squeezed from both sides: one-time template packs are very cheap, and Vanta/Secureframe/Sprinto/UpGuard bundle or give away questionnaire AI. Also Delve's collapse shows buyers now distrust "fast/cheap compliance". Everything cheaper than ~$5k/yr is crowded.

## 3. Competitors and differentiation
- Direct: ComplyJet (flat from $5k/yr), Comp AI, Sprinto, UpGuard free tier, Conveyor/Vendict (upmarket), plus template sellers.
- Differentiation (inference): month-to-month, public price, no audit-platform integrations; "answer bank + policies + trust page that you own"; honest "readiness, not attestation" positioning. Weak moat: any AI tool can do the drafting; the differentiator is price and trust, not technology.
- Risk of AI-generated compliance claims (evidence): Delve allegations (disputed, unproven; fabricated evidence and auditor rubber-stamping, 493 of 494 reports reportedly near identical) have made buyers wary of cheap compliance. https://www.iansresearch.com/resources/all-blogs/post/security-blog/2026/03/30/delve-allegations-expose-weak-points-in-modern-compliance , https://techcrunch.com/2026/03/23/insight-partners-scrubs-investment-post-amid-fake-compliance-allegations/ (medium, allegations). Implication: a startup answering questionnaires with AI-written claims about controls it does not run creates misrepresentation liability for the customer and reputational/legal exposure for us. Answers must be grounded in what the customer actually does (intake interview + evidence), never generic "yes".

## 4. First 10 customers (all ESTIMATES, untested)
- Channels: (a) cold email/LinkedIn to founders of seed-stage B2B SaaS found via YC/Product Hunt/job-board lists, 2-3 personalized messages/day per agent; (b) SEO pages "answer [SIG Lite / CAIQ / HECVAT] without SOC 2" (slow, 3-6 months); (c) Indie Hackers/Reddit r/SaaS/r/startups helpful answers; (d) partnerships with fractional CTOs/dev agencies; (e) free "questionnaire teardown" lead magnet.
- Cost: mostly time; ~$50-150/mo for email/enrichment tools. Estimated cold reply 2-4%, reply-to-call 25%, call-to-paid 20-30% => roughly 1 paid per 200-400 contacted. 10 customers needs ~2,000-4,000 contacts over 3-6 months. (ESTIMATE; no benchmark found.)
- Timing pain: the buyer needs help the week a questionnaire arrives; this suggests one-off per-questionnaire pricing ($99-199) converts better than a subscription, with upsell. Churn will likely be high once the deal closes (estimate 6-10%/mo).

## 5. Pricing and customers for $1,000 net
- Suggested: $99 (policies + trust page + 2 questionnaires/mo), $199 (unlimited questionnaires, quarterly refresh), $299 (+ monthly call). Blended ~$149 (ESTIMATE).
- Break-even maths: contribution/customer ≈ $149 - $6 LLM - ~$5 Stripe ≈ $138. Fixed+marketing ≈ $500. Customers needed for $1,000 net ≈ (1,000+500)/138 ≈ 11 at $149; ~16 at $99; ~8 at $249.

## 6. Itemized monthly operating expenses (ESTIMATES)
| Item | $/mo |
|---|---|
| Professional liability/E&O + cyber insurance (quote needed) | 100-250 |
| LLM API (about 3-10 questionnaires/customer) | 4-10 per customer |
| Hosting/app/DB/domain/email | 30-60 |
| Payment fees (~2.9%+$0.30) | ~5 per customer |
| Outreach/CRM/enrichment tools | 50-150 |
| Support desk/e-sign/docs | 20-50 |
| Part-time human security reviewer (spot QA, 2-6 h at ~$100/h) | 200-600 (optional at small scale) |
| Legal (ToS/disclaimers, one-off, amortized) | ~50 |
| Founder time | not costed; see below |

## 7. Automatable share
- ~75-85% of drafting/delivery is automatable: policy generation from an intake form, matching questionnaires to a per-customer answer bank, formatting, trust-page generation, billing, onboarding, outreach.
- Remaining human work (~5-10 h/wk at 15 customers, ESTIMATE): verifying answers against reality (pen tests, MFA, backups), responding to buyer follow-ups, edge-case questionnaires, sales calls (conversion is trust-driven), liability decisions, refund/dispute handling. Legal/accuracy sign-off should not be fully delegated to agents.

## 8. Scenarios (monthly, steady state, ESTIMATES; founder time uncosted)
| | Conservative | Realistic | Optimistic |
|---|---|---|---|
| Customers | 8 | 15 | 30 |
| Avg price | $129 | $149 | $169 |
| Revenue | $1,032 | $2,235 | $5,070 |
| Insurance + tools + hosting (fixed) | 350 | 400 | 450 |
| LLM | 64 | 90 | 240 |
| Payment fees | 42 | 80 | 170 |
| Marketing/outreach | 0 | 150 | 400 |
| Human reviewer | 0 | 0 | 600 |
| Total expenses | 456 | 720 | 1,860 |
| NET profit | ~$576 | ~$1,515 | ~$3,210 |
Assumptions: Conservative = bootstrapped, minimal insurance, slow growth, still below target; Realistic = ~10 months of outreach at the funnel above with churn offset by new adds; Optimistic = SEO + partner referrals work. Reaching even 15 steady customers with 6-10% monthly churn needs ~1-2 new customers/mo, i.e. ongoing acquisition effort.

## 9. Top failure reasons
1. Buyers who need compliance want an actual SOC 2 report; a non-audited pack satisfies only a subset of prospects (evidence of conditional acceptance only, vendor sources).
2. Free/bundled questionnaire AI from Vanta/Sprinto/UpGuard/Secureframe and $10-250 template packs cap willingness to pay.
3. Need is episodic (deal-driven), so subscription churn is high.
4. Liability from inaccurate AI answers and post-Delve trust damage.
5. Cold-outreach CAC higher than estimated; B2B founders are hard to reach and wary.
6. Small ceiling: once a customer gets SOC 2 they leave (graduation churn).

## 10. Must test with real customers before any build
- Will 10 startups that recently received a questionnaire pay $149 for answers delivered in 48 h (pre-sell by invoice)? Per-questionnaire price vs subscription?
- Do their prospects accept our output? Ask 5 buyer security teams.
- Reply/conversion rates of the cold funnel (run 300 emails).
- Insurer quote and ToS wording for E&O.
- Verify Vanta/Secureframe/Sprinto/ComplyJet current prices and free tiers on their own sites (all figures here are third-party).
- Whether a human reviewer is needed on every answer.

## Verdict: 5/10
Real gap and plausible $1k net at ~11-15 customers, but crowded, episodic demand, accuracy/liability risk, and only secondhand evidence of willingness to pay. Worth a cheap pre-sell test, not a build.
