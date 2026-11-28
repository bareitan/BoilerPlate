# Phase 5: Small software products sold through app stores and marketplaces

Scope: a small product that users find by searching inside a store. Nothing cloud-related. This was desk research only, on 2026-11-28. Nothing was built and no money was spent.
**Method limits:** only web-search snippets were available. Page fetches were blocked in this session (barn2.com and dev.to would not resolve), so no listing page was opened directly. Every figure below is quoted from a search snippet and should be re-checked on the live page before any decision.
Labels: **[E]** = evidence (the source is given), **[I]** = my inference, **[K]** = general platform knowledge that was not re-verified in this round.

---

## Ranked summary

| Rank | Channel | Viability (1-10) | Confidence | Hours/week after setup [I] | One-line reason |
|---|---|---|---|---|---|
| 1 | Shopify App Store (Israel/Hebrew or EU-compliance niche) | **6** | Medium | 3-6 | Paid niche apps with Israeli-only installs exist. Shopify takes 0% of the first $1M. Support is the main risk. |
| 2 | Google Workspace Marketplace (Sheets/Docs/Gmail add-ons) | **5.5** | Low-Med | 2-4 | Solo add-ons have reached $1.6k-9k MRR with no marketing. Store search is weak, and the security review is a cost if restricted scopes are needed. |
| 3 | WordPress.org freemium / WooCommerce plugins | **5** | Low-Med | 3-6 | Free plugins in the directory feed paid upgrades. The Israeli invoicing niche is already served by the invoicing vendors themselves. The support forum is public and expected. |
| 4 | Chrome Web Store extensions | **4** | Medium | 1-3 | Cheap to build and maintain, but most extensions earn $0. Hebrew RTL fixers are crowded and free. Most traffic comes from Google search, not the store. |
| 5 | Mobile utility apps (iOS/Android) | **3.5** | Medium | 2-5 | Only 17-19% of new subscription apps reach $1k MRR within 2 years. AI-built apps face extra review scrutiny. |
| 6 | Telegram bots (Stars) | **3** | Low | 1-3 | Low friction, but about $0.013 per Star. No verified solo revenue data was found. |
| 7 | Figma / Canva plugins | **2** | Medium | — | Figma is reportedly not approving new paid sellers. Canva's paid program is invite-only ("select developers"). |
| 8 | WhatsApp bots | **2** | Medium | — | Meta charges per message (since July 2025), requires business verification, and has no store discovery. |
| 9 | Zapier / Make apps | **1** | Medium | — | There is no revenue share for app makers. It only works as a distribution add-on to an existing product. |

---

## 1. Shopify App Store — viability 6/10, confidence medium

**Evidence that small products reach $1k+/month**
- [E] **Sense RTL: עברית** (Hebrew translation and RTL layout). StoreLeads shows about **1,460 installed stores**, **95.4% of them in Israel**, with installs up 104.5% year over year. That report was last updated Dec 2024. Price is $7.75/mo, or $14.75 for Pro, which adds Israeli postcode detection. Review counts differ by source (81 on the Shopify page, 222 on StoreLeads). https://storeleads.app/reports/shopify/app/sense-rtl , https://apps.shopify.com/sense-rtl
  - [I] Even if only 30-50% of those installs pay about $8, that is roughly **$3.5k-5.8k MRR** from an Israel-only niche. The paying share is unknown.
- [E] **RTL Master: עברית / عربي** has a 4.9 rating from 53 reviews (other pages show 105). **RTL King** has 2.3 from 3 reviews at $3.95, which shows a weak entrant can sit in the same niche. https://apps.shopify.com/rtlmaster/reviews , https://apps.shopify.com/rtl-king-1
- [E] **Shabbat Mode** (closes the store on Shabbat and Jewish holidays using the Hebcal API) costs $7-10/mo. One reviewer has used it for 5 years. Competitors: Shabbify (free), Shabbat & Store Availability ($4.90, no reviews), Shabbat Shalom (free), Shabbosmode (free). https://apps.shopify.com/shabbat-mode
  - [I] The niche is real but now crowded with free apps, so a new entrant would have to compete on price.
- [E] Flippa listings: "Shopify app with 600 installs, 4.9 stars, **$4.2k MRR at 97% margins**" (a seller claim, sale status unknown) https://flippa.com/12078539 . A **SOLD** portfolio of 11 apps at **$534/mo profit, 1.8x multiple** https://flippa.com (search snippet).
- [E] Israeli invoicing apps on Shopify: **morning/Green Invoice** ($396-1,188/yr, no reviews, built by the vendor) https://apps.shopify.com/green-invoice ; **iCount Invoices** (free, built by the vendor) https://apps.shopify.com/icount-invoices . HulkApps sells paid setup help for iCount, which suggests friction. [I] Because the invoicing vendors ship their own connectors, a third-party invoicing app has little room.
- [E] Israel's **allocation-number (מספר הקצאה) threshold fell to NIS 5,000 on June 1, 2026**. Earlier steps were NIS 20k in 2025 and NIS 10k in Jan 2026. It applies to B2B only. https://www.vatupdate.com/2026/06/20/israel-tightens-real-time-invoice-validation-with-lower-threshold-requirement/ , https://kpmg.com/us/en/taxnewsflash/news/2025/12/tnf-israel-expansion-of-mandatory-e-invoicing-model.html . [I] This only matters for B2B Shopify stores. The vendors' own apps probably cover it.
- [E] **EU niche:** Belgium's B2B Peppol mandate has been live since Jan 1, 2026. Apps already exist (Sufio, Zendat, Invocourier, EU E-Invoice Readiness). A community thread says there is "no fully native end-to-end Shopify e-invoicing app yet". https://community.shopify.com/t/eu-e-invoicing-mandates-starting-2026-how-is-everyone-handling-this/590739 . [I] Legal-compliance errors make for a high-stakes support burden, which is a poor fit for 5 hours a week.

**Discovery:** [E] No official split of where installs come from. Third-party blogs put about 60% of installs from store search, with no stated method. https://marmeto.com/blogs/elevate/shopify-app-discovery-8-best-channels-merchants-use . [E] Developer forums report organic store traffic falling since March 2026, plus a worry that the Sidekick AI assistant recommends only the "top 3" apps. https://community.shopify.dev/t/a-drop-in-traffic-in-shopify-app-store/37750 , https://community.shopify.dev/t/is-sidekick-quietly-turning-app-discovery-into-a-top-3-game/39104 . [E] One analysis says ranking depends on title keywords more than reviews. https://community.shopify.dev/t/reading-page-one-of-50-app-store-searches-the-ranking-pattern-title-carries-it-not-reviews/37411
**Churn:** [E] Barn2 (using StoreLeads data) says the typical app loses about 4 shops for every 10 it gains over a year. https://barn2.com/blog/shopify-app-store-saturation/
**Fees:** [E] 0% on the first $1M of lifetime revenue (counted from Jan 1, 2025), then 15%. $19 one-time partner registration. https://shopify.dev/docs/apps/launch/distribution/revenue-share
**Support burden:** [E] Every public app must offer a support channel, and Shopify does not support third-party apps. https://shopify.dev/docs/apps/store/success/support . [I] Merchants mention response speed in reviews, so support is effectively part of the ranking. Hebrew-speaking merchants would expect Hebrew support. An AI support bot plus documentation could cover most of it, but expect 2-4 hours a week.
**Maintenance:** [K] Shopify releases a new API version every quarter and retires old ones after about 12 months. Theme and app-embed changes also break things. [I] Budget 1-2 hours a week on average, with spikes.
**AI-coded build feasibility:** [E] One developer reports ExemptSync was about 70% AI-written (Cursor + Claude) and is approved and live. https://karangoyal.cc/blog/exemptsync-vibe-coding-ai-build . Shopify launched an AI Toolkit and an AI self-review tool for submissions. [I] Doable for a non-engineer, but app review (OAuth scopes, billing API, GDPR webhooks) is a real hurdle. Expect weeks of iteration. Hosting is needed (a small VPS/PaaS at $5-20/mo). That is ordinary hosting, not a cloud-ecosystem business.

## 2. Google Workspace Marketplace — viability 5.5/10, confidence low-medium

- [E] **Notion2Sheets/Sync2Sheets**: $8.4k-9k MRR, 400+ paying customers, about 40k installs, one founder, $0 marketing. These are self-reported figures from 2024. https://superframeworks.com/blog/sync2sheets , https://indiehustle.beehiiv.com/p/a-micro-saas-for-notion-making-8400-mrr
- [E] **BudgetSheet**: $1.6k MRR. A policy change at Plaid, its bank-data provider, forced a rebuild, which is an example of platform risk. https://www.indiehackers.com/post/how-i-built-a-google-sheets-extension-making-1-6k-mrr-b42d845e6a
- [E] Counter-example: an AI-image Workspace add-on listed on TrustMRR shows **$4 MRR** ($154 total). https://trustmrr.com/founder/manunapo_
- **Fees:** [K] Google takes nothing and has no native billing, so payments go through your own Stripe/Lemon Squeezy (about 3-5%). [E] Apps that use **restricted scopes** (for example full Gmail or Drive access) need an **annual CASA security assessment**. A forum thread quotes a **$540/yr Tier 2** price through TAC Security (unconfirmed). https://support.google.com/cloud/answer/13465431 , https://groups.google.com/g/google-apps-script-community/c/ZS2_NCEzdQ8 . [I] Designing the add-on to use only non-restricted scopes (Sheets-only, current file only) avoids this.
- **Discovery:** [I] The marketplace search works, but the successful cases bridge to an outside tool (Notion → Sheets) where people search for the integration by name. No install-source data was found.
- **Underserved niches:** [I] Hebrew-calendar or Israeli-holiday functions in Sheets, Israeli VAT and allocation-number helpers, and bank-CSV importers for Israeli banks. Demand for these was **not verified**: no listings or install counts were found.
- **Build feasibility:** [I] Apps Script is plain JavaScript inside Google's own runtime, so there is no server to run. That makes it probably the easiest real product for an AI-assisted non-engineer. OAuth verification paperwork is the hurdle.
- **Hours/week:** [I] 2-4.

## 3. WordPress.org freemium / WooCommerce — viability 5/10, confidence low-medium

- [E] Freemius (a sales platform that publishes vendor marketing): "many plugin developers get stuck at $3-5k monthly"; case studies at $5k-7k/mo. https://freemius.com/wordpress/customers/ . No neutral benchmark was found.
- [E] The Israeli invoicing niche is crowded with vendor-built plugins: Morning for WooCommerce (changelog July 2026), Invoice Maven (handles allocation numbers automatically), SmartPay, Plando, Allpay. https://en-gb.wordpress.org/plugins/wc-gateway-greeninvoice/
- [E] There is a real Hebrew PDF gap: WooCommerce PDF Invoices & Packing Slips does not render Hebrew/RTL with its default PDF library, and the fix is an experimental add-on. https://wordpress.org/support/?p=6890016 (search snippet). [I] A paid "Hebrew/RTL PDF invoice templates" add-on is a plausible small niche. Demand is unverified.
- [E] Shabbat and Jewish-calendar plugins (Shabbat Blocker, Shamor, Holy Day Off, Oversight Shabbat, Shabbat Menucha, Hebrew Dates) mostly have 0-5 ratings. [I] That suggests low demand or low monetization on WordPress compared with Shopify's Shabbat Mode.
- **Fees:** [K] The directory is free. Upsells go through Freemius (its fees were lowered in Oct 2025, per [E] https://freemius.com/blog/new-freemius-pricing-2025/) or through your own checkout.
- **Support/maintenance:** [K] Public support forums on wordpress.org affect ratings. Compatibility breaks with WordPress/WooCommerce core releases and with other plugins. Security reports can lead to the plugin being pulled from the directory. [I] 3-6 hours a week.

## 4. Chrome Web Store — viability 4/10, confidence medium

- [E] One developer with 16 extensions: 15 earned $0 and 1 reached about $3k/mo. Another with about 20 extensions earned $0. (Search snippets citing Reddit and dev.to.) https://extensionbooster.net/blog/chrome-extension-first-sale-solo-dev-revenue-guide/
- [E] Flippa: an automated extension with **10.5k active users and $8.4k/yr profit** (about $700/mo; another version of the page says $361/mo, and the listing ended rather than sold). https://flippa.com/12085118
- [E] A developer reports **"most traffic came from Google Search, not store search"** and up to a 70% install drop after the 2024 store redesign. https://groups.google.com/a/chromium.org/g/chromium-extensions/c/sWOJfLCOLuQ
- [E] **Hebrew RTL for AI chats is saturated with free tools**: RTL Fixer for ChatGPT, ChatGPT Direction Fix (about 2,000 users, 34 ratings), Rtlify GPT, BiDi, Multi-RTL, AI Chat RTL Control, FlipIT, and others. https://chromewebstore.google.com/detail/chatgpt-direction-fix/fbelngafemdmddffkcjlnkappimdajji . [I] There is no room to charge here.
- **Fees:** [K] $5 one-time. The store has no payments since 2020, so billing goes through ExtensionPay/Stripe.
- **Maintenance:** [E] Manifest V2 extensions were purged Aug 31, 2026. https://androidauthority.com/google-chrome-old-manifest-v2-extensions-delete-3685207 . [I] Breakage comes from changes on the target sites' DOM, not from Chrome itself. The burden is low unless you scrape sites that change often.
- **Feasibility:** [I] This is the easiest build for AI-assisted coding.

## 5. Mobile utility apps — viability 3.5/10, confidence medium

- [E] RevenueCat: **19% of new apps reached $1k MRR within 2 years** (2025 report), falling to **17%** in the 2026 edition. https://www.revenuecat.com/sosa-26-insights , https://www.techrepublic.com/article/news-apps-revenue-developers/
- [E] A utility developer fell from $9k/mo to $1.5k/mo because of platform risk. https://www.indiehackers.com/post/jChJ6O2CpPMaLCa4NypB
- [E] Apple is scrutinizing AI-built ("vibe-coded") apps under guidelines 2.1/4.2, and review times are reportedly longer. https://9to5mac.com/2026/03/29/vibe-coding-developers-report-long-app-store-revi
- **Fees:** [K] Apple's Small Business Program takes 15% under $1M; Google takes 15% on the first $1M. $99/yr Apple, $25 one-time Google. Annual OS updates force rework.
- [I] Discovery depends on App Store keyword ranking, which is saturated for generic utilities. Hebrew-calendar apps already exist. Not recommended.

## 6. Telegram bots — viability 3/10, confidence low
- [E] A developer is paid about **$0.013 per Star** (about $0.009 when bought through iOS/Android). No verified solo monthly revenue was found. Marketplace (ExitBid) figures are hypothetical. https://dev.to/__747bb5a1521/i-built-a-paid-telegram-bot-heres-what-telegram-stars-actually-pay-3fo , https://exitbid.io/blog/telegram-bot-monetization-2026
- [I] Telegram has no real store search, so discovery depends on channels and communities. LLM-wrapper bots carry API costs per user.

## 7. Figma / Canva — viability 2/10, confidence medium
- [E] Figma: forum and help-center posts say **new paid creators are not being approved** (the posts conflict on whether this covers plugins). https://help.figma.com/hc/en-us/articles/12067637274519 , https://forum.figma.com/ask-the-community-7/no-approval-of-new-paid-plugin-creators-2741
- [E] Canva: the Premium Apps Program is for "select developers" and pays per usage. App Adoption Awards (over $900k paid to 100 developers over 3 years) is being sunset. https://canva.dev/docs/apps/premium-apps/ , https://community.canva.dev/t/updates-to-our-monetization-programs-for-canva-developers/8673

## 8. WhatsApp bots — viability 2/10, confidence medium
- [E] Since July 1, 2025 Meta bills per delivered template message, with rates that vary by country. Utility messages inside the 24-hour window are free. https://developers.facebook.com/docs/whatsapp/pricing . [K] Requires Meta business verification. There is no bot store. [I] It cannot meet the requirement that demand comes to the product.

## 9. Zapier / Make — viability 1/10, confidence medium
- [E] The Integration Partner Program pays **no cash commission**. Its benefits are only directory placement and co-marketing. https://docs.zapier.com/platform/publish/partner-program , https://community.zapier.com/how-do-i-3/do-i-get-any-revenue-as-my-app-is-used-23345

---

## Cross-channel conclusions
1. [E→I] The strongest **Israel-specific** evidence is on **Shopify**: Sense RTL has about 1,460 installs, 95% in Israel, at $7.75-14.75/mo, and Shabbat Mode has lasted 5+ years. Israeli merchants do pay for small localization apps. Both niches already have incumbents, and the Shabbat one has free competitors. A new entrant needs an **unserved** Israeli pain point. None was confirmed in this round.
2. [I] The lowest-maintenance and most AI-buildable option is a **Google Sheets add-on** using non-restricted scopes and no server. The demand evidence is all for tools that bridge Sheets to another app, not for localization.
3. [I] The common risks across every store are (a) the platform's own AI assistants concentrating discovery (Shopify Sidekick), (b) support being public and affecting ranking, and (c) churn. Getting to $1k net probably takes 12-24 months, not 3.
4. **Open items to verify next:** the live Sense RTL review count and paid tiers; Shopify "Hebrew" and "Israel" search results to find categories with no Hebrew app; whether any Sheets add-on exists for Hebrew/Israeli finance; a neutral (non-Freemius) WordPress benchmark.
