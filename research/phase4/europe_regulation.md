# Phase 4 slice: new European obligations as fresh SMB budgets

Discovery only. No code, no spend. Research date: 2026-11-28. Founder details were not used in any search.
Evidence tags: **[E]** = a cited source says it; **[I]** = my inference; **[?]** = sources conflict or are unverified.
Most sources are vendor blogs or law-firm alerts, not primary legal texts. Check the Official Journal or national texts before relying on a date.

Blocked hosts: none. All searches returned results and no fetch was refused.

## Bottom line

The omnibus packages cut most of the "new budget" thesis. In 2026 the EU **delayed AI Act high-risk duties** and **gutted CSRD scope, capping what can be asked of suppliers**. NIS2, DORA and CRA put the legal duty on the regulated entity or the manufacturer. Small vendors feel them as questionnaires and contract clauses. That is the same deal-driven, questionnaire-answering work as the "SOC 2 lite" idea in REPORT.md, which scored 3.5–5. E-invoicing is real and has firm dates, but cheap software and accountants absorb it. The only budgets that look recurring at $500–2,000/month are accessibility monitoring retainers and possibly a per-deal EU questionnaire desk. Both have strong competitors and real liability. **No idea in this slice scores above 4/10.**

## Ranked summary

| # | Idea | Recurring? | Price evidence | Est. customers for $1k net | Automation % [I] | Conflict risk | Viability | Confidence |
|---|---|---|---|---|---|---|---|---|
| 1 | EAA accessibility monitoring retainer (EU-facing B2C e-commerce, incl. Israeli D2C brands) | Yes (monthly scans + quarterly manual review) | €500–2,000/mo retainer, audit from €2,500 (one vendor page); audits $1,250–2,750 per asset | 2–3 at ~€500/mo | 50–60 | Low | 4 | Low–Med |
| 2 | "EU buyer questionnaire desk" for Israeli B2B SaaS (NIS2 / DORA / AI Act sections of security reviews) | Per deal, irregular | In-house cost $1,000–2,000 per response (vendor estimate); SecurityPal overage $200–500+ per questionnaire | 3–5 on a retainer, or ~5–8 questionnaires/mo | 60–70 | **Med–High** (DORA/NIS2 questions are about cloud subcontractors) | 3 | Med |
| 3 | AI Act readiness + Art. 4 AI-literacy pack with annual refresh | Mostly one-off; small annual refresh | €1,500 literacy pack; €997 SaaS audit; €9,900 sprint; e-learning €20–50 per learner | Needs ~1 new client/mo (not recurring) | 60 | Low | 3 | Med |
| 4 | DORA ICT-provider readiness (contract addenda, register data, sub-outsourcing map) for small vendors to EU financial firms | One-off per bank, plus updates | No fixed-price pack found; Big-4 scope pages only | n/a | 40 | **High** | 2 | Med |
| 5 | E-invoicing onboarding (FR/BE/DE Peppol and PA setup) for Israeli companies with EU entities | One-off setup | No consultant pricing found; platforms and accountants bundle it | n/a | 50 | Low | 2 | Med |
| 6 | CRA vulnerability-reporting process / SBOM setup for small device or software makers | One-off + incident-driven | No pricing found | n/a | 40 | Low–Med | 2 | Low–Med |
| 7 | VSME / supplier ESG questionnaire service | Annual | No published fees; SGS is quote-only; free VSME tool exists | n/a | 60 | Low | 2 | Med |

## Regulation status (verified as far as sources allow)

### EU AI Act
- **[E]** The Digital Omnibus on AI was published as Regulation (EU) 2026/1744 and entered into force on 27 July 2026. Stand-alone Annex III high-risk systems move to **2 Dec 2027**. Systems embedded in Annex I products move to **Aug 2028**. ([White & Case](https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act), [FPF](https://fpf.org/blog/the-ai-act-implementation-timeline-what-changes-under-the-ai-omnibus), [Cooley](https://cdp.cooley.com/digital-ai-omnibus-delays-key-deadlines-introduces-new-rules/))
- **[E]** The Art. 4 AI-literacy duty was softened from "ensure a sufficient level" to adopting measures that support AI literacy. ([Garrigues](https://www.garrigues.com/en_GB/garrigues-digital/ai-digital-omnibus-regulation-has-been-published-redefining-deadlines-and))
- **[?]** Sources conflict on transition dates for existing systems (Dec 2026 vs Dec 2030). ([Lewis Silkin](https://lewissilkin.com/insights/2026/07/09/council-of-the-eu-gives-ai-omnibus-final-green-light-102nbb1), [ictrecht](https://www.ictrecht.nl/en/blog/de-digitale-omnibus-voor-ai-is-er-wat-verandert-er-nu-écht))
- **[E]** Israeli law firms say the Act reaches Israeli providers and marketers, and describe the delay as a preparation window. ([Barnea Jaffa Lande via JDSupra](https://www.jdsupra.com/legalnews/proposed-changes-to-the-eu-ai-act-9957868/))
- **Who is newly obliged:** providers and deployers of AI used in the EU. Article 50 transparency rules (chatbots, generated content) are the near-term duty for most SaaS. High-risk work arrives in late 2027.

### NIS2
- **[E]** About two-thirds of member states have transposed. Germany's law has applied since 6 Dec 2025, and some states were referred to the Court of Justice (as of 2026). ([KnowBe4](https://blog.knowbe4.com/nis2-part-one-why-your-nis2-supply-chain-strategy-is-already-falling-short))
- **[E]** The Commission itself says NIS2 produced "burdensome and inconsistent supplier questionnaires" that cascade down the chain. Its Jan 2026 package proposes standard supplier due diligence, which would *reduce* this work (proposal only). (same source, [McDermott](https://www.mwe.com/?p=352353))
- **[E]** The duty binds in-scope entities. Suppliers receive it through contracts. ([DLA Piper](https://www.dlapiper.com/insights/publications/2025/12/nis2-directive-explained-part-3-supply-chain-security))
- **[E]** German IT providers report NIS2 questionnaires as standard in tenders, even for indirectly affected Mittelstand suppliers. ([Hagel IT](https://www.hagel-it.de/it-sicherheit/nis2-praxis-nach-12-monaten))
- **Pricing [E]:** €3,900 fixed applicability opinion ([SRD Rechtsanwälte](https://www.srd-rechtsanwaelte.de/nis2-anwendbarkeit-pruefen)); day rates €1,000–2,000 and SME totals of €20–60k ([SECJUR](https://www.secjur.com/blog/nis2-kosten)); Luxembourg subsidises €3k–25k NIS2 projects ([guichet.lu](https://guichet.public.lu/de/entreprises/financement-aides/regime-sme-packages/soutien-pme/sme-package-cybersecurity.html)).

### DORA
- **[E]** In force since Jan 2025. Financial entities hold the register of information and Art. 30 contract terms. Sub-outsourcing that supports critical functions needs flow-down. ([AFM](https://www.afm.nl/en/sector/themas/belangrijke-europese-wet--en-regelgeving/dora/derde-aanbieders), [CMS](https://cms.law/en/int/publication/digital-operational-resilience-act-dora-regulation-guide/ict-tpps-third-party-service-providers))
- **[E]** Israeli ICT providers are hit directly if designated critical, otherwise through contracts. ([Barnea Jaffa Lande](https://barlaw.co.il/?p=51716))
- **[I]** Hyperscalers sit at the centre of DORA sub-outsourcing chains. Advising vendors on how to describe or negotiate their cloud layer is the highest conflict risk in this slice.

### European Accessibility Act (EAA)
- **[E]** Has applied since 28 June 2025. In Germany (BFSG), fines run up to €100k, competitors and associations send unfair-competition warning letters, and market surveillance is ramping up. ([Taylor Wessing](https://www.taylorwessing.com/en/insights-and-events/insights/2026/06/the-eaa-and-bfsg-recap-and-update), [MoFo](https://www.mofo.com/resources/insights/250630-german-accessibility-act-comes-into-force))
- **[E]** Sweden is running systematic e-commerce inspections. ([Ergomania](https://ergomania.eu/grace-period-is-over-eaa-audits-2026-learnings/))
- **[E]** Micro-enterprises (<10 staff and ≤€2M) are exempt for services. Pure B2B services are largely out of scope. A self-serve checkout open to consumers may bring a SaaS into scope. ([Taylor Wessing exemptions](https://www.taylorwessing.com/en/interface/2025/accessibility/key-eu-accessibility-act-exemptions-and-the-challenges-they-pose), [BuildMVPFast](https://www.buildmvpfast.com/blog/european-accessibility-act-saas-decision-tree-2026))
- **Pricing [E]:** audits $1,250–2,750 per digital asset ([Accessible.org](https://accessible.org/eaa-compliance-cost/)); monitoring retainer €500–2,000/mo (one vendor landing page, [complytiq](https://complytiq.pages.dev/), weak evidence).
- **Competitors:** AudioEye, Level Access, UsableNet, Siteimprove, Eye-Able, and Israeli overlay vendors (e.g. accessiBe, UserWay) [I: well-known, not re-verified here].

### Cyber Resilience Act (CRA)
- **[E]** Reporting of actively exploited vulnerabilities and severe incidents has applied since **11 Sep 2026** through ENISA's Single Reporting Platform, and covers legacy products. Full requirements apply from **11 Dec 2027**. ([ENISA](https://www.enisa.europa.eu/news/the-cra-single-reporting-platform-is-launched), [Commission](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting))
- **Who:** manufacturers of products with digital elements (devices, installable software). Pure SaaS is mostly out [I].
- **[I]** The work is event-driven (24h/72h reports), and a missed report sits with the manufacturer. That is a poor fit for a part-time solo operator.

### E-invoicing
- **[E]** Belgium: B2B Peppol mandatory since 1 Jan 2026. ([EC eInvoicing Belgium](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eInvoicing%2Bin%2BBelgium), [Deloitte BE](https://www.deloitte.com/be/en/services/tax/blogs/tax-legal-pulse/belgium-peppol-mandate-what-changes-for-smes.html))
- **[E]** France: all firms must receive from 1 Sep 2026 through an approved platform ("plateforme agréée"). SMEs and micro-firms must issue from 1 Sep 2027. ([service-public.fr](https://entreprendre.service-public.gouv.fr/actualites/A18953?lang=en))
- **[E]** Germany: receiving required since 2025. Issuing from 1 Jan 2027 for turnover >€800k, and for all from 1 Jan 2028. ([EC eInvoicing Germany](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eInvoicing%2Bin%2BGermany))
- **[E]** ViDA cross-border digital reporting starts 1 Jul 2030. ([Forvis Mazars](https://www.forvismazars.com/de/en/services/tax/global-indirect-tax-value-added-tax-and-customs/germany-vat-in-the-digital-age-vida))
- **[I]** Accounting software and Peppol access points are cheap and bundled, so the residual consulting is one-off and belongs to accountants.

### CSRD / VSME
- **[E]** Omnibus I was agreed in Dec 2025. CSRD now applies only above 1,000 employees and €450M turnover. Companies under 1,000 employees are "protected" and can refuse data requests beyond VSME. ([A&O Shearman](https://www.aoshearman.com/en/insights/agreement-on-the-csrd-cs3d-omnibus-package-key-changes-and-implications), [MoFo](https://mofo.com/resources/insights/251222-eu-sustainability-omnibus-i-detailed-omnibus), [De Brauw](https://www.debrauw.com/articles/omnibus-now-final-agreement-reached-on-directive-amending-csrd-and-csddd))
- **[E]** No published VSME service fees were found. SGS is quote-only, and a free VSME tool exists. ([SGS](https://www.sgs.com/en/services/vsme-services), [Capterra VSME Reporter](https://www.capterra.co.uk/software/1092283/VSME-Reporter))
- **[I]** The flow-down budget is shrinking by law. This is dead as a new budget.

## Idea detail

### 1. EAA accessibility monitoring retainer — viability 4/10, confidence Low–Med
- **Buyer:** EU-facing B2C webshops and consumer apps with 10+ staff. Israeli D2C or e-commerce brands selling into Germany, France or Sweden are reachable in Hebrew.
- **Work:** an initial audit (one-off, €1.5–3k), then monthly automated scans (axe or Pa11y class), a quarterly manual WCAG 2.1/2.2 spot-check, an accessibility-statement update and remediation tickets for the client's developers.
- **AI-assisted delivery [I]:** scanners plus an LLM to triage and write tickets and statements. About 50–60% automated. The human does keyboard and screen-reader checks, sign-off, and client calls.
- **Customers for $1k net [I]:** 2–3 at €500/mo after tooling.
- **Evidence buyers pay now:** German warning letters and Swedish inspections [E]. Retainer pricing comes from one weak vendor page [E-weak]. No job posts were found asking for this exact retainer.
- **Liability:** high-ish. A client receives a warning letter despite the "monitoring". Never claim "compliant". Needs E&O insurance and careful wording [I].
- **Conflict:** low. It is unrelated to cloud buying.
- **Failure reasons:** overlay vendors sell "compliance" for ~$50/mo; manual audit skill takes time to learn; churn once the client feels safe; micro and B2B exemptions shrink the market.

### 2. EU buyer questionnaire desk for Israeli B2B SaaS — viability 3/10, confidence Med
- **Buyer:** Israeli SaaS (Series A–C) selling to EU banks, insurers or NIS2 entities. They receive DORA/NIS2/AI Act questionnaires and contract addenda.
- **Work:** draft answers from the client's existing SOC 2/ISO evidence, maintain an answer library and track addenda.
- **Evidence:** the Commission confirms questionnaire overload [E]. In-house cost is $1–2k per response (vendor estimate) [E]. SecurityPal is a funded competitor (median $33k/yr per Vendr), and Conveyor, HyperComply and Vanta AI automate it [E].
- **Why only 3:** same economics as the rejected "SOC 2 lite" (REPORT.md). The Commission's proposed standard questionnaires would also erode demand.
- **Conflict: Med–High.** Answers on sub-outsourcing, exit plans and data location describe the client's cloud provider (possibly the employer or a rival), and the clients may be employer accounts.
- **Liability:** misstatements in a bank's due diligence.
- **Automation [I]:** 60–70%.

### 3. AI Act readiness + AI-literacy pack — viability 3/10, confidence Med
- **Pricing [E]:** €1,500 literacy pack ([Silamin](https://silamin-dev.pages.dev/)); €997 SaaS audit (Disclos, [G2](https://www.g2.com/sellers/disclos)); e-learning €19.90–49.90 per learner ([Flane](https://www.flane.de/en/ai-competence-training-compact)); Upwork fixed packages from about $200 and $30–100/h ([Upwork](https://www.upwork.com/services/product/consulting-hr-an-eu-ai-act-article-50-and-gdpr-audit-for-your-ai-chatbot-2094543909488334721)); deployer SME year-one budget €5–25k (single-author estimate, [aiactblog.nl](https://www.aiactblog.nl/en/posts/what-does-eu-ai-act-compliance-cost-realistic-numbers)).
- **Why only 3:** mostly one-off. The literacy duty was softened, and high-risk work was pushed to Dec 2027, which shrinks 2026–27 urgency. Hebrew-language delivery to Israeli AI startups is a small edge [I].
- **Recurring hook (weak) [I]:** an annual AI-inventory refresh and new-hire literacy, about €100–200/mo per client, so you would need 5–10 clients.
- **Variant:** acting as an Art. 22 authorised representative is genuinely recurring at €2,040/yr ([Prighter](https://prighter.com/pricing.md)) or $1,999/yr ([AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-o7hjrbsuitski)). It requires an EU establishment and legal mandate, so it is **not feasible** for an Israel-based solo operator.

### 4–7. DORA vendor readiness, e-invoicing onboarding, CRA reporting, VSME — viability 2/10
- **DORA:** contract and register work is lawyer territory, with no fixed-price market found, and the highest employer conflict.
- **E-invoicing:** one-off and commoditised. Accountants and ERPs own the relationship.
- **CRA:** 24h incident duty and manufacturer liability, and pure SaaS is mostly out of scope.
- **VSME:** demand was legally capped by Omnibus I.

## Gaps / unverified
- No primary-source check of the AI Omnibus text for transition dates.
- No first-hand job post for any monthly retainer in this slice.
- Accessibility retainer pricing rests on one weak page.
- The exact Official Journal date for CSRD Omnibus I was not confirmed.
- Competitor names for accessibility overlays come from memory, not re-verified.
