# Self-serve SaaS that improves SMB Google Ads (and Meta Ads) results: US market, late 2026

**How to read these notes.** Research date: 2026-12-02.

- **No pages were read in full.** Direct fetches failed for developers.google.com, adsagent.md and frontdeskreview.com because those hosts are outside this session's network allowlist. Every figure below comes from search-engine summaries of the cited pages, so treat exact prices and dates as "reported by", not as checked on the page itself.
- **Pricing sources are biased.** Many of them are competitor SEO posts. Ryze AI (get-ryze.ai) and groas publish dozens of "X pricing 2026" articles about each other and about incumbents.
- **Labels used:**
  - **[DATED]** marks data from before 2025.
  - **[VENDOR]** marks vendor self-reporting.
  - **[COMPETITOR]** marks a source written by a rival vendor.
  - Anything in an "Inferences" block is my reasoning, not sourced fact.

---

## 1. Market size: US SMBs on Google Ads and Meta, their spend, and DIY vs agency

### Takeaway
No primary source gives a count of US SMB Google Ads advertisers. The best proxies are:
- roughly 0.8M–1.7M US websites that carry Google Ads conversion tags (BuiltWith);
- WordStream's 2025 sample of 15,666 graded accounts: 24% spend under $1K/month, 39% spend $1K–$10K, 37% spend over $10K, and the average is about $3,127/month.

On Meta, about 9M small businesses (global) use at least one Meta AI ad-creative tool. No survey splits DIY from agency management. Agency rules of thumb put "do it yourself" below about $1,500/month in spend.

### Cited Findings

**Proxies for the number of US advertisers**
- **BuiltWith US counts.** BuiltWith reports 809,825 "Google Conversion Tracking" customers in the United States; another page shows 779,790 of 1,917,414 worldwide live sites. Its separate "Google AdWords Conversion" category shows 1,672,766 US live sites. Only 31,330 US sites use Google Call Conversion Tracking. Snapshots are about mid-2025, the categories overlap, and the counts include enterprises and inactive tags. — [BuiltWith US Conversion Tracking](https://trends.builtwith.com/analytics/Google-Conversion-Tracking/United-States); [BuiltWith AdWords Conversion](https://trends.builtwith.com/analytics/Google-AdWords-Conversion); [BuiltWith Call Conversion Tracking](https://trends.builtwith.com/analytics/Google-Call-Conversion-Tracking)
- **Stats aggregators.** They say about 65% of small-to-midsized businesses run their own PPC campaigns. The figure is recycled across SEO blogs with no primary source. The same group of pages gives conflicting worldwide advertiser totals, from about 1.2M to about 7M businesses and agencies, without explaining how they counted. — [WebFX](https://www.webfx.com/blog/marketing/google-ads-statistics/); [DemandSage](https://www.demandsage.com/google-ads-statistics/); [Tenet](https://www.wearetenet.com/blog/google-ads-statistics)
- **Google's 2025 US Economic Impact Report.** Google, YouTube, Ads, Play and Cloud "drove $947 billion of economic activity for millions of American businesses…". The model assumes $2 of profit per $1 of Google Ads spend, or $8 including organic clicks. No advertiser count is disclosed. PPC Land is skeptical of the methodology. — [Google Economic Impact US](https://economicimpact.google/usimpact/); [2025 report PDF](https://storage.googleapis.com/eir-national-report/2025.pdf); [PPC Land critique](https://ppc.land/googles-2025-u-s-economic-impact-report-947-billion-and-what-it-hides/)

**How much accounts spend**
- **WordStream spend distribution** (the best available data). It is based on "a sample of data from 251,236 reports run by 15,666 Google Ads accounts using WordStream's Free Google Ads Performance Grader between January 1, 2025, and November 17, 2025":
  - 24% of accounts spend under $1K/month;
  - 39% spend $1K–$10K/month;
  - 37% spend over $10K/month;
  - the average spend is about $3,127/month.

  The sample is self-selected (accounts that ran a free grader) and probably not US-only. — [WordStream: How much does Google Ads cost](https://www.wordstream.com/blog/google-ads-cost); [WordStream account study](https://www.wordstream.com/blog/google-ads-account-study)
- **WordStream/LocaliQ 2026 benchmarks** (data from April 2025 to March 2026): all-industry search CPC $5.42, CPL $66.69, CVR 8.18%. — [WordStream 2026 benchmarks](https://wordstream.com/blog/2026-google-ads-benchmarks) (via this project's earlier note `economie_acquisition_ads.md`)
- **Agency guides on typical SMB budgets.** Estimates include "$1,000–$5,000/month", "$500–$3,000/month" and "$1,000–$2,500 as a practical starting range". One FAQ cites "$1,000–$10,000 (Google internal data, 2026)" with no Google publication behind it. These authors have an incentive to recommend higher budgets, and I could not tell which page holds which figure. — [BrandsImpacts](https://brandsimpacts.com/how-much-should-a-small-business-budget-for-google-ads-in-2026/); [One80](https://one80consultation.com/how-much-should-small-business-spend-google-ads/); [Beefed Up](https://getbeefedup.com/blog/google-ads-budget-for-small-business)

**DIY vs agency**
- I found no survey. The rules of thumb come from agencies:
  - Manage it yourself if the budget is under about $1,500/month and you can spend 5–10 hours learning the platform. — [Reliablesoft](https://www.reliablesoft.net/google-ads-agency-vs-freelancer/)
  - Agencies typically charge 15–25% of media spend or a flat €600–2,500/month, sometimes both. — [Lysible](https://www.lysible.com/en/blog/google-ads-agency)

**Meta**
- **AI tool adoption.** On the Q2 2026 earnings call, Zuckerberg said "9 million small businesses on our platforms are now using at least one of our AI ad creative tools". Meta Business Agent serves more than 1M businesses a week. — [Meta Q2 2026 call transcript](https://s21.q4cdn.com/399680738/files/doc_financials/2026/q2/META-Q2-2026-Earnings-Call-Transcript.pdf)
- **Growth.** The figure doubled from about 4M at the end of 2024, and the vast majority are SMBs. — [PPC Land, Meta Q1 2026](https://ppc.land/meta-q1-2026-56-3b-revenue-as-ai-tools-double-advertiser-adoption/)
- **Revenue.** Meta's Q2 2026 revenue was $60.8B (+28% YoY), of which advertising was $59.4B. — [MediaPost](https://www.mediapost.com/publications/article/416925/)
- **Advertiser count.** No current official total of "active advertisers" was found. Meta's end-to-end AI ad tools were reportedly at a run rate above $60B as of Q3 2025 (secondary source). — [Dataslayer](https://www.dataslayer.ai/blog/meta-plans-full-ai-advertising-automation-by-2026-what-this-actually-means)

### Inferences
- **Order of magnitude (estimate).** Hundreds of thousands of US businesses spend $1K–$10K/month on Google Ads. Applying WordStream's 39% band to BuiltWith's 0.8M–1.7M US tagged sites gives about 300K–650K, but both inputs are noisy, so treat this as an upper bound. As an illustration, 1% penetration of 400K accounts at about $99/month is about 4,000 customers, or about $4.75M ARR.
- **Small spenders are price-sensitive.** For the 24% spending under $1K/month, a $99–$149 tool is 10–15%+ of media spend. That explains why incumbents tier prices by spend (Optmyzr, Madgicx, Birch, ClickGUARD).
- **Free graders are the main source of SMB spend data.** WordStream's whole study is built on its grader, which shows SMBs do run free audits in volume. That supports the founder's planned acquisition hook, but see section 3.

### Gaps
- No primary count of US Google Ads advertisers. Google does not publish one.
- No survey of DIY vs agency vs freelancer management for US SMBs.
- No US-only Meta SMB advertiser count. The 9M AI-tool figure is global.
- No split of WordStream's sample by business size or country.

---

## 2. Competitors and pricing: self-serve vs sales-led, ads, revenue, reviews

### Takeaway
The category is crowded at every layer, and prices are falling:
- **Classic PPC tools:** Opteo from about $129, Optmyzr from about $209–$299 with spend brackets starting at $25K/month, Adalysis from about $149, Adzooma free/$69/$179.
- **Click-fraud tools:** $74–$99 entry plans.
- **Meta tools:** Birch and AdEspresso $49, Madgicx from about $45.
- **Reporting:** AgencyAnalytics about $20–25 per client.
- **New AI "autopilot" agents** have collapsed prices: Ryze $89/month flat; groas pivoted from $999–$1,499/month managed to $19–$99 credit plans.

Almost everyone is self-serve with a 14-day trial. Sales-led selling survives only at enterprise tiers (Lunio, Optmyzr Enterprise, groas "Done For You"). Revenue signals are modest: Opteo is about $3.6M (Latka estimate) after about 10 years.

### Cited Findings

**Click-fraud protection**

| Tool | Reported pricing | Motion | Source notes |
|---|---|---|---|
| ClickCease / CHEQ Essentials | Starter $99/mo flat: up to 5K visits/mo, 1 website. Free trial, no free version. Higher tiers not found. | Self-serve trial | [Capterra pricing](https://www.capterra.com/p/156209/CHEQ-Essentials/pricing/); [GetApp](https://www.getapp.com/all-software/a/clickcease) |
| Fraud Blocker | About $79/mo ($63 on annual billing) for 5,000 clicks and 1 site. Pro $99 ($84) for 25,000 clicks and 50 sites. Enterprise from $489 for 250K+ clicks. | Self-serve | [ClickPatrol](https://clickpatrol.com/fraud-blocker-review-2026-pricing-features-and-the-7-best-alternatives) [COMPETITOR]; [Guideflow](https://www.guideflow.com/blog/best-click-fraud-software) |
| ClickGUARD | Lite about $74, Standard about $119, Pro $159 (up to $100K spend, unlimited sites). Another source says $89/mo or $71 annual. Sources conflict. | Self-serve, spend-tiered | [Didva](https://didva.com/best-click-fraud-software/); [ClickGuardian](https://clickguardian.ai/blog/best-click-fraud-protection) [COMPETITOR] |
| Lunio | No public price. Pricing is "a small fraction of your ad spend", quoted via a form; aimed at $500K+ annual spend. | Sales-led | [Didva Lunio alternatives](https://didva.com/lunio-alternative/) |

- **ClickCease reviews: billing and cancellation.** The most common complaints are annual plans auto-renewing (one user expected month-to-month billing), charges after cancelling, refused refunds, and a cancellation email address that bounced. ClickCease replies that annual plans renew automatically and that renewal emails go out twice. — [Trustpilot CA](https://ca.trustpilot.com/review/clickcease.com); [Trustpilot AU](https://au.trustpilot.com/review/clickcease.com); [Trustpilot IE](https://ie.trustpilot.com/review/clickcease.com); [Capterra reviews p.2](https://www.capterra.com/p/156209/CHEQ-Essentials/reviews/?page=2)
- **ClickCease reviews: whether it works.** One reviewer says Google's 500-IP exclusion cap makes IP blocking "partly useless". The same reviewer says Google denied refund claims because ClickCease's algorithm already "covered everything", and another got back only a small amount on a claim worth thousands. Capterra's summary says users find the blocking hard to verify. Positive reviews praise support, and one reports $4–5K of waste found on a $20K budget. — [Capterra reviews p.2](https://www.capterra.com/p/156209/CHEQ-Essentials/reviews/?page=2); [Software Advice](https://www.softwareadvice.com/web-analytics/clickcease-profile/reviews/)
- **Competitor comparisons.** ClickCease publishes its own "vs competitors 2026" comparison. — [ClickCease blog](https://www.clickcease.com/blog/clickcease-vs-competitors-2026/) [VENDOR]

**Google Ads optimization and audit software**

| Tool | Reported pricing | Motion | Source notes |
|---|---|---|---|
| Opteo | Basic $129/mo with a 14-day trial; about 17% annual discount; enterprise tier by quote. Older listings say $97 or $99. Ryze reports Professional $249 and Agency $499 (75 accounts). | Self-serve trial | [Frontdesk Review](https://frontdeskreview.com/software/ppc-management/opteo/); [PulseSignal](https://getpulsesignal.com/compare/opteo-vs-optmyzr); [Spotsaas](https://www.spotsaas.com/product/opteo/pricing); [Ryze](https://www.get-ryze.ai/blog/opteo-pricing-plans-explained-2026) [COMPETITOR]; [Stackscored](https://stackscored.pages.dev/pricing/ppc-management/opteo/) |
| Optmyzr | Priced by spend bracket: $25K, $50K, $75K, $150K, $250K, $350K, $500K, $500K+ per month. Essentials about $209/mo (annual) or about $299 (monthly) at the lowest bracket. Premium $272 (G2) or $389 monthly (Software Advice). Enterprise custom (SSO, account manager). 14-day trial. | Self-serve plus sales-led enterprise | [Toolradar](https://toolradar.com/tools/optmyzr/pricing); [G2 pricing](https://www.g2.com/products/optmyzr/pricing); [Software Advice](https://www.softwareadvice.com/marketing/optmyzr-profile/); [Atria](https://www.tryatria.com/blog/optmyzr-pricing); [Ryze](https://www.get-ryze.ai/blog/optmyzr-pricing-explained-2026) [COMPETITOR] |
| Adalysis | From about $149/mo for up to $50K/mo spend, unlimited accounts and users. Frontdesk lists $126, with medium confidence. | Self-serve | [Stackscored](https://www.stackscored.com/alternatives/adalysis/); [Kampaio](https://www.kampaio.com/blog/opteo-alternative); [Frontdesk best-of](https://frontdeskreview.com/best/ppc-management/) |
| Adzooma | Free tier (monthly report, limited opportunities, 3 alerts, 1 user); Silver $69/mo; Gold $179/mo. | Freemium self-serve | [Ryze: Adzooma vs Adalysis](https://www.get-ryze.ai/blog/adzooma-vs-adalysis-2026) [COMPETITOR] |
| PPC.io | One comparison says its Google Ads product became a separate, unreleased product with a beta "planned for 1 October" and no published price. Its Postclick landing-page product lists $0–$99. Attribution is uncertain. | Unclear | [Kampaio](https://www.kampaio.com/blog/opteo-alternative) |
| WordStream Advisor (LocaliQ) | Paid software no longer sold. WordStream now works mainly as free tools and education under LocaliQ (Gannett). Optmyzr says Advisor was closed to new users and ended for existing users in April 2022. The date is unclear. | Free tools feeding managed services | [Ryze vs WordStream](https://www.get-ryze.ai/blog/ryze-ai-vs-wordstream-2026) [COMPETITOR]; [Optmyzr vs WordStream Advisor](https://optmyzr.com/optmyzr-vs-wordstream-advisor) [COMPETITOR, DATED]; [Trustpilot WordStream](https://ie.trustpilot.com/review/wordstream.com) |
| Semrush PPC toolkit | Not researched in this session. | — | — |

- **Opteo reviews.** G2 rates it 4.5/5 from 41 reviews, 67.5% of them from small businesses. G2 says users find setup "notably smoother". Cons are thin: one complains about limited report date comparisons, and one unverified reviewer reports a $3,986 loss ("Overly Basic Platform With Gaps…"). — [G2 Opteo reviews](https://www.g2.com/products/Opteo/reviews)
- **Opteo revenue and funding.**
  - Latka estimates about $3.6M revenue with a 33-person team (July 2025), not company-confirmed. — [Latka Opteo](https://getlatka.com/companies/opteo.com)
  - LeadIQ gives a range of $1M–$10M (August 2026). — [LeadIQ](https://leadiq.com/c/opteo/5a1dcf192300005900d6a3e6)
  - A promotional founder page claims Opteo passed $1M ARR and raised a $5M Series A. That conflicts with an older profile describing it as bootstrapped. — [Unstoppable](https://www.getunstoppable.com/stories/guillaume-devinat); [Rainmaking Loft](https://rainmakingloft.com/uk/startup-spotlight-12-opteo.html) [DATED]
- **Optmyzr reviews.** G2 rates it 4.6/5 from 124 reviews. One reviewer says the costs are "hardly worthwhile for individual advertisers", and another says the budget tool takes time to learn. — [G2 Optmyzr reviews](https://www.g2.com/products/optmyzr/reviews)

**AI "autopilot" agents (the 2025–2026 wave)**
- **Ryze AI.** The official pricing page lists:
  - Paid Ads Autopilot: $89/month, covering Google, Meta, TikTok, LinkedIn and "50+ integrations";
  - SEO Autopilot: $129;
  - Traffic Printer: $599;
  - Ecom Autopilot: $1,499.

  The fee "never scales with ad spend", and the page offers a free trial, a money-back guarantee and cancel-anytime. Toolradar last confirmed the prices on October 25, 2026. Adkit lists a 7-day trial and a $1 setup fee, which conflicts with Ryze's own blog. — [Ryze pricing](https://www.get-ryze.ai/pricing); [Toolradar](https://toolradar.com/tools/ryze-ai/pricing); [Adkit](https://adkit.so/alternatives/ryze/pricing)
- **groas: current pricing.** The pricing page now leads with credit plans that let you "plug ChatGPT, Claude or any AI agent into your ad accounts and website": $19/month for 250 credits, $49 for 750, $99 for 2,000. There is also a separate "Done For You" option. — [groas pricing](https://groas.com/pricing)
- **groas: earlier pricing.** A cached homepage showed $1,499/month flat with a 7-day trial. Ryze says $999/month covered Google Ads and ChatGPT Ads up to $15K/month spend. Coldiq lists managed tiers of $499 (up to $10K spend), $1,499 ($50K) and $4,999 ($150K). — [Ryze on groas](https://www.get-ryze.ai/blog/groas-pricing-explained-2026) [COMPETITOR]; [Coldiq](https://coldiq.com/tools/groas); [groas agency vs AI post](https://groas.com/post/google-ads-agency-vs-ai-in-2026-the-real-cost-and-performance-comparison) [VENDOR]
- **Paid ads by these agents.** An earlier project note found no paid-ads evidence for groas or Ryze. — this project's earlier note `benchmark_prospectcrew_et_pairs.md`

**Meta Ads tools**

| Tool | Reported pricing | Motion | Source notes |
|---|---|---|---|
| Madgicx | Tiered by Meta spend, exact price shown in-app. About $45/mo under $1K spend, $129 at $5–10K, $329 at $20–30K (October 2026 comparisons). Other sources say $55 or $99 entry. | Self-serve | [Wittelsbach](https://www.wittelsbach.ai/blog/madgicx-alternatives-2026) [COMPETITOR]; [Ryze](https://www.get-ryze.ai/blog/madgicx-pricing-2026) [COMPETITOR] |
| Bïrch (ex-Revealbot) | Essential $49/mo without automated rules. Pro (with rules) $99 up to $10K spend, $249 up to $30K. 14-day trial. revealbot.com now redirects to bir.ch. | Self-serve | [Segwise](https://segwise.ai/blog/revealbot-alternatives); [Wittelsbach](https://www.wittelsbach.ai/blog/revealbot-alternatives-2026) |
| AdEspresso (Hootsuite) | Starter $49/mo with a $1,000 spend cap; Plus $99 with unlimited spend; Enterprise from $259 (dedicated consultant). 14-day trial. | Self-serve plus consultant tier | [Wittelsbach](https://www.wittelsbach.ai/blog/wittelsbach-ai-vs-adespresso-why-legacy-a-b-tools-lost-the-d2c-market/) [COMPETITOR] |

- **Madgicx revenue.** Aggregator estimates range from about $2M to $14.7M, with 46–100 employees. These estimates are unreliable. — [CB Insights](https://www.cbinsights.com/company/madgicx/financials); [StartupHub](https://www.startuphub.ai/startups/madgicx); [Prospeo](https://prospeo.io/c/madgicx-com-revenue)

**Reporting and call tracking (adjacent tools)**
- **AgencyAnalytics.** About $20 per client per month on annual billing, about $25 monthly. White-label portal and custom domain are included; add-ons such as Rank Tracker and AI Tracker cost extra; 14-day trial. — [Coupler](https://blog.coupler.io/agencyanalytics-pricing/); [Swydo on AgencyAnalytics](https://www.swydo.com/blog/agencyanalytics-pricing/) [COMPETITOR]
- **Swydo.** $69 base for 10 data sources, plus $4.50 for each extra source up to 100. White-label on all plans; 14-day trial. Swydo's own estimate is about $16 per client vs $25 for AgencyAnalytics. — [Swydo vs AgencyAnalytics](https://swydo.com/compare/swydo-vs-agencyanalytics/) [VENDOR]
- **CallRail.** Call Tracking is listed at $45/month plus usage (official page snippet). Other listings say $50–$55 base; overage fees are reported as non-refundable; free trial. — [CallRail pricing](https://www.callrail.com/pricing?src=feed); [Capterra](https://www.capterra.com/p/141829/CallRail/pricing/); [TrustRadius](https://www.trustradius.com/products/callrail/pricing)

### Inferences
- **Self-serve is already the norm.** Every tool in the $49–$299 band sells by trial plus card. The founder's no-call model is proven in this category, but so is the competition.
- **Price compression is the main market signal.**
  - AI agents now start at $89 flat (Ryze), or $19–$99 in credits (groas).
  - groas's move from $999–$1,499 managed to $19–$99 credits suggests the "AI agency replacement" price point did not hold, or that groas is chasing volume.
  - Adzooma offers a free tier, and Google's own Ads Advisor is free (section 4).
  - A new "AI optimizer" entering at $49–$299 faces a free native substitute plus $89 rivals.
- **Optmyzr and Adalysis target agencies and in-house PPC teams.** Their spend brackets start at $25K–$50K/month. Opteo ($129) is the closest fit for SMB DIY owners but is built for PPC practitioners. A true "non-expert owner" product sits in a thinner layer: Adzooma, Ryze, groas, and WordStream before its exit.
- **The SEO content war around pricing pages is itself a signal.** Ryze and groas each publish many "competitor pricing 2026" posts. Organic search, not paid ads, seems to be their main channel, and the founder's paid-ads channel would compete for the same "google ads audit / AI google ads" queries.
- **Click-fraud is a trust-damaged niche.** Review complaints center on billing practices and unverifiable value, and Google's IP-exclusion cap limits what tools can block. It is better as a feature than as a standalone product.

### Gaps
- No verified evidence on which competitors run Google or Meta ads. Ad Library and Transparency Center checks were not possible in this session.
- No churn data for any competitor.
- No current ARR for Optmyzr, Adalysis, ClickCease/CHEQ, Fraud Blocker, Ryze or groas.
- Semrush's PPC/AI ads features and pricing were not researched.
- Exact current prices need checking on vendor pages, since fetches were blocked.

---

## 3. Free grader and audit tools as an acquisition channel

### Takeaway
The founder's exact hook ("connect Google Ads, see your waste in 60 seconds") is already used, almost word for word, by at least three 2026 tools: Picata, PaidSync and AdPredictor. WordStream's Grader proved that free audits drive volume: 15,666 accounts and 251,236 reports in a 2025 sample. But WordStream ended up feeding LocaliQ managed services, not SaaS. No public data on grader-to-paid conversion was found.

### Cited Findings
- **WordStream Grader history.** A third-party review says it launched in 2011 and has graded accounts representing more than $3B in ad spend, with "over 296 million improvements" suggested. These figures are unverified and secondary. — [groas review of WordStream Grader](https://groas.com/post/wordstream-performance-grader-2025-does-it-really-work-buckle-up-for-the-truth) [COMPETITOR]; [Outsource Access](https://outsourceaccess.com/blog/wordstream-addictive-tools/)
- **How it works.** The Grader is a lead magnet: it requires connecting a Google Ads account and an email address, and access is one-time and read-only. Sources disagree on scope: 4, 8 or 9 graded areas (Quality Score, impression share, wasted spend, CTR, mobile and others). — [PaceAds comparison](https://paceads.com/blog/google-ads-grader-tools-compared); [Keepers Digital](https://keepersdigital.com/en-us/resources/paid-search/wordstream-ppc-tools/); [WordStream audit page](https://www.wordstream.com/adwords-audit)
- **Usage volume.** 251,236 reports were run by 15,666 accounts between January 1 and November 17, 2025, described as "a sample". That is about 16 reports per account, so many accounts re-run it. — [WordStream account study](https://www.wordstream.com/blog/google-ads-account-study)
- **Where it leads now.** WordStream's paid software is no longer sold, and the property now feeds LocaliQ/Gannett. Trustpilot reviewers describe being moved to LocaliQ with missing features. — [Ryze vs WordStream](https://www.get-ryze.ai/blog/ryze-ai-vs-wordstream-2026) [COMPETITOR]; [Trustpilot WordStream](https://ie.trustpilot.com/review/wordstream.com)
- **New free AI audit tools (2026)** [VENDOR, self-described]:
  - **Picata:** "Free Google Ads audit · Find wasted spend in 60s". The free report names every issue and shows total wasted spend; a $49 paid report adds the evidence and ready-to-paste fixes. — [picata.ai](https://www.picata.ai/)
  - **PaidSync:** "Free Google Ads Audit in 60 Seconds". Nine checks scored 0–100 (wasted spend, structure, Quality Score, assets, PMax, conversion tracking, negatives, bid strategy fit, anomalies), with a public shareable report. — [paidsync.ai/grader](https://paidsync.ai/grader)
  - **AdPredictor:** "Free Google Ads Audit in 60 Seconds". Focuses on spend without recorded conversions, plus a 14-day free "live audit". — [adpredictor.ai](https://adpredictor.ai/en)
  - **AdTurbo:** full audit free, covering waste, missing negatives and tracking. — [adturbo.ai](https://adturbo.ai/free-google-ads-audit)
  - **PPCfy:** read-only Google OAuth, free during Early Access. — [ppcfy.ai/audit](https://ppcfy.ai/audit)
  - **myWebhero:** full AI audit in under 2 minutes. — [myWebhero](https://app.mywebhero.co.uk/audit/)
  - **Ryze:** also offers a free AI audit. — [Ryze free audit](https://www.get-ryze.ai/blog/free-google-ads-audit)

### Inferences
- **A free audit is table stakes, not a moat.** The "60 seconds, see your waste" promise is commoditized. Differentiation has to come from what follows the audit: ongoing monitoring, fixes applied safely, and business-outcome data.
- **Picata shows a low-friction monetization option.** Its $49 one-time "evidence plus fixes" report is a self-serve tripwire that could precede a subscription.
- **WordStream's path suggests caution.** At SMB scale, audits may convert better into *done-for-you services* than into DIY software. Owners who discover waste often want someone to fix it. This is weak evidence (one case), but it fits the founder's agency background: audit, then a self-serve "AI fixes it" plan, with an optional managed upsell.
- **Read-only grader access fits the API tiers.** Explorer access (2,880 ops/day on production accounts, no review) allows a read-only grader MVP right away (section 5).

### Gaps
- No public data on grader-to-paid conversion rates (WordStream, Picata, PaidSync or others).
- No data on the CPC or competitiveness of keywords like "google ads audit" or "free google ads grader".
- WordStream's total grader volume is unknown; only "a sample" is published.

---

## 4. Platform risk: what Google and Meta shipped in 2025–2026, and what is left for third parties

### Takeaway
Google now gives every advertiser free versions of the core features of the founder's concept:
- a Gemini agent inside Google Ads that diagnoses problems and applies approved changes (Ads Advisor, rolled out from December 2025; "Ask Advisor" at GML May 2026);
- AI Max for Search (general availability April 15, 2026), plus automatic upgrades of DSA, auto-created-asset and broad-match campaigns into AI Max from September 2026;
- July 2026 Terms of Service that let Google generate targets, ads and destinations by default;
- Local Services Ads folding into Performance Max pay-per-lead campaigns (from August 2026).

Meta aims at fully automated campaigns ("image plus budget") by end-2026. What remains for third parties:
- independent oversight of Google's automation;
- cross-channel and offline outcome data (lead quality, booked jobs, revenue);
- LSA lead-quality and migration pain;
- multi-account and agency workflow.

### Cited Findings

**Google's in-platform AI agent**
- **Ads Advisor and Analytics Advisor.** Announced November 13, 2025, with rollout to all English-language accounts in early December 2025. Ads Advisor works inside Google Ads and can "recommend, and in some cases implement" improvements. For example, it can suggest sitelinks for PMax and "apply these updates once they're approved". It generates keywords and assets for Search and PMax and diagnoses performance drops ("why did my campaign drop"). — [PPC Land](https://ppc.land/google-launches-ads-and-analytics-advisors-for-all-english-accounts/); [MediaPost](https://www.mediapost.com/publications/article/410585/google-releases-agentic-models-for-advertisers.html); [ResultSense](https://www.resultsense.com/news/2025-11-13-google-gemini-ads-analytics-advisor-launch/)
- **Google Marketing Live 2026 (May 20, 2026).**
  - "Ask Advisor" is a unified Gemini agent across Google Ads, Analytics, Merchant Center and Google Marketing Platform. One source says it is in beta; another says Ads Advisor reached full English availability in December 2025.
  - "AI Brief" is a natural-language way to steer AI Max, starting with English Search campaigns, with PMax next.
  - Also announced: four new Gemini-powered ad formats, Universal Cart and Asset Studio updates.

  — [Monks](https://www.monks.com/articles/steering-machine-our-take-agentic-shift-google-marketing-live-2026); [Runroom](https://www.runroom.com/en/realworld/google-marketing-live-2026-the-agentic-era-begins-now); [AIWiz](https://aiwiz.uk/google-marketing-live-2026/); [CamClo3D](https://camclo3d.com/blog/google-ads-ai-agents); [AdsAgent](https://adsagent.md/blog/google-marketing-live-2026-ai-max-ask-advisor) (fetch blocked; seen only via search summary)

**AI Max for Search**
- **General availability on April 15, 2026**, after about 11 months in beta. A reported +7% conversion lift vs search-term matching alone is a vendor claim. — [AdCopilot](https://adcopilot.cloud/blog/google-ads-in-2026-what-changed); [Hawky](https://hawky.ai/blog/google-ads-updates-2026)
- **Automatic upgrades.** Campaigns using automatically created assets or campaign-level broad match "will continue to be auto-upgraded starting in September 2026". Asset campaigns gain search-term matching and text customization; broad-match campaigns gain search-term matching. The DSA sunset date conflicts: one source says September 2026, another says it was pushed to February 2027. — [LGG Media, Sept 2026](https://www.lgg.media/blog/google-ads-updates-september-2026/); [Hawky](https://hawky.ai/blog/google-ads-updates-2026)

**Terms of Service (effective July 1, 2026)**
- The terms reflect how advertiser inputs "can be used across AI-powered and automated advertising tools, while reinforcing advertisers' responsibility for campaign oversight". They add provisions on URLs and accounts Google may crawl for automated setup. Commentary says they authorize Google to "format, select, or generate targets, ads, or destinations on the advertiser's behalf by default". — [Search Engine Land](https://searchengineland.com/google-ads-updates-terms-of-service-ahead-of-july-2026-rollout-479255); [Digital Applied](https://www.digitalapplied.com/blog/google-ads-terms-update-july-2026-ai-automation-authority)

**Auto-applied recommendations**
- They work only at the account level, with a daily queue visible on the Recommendations page. — [Google Ads Help](https://support.google.com/google-ads/answer/10279006)
- Since January 26, 2026, "Add responsive search ads" no longer creates RSAs automatically and has been removed from auto-apply. This was reported by a 2026 updates roundup; the exact page is uncertain. — [Hawky](https://hawky.ai/blog/google-ads-updates-2026)
- One practitioner argues auto-apply can remove keywords that shield brand queries from PMax and recommends disabling seven auto-apply types. This is opinion. — [JP-Ads](https://jp-ads.pl/en/auto-apply-google-ads-when-ai-hurts)

**Performance Max**
- Google added negative keywords (up to 10,000 per campaign), channel-level reporting and experiments. Attribution within the result set is uncertain. — [SEOquick PMax 2026](https://seoquick.com.ua/en/performance-max-2026/)

**Local Services Ads**
- **Move into Performance Max.** Google is moving LSAs into Google Ads as a "specialised Performance Max campaign type optimised specifically for pay-per-lead goals", migrating existing campaigns automatically. You "can't create new campaigns with pay-per-lead goals directly within Google Ads at this time". — [Google Ads Help 17213585](https://support.google.com/google-ads/answer/17213585?hl=en); [Search Engine Land](https://searchengineland.com/local-services-ads-come-to-google-ads-via-performance-max-482692)
- **Migration timeline** (secondary sources): announced around July 20, 2026.
  - Phase 1 from August 2026: select US home-service and storefront advertisers.
  - Late 2026: service-area businesses without storefronts, and accounts with custom bidding.
  - 2027: remaining categories and non-US accounts.
  - The standalone LSA dashboard goes away and historical reports do not migrate. Campaigns are keywordless, built from Google Business Profile data, and still pay per valid lead on Search and Maps.

  — [Digital Applied](https://www.digitalapplied.com/blog/local-services-ads-performance-max-pay-per-lead-2026); [Ecorpit](https://ecorpit.com/google-local-services-ads-into-google-ads-migration-playbook-2026/); [OneScale](https://onescalesystem.com/blog/local-services-ads-performance-max-migration)
- **LSA disputes.**
  - The manual dispute form was replaced by a "Rate this lead" survey plus automated crediting.
  - Credits for "job type not serviced" and "geo not serviced" were dropped, and call recordings can no longer serve as evidence.
  - From October 1, 2026, missed calls bill as valid leads if the caller stays on the line more than 20 seconds; another source says 30 seconds.

  Most of these sources are vendor blogs. — [Elevarus](https://elevarus.com/google-local-services-ads-disputes-ranking-2026/); [CoastalConnect](https://coastalconnect.ai/resources/lsa-lead-disputes); [LocalAdRescue](https://localadrescue.com/blog/how-to-get-credited-back-for-bad-local-services-ads-leads); [LSA Escale](https://lsaescale.com/blog/how-to-handle-bad-lsa-leads-get-credits)
- **LSA contractor sentiment.** Google said manual disputes were "underutilized by the majority… and overused by a few", and contractors complain that credits are inconsistent. — [Advertising Week](https://advertisingweek.com/aw360/news/when-a-platform-automates-away-your-right-to-complain/12528/) (via this project's earlier note `voix_du_client_pain_points.md`)

**Lead quality: Google's own position**
- Google added a Leads screen (June 2026) and guidance treating lead quality as "shared work": reCAPTCHA, double opt-in, server-side validation, and passing *qualified* conversions back via offline conversion import or enhanced conversions for leads. A Google help page says its invalid-traffic filters do not stop fake form submissions on their own. — [PPC Land](https://ppc.land/google-ads-filters-miss-fake-leads-so-advertisers-must-add-3-form-checks/); [Relevant Audience](https://www.relevantaudience.com/google-ads-en/google-ads-invalid-leads-three-form-checks/)

**Meta**
- **Full automation goal.** The Wall Street Journal (as relayed by secondary sources) reported Meta's goal to fully automate ad creation and buying by end-2026: from a product image plus a budget to a running campaign. A "goal-only" format (business URL, budget, objective) is in testing. — [The Good Marketer](https://thegoodmarketer.co.uk/blog/what-to-know-about-meta-ads-automation-push/); [BreakingBrand](https://www.breakingbrand.com/news/meta-ai-automated-ads-2026)
- **Adoption.** 9M SMBs use Meta AI creative tools (Q2 2026). — [Meta Q2 2026 transcript](https://s21.q4cdn.com/399680738/files/doc_financials/2026/q2/META-Q2-2026-Earnings-Call-Transcript.pdf)

### Inferences
- **Most at risk:** generic "recommendations plus one-click apply" tools for non-experts (the Adzooma and early-Opteo pattern, and a basic "AI optimizer"). Ads Advisor and Ask Advisor do this for free, in-platform, in natural language.
- **Durable gaps for third parties:**
  1. **Independent oversight.** Google sets the defaults (July 2026 ToS), auto-upgrades campaigns (AI Max) and grades itself (Optimization Score). A neutral "watchdog" can audit search-term drift, brand cannibalization, auto-applied changes and conversion-tracking breakage.
  2. **Outcome data Google lacks.** Booked jobs, revenue, real-vs-spam leads. Google's own guidance tells advertisers to send this back via OCI/ECL, and most tiny businesses cannot.
  3. **Cross-channel view.** Google, Meta, LSA/PMax pay-per-lead and phone calls in one place.
  4. **LSA migration fallout.** Lost dashboard and history, automated credits with no appeal, missed-call billing. This window runs through 2027.
  5. **Agency workflow.** White-label, multi-client, prospect audits.
- **Meta automation is similar.** It shrinks the value of rule-based Meta tools (Birch-style rules), but raises the value of conversion-signal quality (CAPI with qualified-lead events) and creative supply.

### Gaps
- I could not confirm Ask Advisor's exact GA status and its auto-apply scope (whether it changes bids and budgets autonomously).
- No current Google statement on Smart campaigns (upgrade or sunset) was found.
- Whether the LSA "Rate this lead" and pay-per-lead PMax data are available through the Google Ads API (needed for an LSA product) was not verified.
- Meta's actual end-2026 delivery of fully automated campaigns has not been verified as shipped.

---

## 5. Technical feasibility: Google Ads API and Meta Marketing API access

### Takeaway
Google Ads API access is easier than ever for a legitimate SaaS:
- developer tokens were retired in September 2026, and access is now tied to a Google Cloud project;
- Basic access (15,000 ops/day) is auto-reviewed "within minutes" after brand verification;
- Explorer (2,880 ops/day on production accounts) is granted without review.

The big new constraint is the August 31, 2026 **programmatic-proxy ban**. It forbids wrappers, MCP servers or shared proxies that merely re-expose Google Ads capabilities. An "AI agent that operates your account through our API/MCP" product is therefore risky, while a product with its own logic and UI is fine.

Meta requires Advanced Access to ads_management plus Business Verification and App Review to manage other businesses' accounts.

### Cited Findings

**Google Ads API: access tiers**
- **Current tiers:**
  - **Test:** test accounts only. One doc lists 15,000 operations and 1,000 requests per day.
  - **Explorer:** 2,880 operations per day against production accounts.
  - **Basic:** 15,000 operations per day for test and production accounts.
  - **Standard:** unlimited, "only granted to developers who require unlimited Google Ads API operations, such as large companies or tools that serve many users".

  All tiers remain subject to system rate limits. — [Google Ads API access levels](https://developers.google.com/google-ads/api/docs/api-policy/access-levels) (via search summary; fetch blocked)
- **Explorer tier.** Announced October 28, 2025: "most new developers who sign for the Google Ads API will immediately be given Explorer Access". It has restrictions, for example on creating new advertiser accounts and on keyword planning. — [Google Ads Developer Blog, Oct 2025](https://developers.google.com/ads/blog/posts/2025/10/explorer-access-is-now-available-for)

**Google Ads API: how access is granted now**
- **Tokens retired; access moves to Cloud projects.** Developer tokens were retired on September 9, 2026. Access is now granted to the Google Cloud project used for OAuth and requested in the Cloud console; the token header is optional and ignored. Brand verification is required for Basic and Standard. — [Renzo Johnson](https://renzojohnson.com/google-ads-developer-token); [Timebooster](https://www.timebooster.ai/blog/google-ads-api-access-2026); [PPC Land](https://ppc.land/google-drops-developer-tokens-from-ads-api-access-decisions/)
- **Basic review time.** Basic applications are "automated and reviewed within minutes" after brand verification. All pending Basic applications were closed and applicants had to reapply. — [Google Ads Developer Blog, Sept 2026](https://developers.google.com/ads/blog/posts/2026/09/new-onboarding-experience-for-google-ads-api)
- **Before the change:**
  - February 2026: a backlog for Basic and Standard, blamed on the Explorer launch, the open-source MCP server and the Developer Assistant. — [PPC Land](https://ppc.land/google-faces-developer-token-application-backlog-as-new-api-tier-debuts/)
  - July 7, 2026: a brand-verification pilot cut review times to hours. — [PPC Land](https://ppc.land/google-cuts-ads-api-review-time-to-hours-with-brand-check/)
  - The older target was 2 business days, and one applicant waited 17 days in August 2026. — [Roition](https://roition.com/en/blog/google-ads-api-access-how-long)
- **Rejection causes:**
  - automated brand verification failed because the homepage didn't explain the app's purpose — [Roition](https://roition.com/en/blog/google-ads-api-access-how-long);
  - the Cloud project was on a free trial or had suspended billing — [Timebooster](https://www.timebooster.ai/blog/google-ads-api-access-2026);
  - a known Google issue rejects some brand-verified projects — [Google dev token doc](https://developers.google.com/google-ads/api/docs/api-policy/developer-token).
- **Standard review time.** One page lists 10 business days. This is unverified.
- **RMF (Required Minimum Functionality).** RMF is a list of features a tool must implement. Whether it applies to Basic or only Standard was not confirmed. — [Slobodan Jelisavac](https://www.slobodan-jelisavac.com/en/blog/google-ads-api-basic-access-guide)

**Google Ads API: programmatic-proxy ban**
- The Ads Developer Policies updated August 31, 2026 ban "programmatic proxies". The definition covers "a third-party hosted interface, secondary API, wrapper service, Model Context Protocol (MCP) server, proxy endpoint, or any similar service that solely replicates, wraps, or re-exposes Google Ads programmatic capabilities as an intermediate layer". It prohibits shared developer proxy services that route automated requests from multiple independent businesses.
- **Still allowed:** your own automated use; Google's open-source MCP server run with your own credentials and Cloud project; Google's first-party read-only MCP server.
- **Third-party MCP servers** are reportedly disallowed unless they pass a formal review including a security audit (per one source).
- These sources are trade press, not Google's text. — [PPC Land](https://ppc.land/google-bans-programmatic-proxies-from-ads-api-access/); [Relevant Audience](https://www.relevantaudience.com/google-ads-en/google-bans-programmatic-proxies-google-ads-mcp-servers/); [MarketingMonk](https://www.marketingmonk.so/p/agencies-didn-t-save-bata-a-cent); [TofuAds](https://tofuads.com/resources/ai-agent-ad-account-ban-meta-google); [Google Ads API policies help (older wording)](https://support.google.com/adspolicy/answer/6169371)

**Meta Marketing API**
- **Own accounts vs other businesses' accounts.** Managing only your own ad accounts needs standard access to ads_read and ads_management, with no App Review. Managing other businesses' accounts requires **Advanced Access**, granted per permission through App Review. — [AdLibrary guide](https://adlibrary.com/posts/meta-marketing-api-guide-2026); [Singh Amandeep](https://singhamandeep.com/facebook-ads-api-permission-app-review/)
- **Business Verification** is mandatory for Advanced Access to ads_management, reportedly since February 1, 2023. The App Review form often cannot be submitted until verification is done. — [GitHub field notes](https://github.com/amster93/meta-ads-api-notes); [Adamigo](https://www.adamigo.ai/blog/meta-ads-api-access-levels-for-agencies)
- **What reviewers expect.** One-line descriptions fail. For ads_management, reviewers expect a working client-onboarding flow, screencasts, a privacy policy and a data-handling description. — [Singh Amandeep](https://singhamandeep.com/facebook-ads-api-permission-app-review/)
- **Tier rename.** "Ads Management Standard Access" was renamed "Marketing API Access Tier" (May 4, 2026 per one source). It is a separate approval path from the ads_management permission. — [AdLibrary](https://adlibrary.com/posts/meta-marketing-api-guide-2026); [Skaler](https://skaler.app/blog/meta-marketing-api)

### Inferences
- **The MVP path is clear.**
  1. Build a read-only grader on Explorer access (no review).
  2. Add brand verification with a real product site and a paid Cloud billing account.
  3. Get Basic within minutes to hours, and apply for Standard once you have traction.

  The real API constraint is quota at scale, not approval.
- **Quota at scale is an estimate to verify.** 15,000 ops/day is probably enough for a few hundred SMB accounts with daily syncs and small mutate batches, if reporting queries are efficient. How search and mutate operations count against the quota should be checked in the quotas doc.
- **Product design must avoid the proxy definition.** Do not sell "connect ChatGPT or Claude to your Google Ads via our MCP". groas's current "plug any AI agent into your ad accounts" credit plans look exposed to this policy. A tool that runs its own audits and logic and applies user-approved changes in its own UI is the standard, allowed pattern (Opteo, Optmyzr).
- **Meta adds weeks of App Review friction** but is feasible for a legally registered Belgian company. Launch Google-only first.

### Gaps
- Official Standard-access review time and current RMF requirements were not verified, because developers.google.com was blocked for fetch.
- Exact Google Ads API policy wording on autonomous changes by third-party tools: no specific prohibition was found beyond the proxy rule and the advertiser-oversight wording in the ToS.
- Meta App Review timelines for 2026 were not found.
- Whether LSA lead rating or feedback is exposed in the Google Ads API was not verified.

---

## 6. Underserved angles and product angles that could still win

### Takeaway
"Connect, see your waste in 60 seconds, let AI fix it" is commoditized and directly substituted by Google's free Advisor. The defensible space is **what Google's AI cannot see or will not police**:
1. lead quality and closed-loop outcome data for local service SMBs without a CRM;
2. LSA/PMax pay-per-lead migration and lead-quality pain;
3. an independent "guardrail" or watchdog over Google's automation;
4. agency-branded prospect audits.

### Cited Findings (supporting evidence for the angles)
- **Google wants advertisers to send qualified-lead signals but leaves the work to them.** Its IVT filters do not stop fake form fills, and it recommends optimizing on qualified leads via OCI/ECL. — [PPC Land](https://ppc.land/google-ads-filters-miss-fake-leads-so-advertisers-must-add-3-form-checks/); [Relevant Audience](https://www.relevantaudience.com/google-ads-en/google-ads-invalid-leads-three-form-checks/)
- **Spam-lead tooling is immature.**
  - ClickGuardian's fake-lead detection is "currently available in beta". — [ClickGuardian](https://clickguardian.ai/blog/fake-leads-google-ads)
  - SecureSMTP claims a 99.4% catch rate (self-reported). — [SecureSMTP](https://securessmtp.com/google-ads-form-spam-protection) [VENDOR]
  - An agency cleaned 62 bot leads using Cloudflare Turnstile plus gibberish-name detection. — [PPC Chief](https://ppcchief.com/blog/stop-spam-leads-google-ads)
- **Call conversion tracking is rare among small advertisers.** Only 31,330 US sites use Google Call Conversion Tracking, vs about 0.8M–1.7M with conversion tags. — [BuiltWith](https://trends.builtwith.com/analytics/Google-Call-Conversion-Tracking)
- **Call tracking pricing.** CallRail starts at about $45–$55/month plus usage. — [CallRail pricing](https://www.callrail.com/pricing?src=feed)
- **LSA economics and pain.**
  - LSA averages about $53 per lead and $233 per paying customer (SearchLight data, February 2026). — [Pipeline On](https://pipelineon.com/blog/home-service-marketing-benchmarks-2026/) (via the earlier note `verticales_pme_locales_us.md`)
  - Automated credits with no appeal, call recordings no longer accepted as evidence, missed-call billing from October 1, 2026, and historical reports that won't migrate to Google Ads. — [Elevarus](https://elevarus.com/google-local-services-ads-disputes-ranking-2026/); [Google Ads Help 17213585](https://support.google.com/google-ads/answer/17213585?hl=en); [Digital Applied](https://www.digitalapplied.com/blog/local-services-ads-performance-max-pay-per-lead-2026)
- **Click-fraud tools are limited by Google's 500-IP exclusion cap** and face refund and verification disputes. — [Capterra ClickCease reviews p.2](https://www.capterra.com/p/156209/CHEQ-Essentials/reviews/?page=2)
- **The AI-agent tier is price-compressed.** Ryze is $89/month flat; groas is $19–$99 in credits; Adzooma has a free tier. — [Ryze pricing](https://www.get-ryze.ai/pricing); [groas pricing](https://groas.com/pricing); [Ryze: Adzooma vs Adalysis](https://www.get-ryze.ai/blog/adzooma-vs-adalysis-2026)
- **Agency reporting is cheap and crowded.** AgencyAnalytics costs about $20–25 per client and Swydo $69 for 10 sources. — [Coupler](https://blog.coupler.io/agencyanalytics-pricing/); [Swydo](https://swydo.com/compare/swydo-vs-agencyanalytics/)
- **Practitioner tools don't fit low spenders.** Optmyzr brackets start at $25K/month spend and Adalysis at $50K; a reviewer calls Optmyzr's cost "hardly worthwhile for individual advertisers". — [Ryze on Optmyzr](https://www.get-ryze.ai/blog/optmyzr-pricing-explained-2026); [Stackscored](https://www.stackscored.com/alternatives/adalysis/); [G2](https://www.g2.com/products/optmyzr/reviews)

### Inferences: product angles, ranked by fit for a self-serve $49–$299 US launch from a Belgian Google Ads lead-gen agency

1. **"Real Leads" closed-loop for local service SMBs.** This is the strongest fit.
   - **What it does:**
     - a tracking number plus a form/webhook snippet;
     - an AI classifier for calls and forms (spam, wrong service, real lead);
     - a one-tap "did this become a job / how much?" prompt by SMS or email to the owner, so no CRM is needed; optional Jobber or Housecall Pro sync;
     - automatic upload of qualified, booked and value conversions to Google (OCI/ECL) and Meta CAPI;
     - a "cost per real lead / per booked job" dashboard across Google, LSA/PMax pay-per-lead and Meta.
   - **Why it wins:**
     - It *complements* AI Max, PMax and Advantage+, which perform better with better signals. Google's own guidance pushes this, so platform risk becomes a tailwind.
     - The "aha" is measurable fast ("38% of your leads last month were spam or wrong-service").
     - It matches the founder's lead-gen expertise.
   - **Price:** $79–$199/month.
   - **Risks:** CallRail and WhatConverts incumbency, and telephony costs and number provisioning. Differentiate on automatic offline conversion upload, spam scoring and vertical templates.
2. **LSA → PMax pay-per-lead copilot.** A time-boxed wedge for 2026–2027.
   - Archive LSA history before migration.
   - Score every lead and remind owners to rate leads.
   - Track credits received vs expected, and spot missed-call billing.
   - Benchmark cost per booked job vs Search and Meta.
   - **Risk:** the window closes and depends on API exposure of LSA data, which is unverified. Best as a module of angle 1.
3. **"Guardrails for Google's AI" watchdog.** Read-mostly and low on API quota.
   - Alerts on AI Max search-term drift and irrelevant queries; PMax brand cannibalization and channel shifts; auto-applied recommendations and Advisor changes, with an audit log and one-click revert; conversion-tracking breakage; budget pacing; policy disapprovals.
   - Positioned as "an independent second opinion on Google's AI", which is credible because Google grades its own homework.
   - **Price:** $49–$149/month, with the free audit as the hook.
   - **Risk:** Google could add native change alerts. Opteo and Optmyzr already have alerting for practitioners, so the edge is plain-English output for owners.
4. **White-label prospect audit plus monitoring for small agencies.**
   - Agencies embed a branded "free Google Ads audit" on their own site to capture prospects (a WordStream-style lead magnet). The same engine then monitors client accounts.
   - **Price:** $99–$299/month per agency.
   - Avoids competing head-on with AgencyAnalytics or Swydo on reporting.
   - **Proxy-ban check:** fine if the agency uses the tool's UI. Do not expose the API via MCP.
5. **"AI agency replacement" for $500–$5K/month spenders.** Lower priority.
   - Crowded (Ryze $89, groas, Adzooma free, PaidSync and other graders).
   - Directly substituted by free Ads Advisor / Ask Advisor and AI Max.
   - High churn risk once the first "savings" are captured.
   - Viable only if vertical-specific (for example "Google Ads autopilot for HVAC") and tied to outcome data from angle 1.
6. **Standalone click-fraud protection.** Not recommended. It is crowded ($74–$99 entry), damaged by review complaints, limited by the 500-IP cap, and hard to prove. Use fraud and spam detection as a feature inside angle 1.

**Suggested funnel (inference):**
- A free 60-second audit focused on *lead quality and tracking gaps*, not generic "wasted spend", since that is commoditized. For example: "We found X calls you never tracked, Y spam form fills Google counted as conversions, and Z% of spend on search terms AI Max added".
- Then a $49 one-time fix report (Picata-style tripwire) or a 14-day trial of the $79–$199 subscription.

### Gaps
- No quantitative data on the share of SMB Google Ads leads that are spam or unqualified (beyond vendor anecdotes).
- No data on how many US SMB advertisers lack call tracking or offline conversion import, other than the BuiltWith proxy.
- Whether Google exposes LSA / pay-per-lead PMax lead details and ratings via the API is unverified, and it is critical for angle 2.
- Competitive scan of call-tracking-plus-AI-classification tools (WhatConverts, CallRail Conversation Intelligence, Invoca for SMB) and their pricing is incomplete. WhatConverts pricing was not found.
- No verified CAC benchmarks for this category's paid acquisition. The earlier note `economie_acquisition_ads.md` has general B2B SaaS and Business Services CPC/CPL data only.
