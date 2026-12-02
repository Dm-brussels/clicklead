# US B2C subscription categories that work with paid social and paywall-first funnels (2025–2026): ranked map for a small entrant with a ~$100 CAC

Research date: 2026-12-02. Evidence legend used below:
- **[F]** fact reported by the company, a regulator, a court, or reputable press
- **[E]** third-party modeled estimate (AppGoblin, Screensdesign, Adapty paywall library, Sacra, Appfigures/Sensor Tower estimates). These often disagree by 10–40x, so they only show direction.
- **[V]** vendor or agency benchmark (FunnelFox, Adapty, RocketShip HQ, Appfunnel). The vendors have an interest in the numbers.
- **[OLD]** data from before 2025

Method note: WebFetch could not reach revenuecat.com, funnelfox.com, saastr.com or trends.vc from this session (DNS blocked). Figures from those reports therefore come from search-result excerpts and secondary coverage, not from reading the primary documents. Someone should check them before quoting them as exact numbers.

---

## Q1. Cross-category economics: what CAC, payback and funnel mechanics look like for paywall-first B2C subscriptions in 2026

### Takeaway
A $100 CAC paid back on the first payment rules out most mass-market wellness and utility apps on unit economics alone. Their median first-year revenue per payer is about $24–36, and weekly/monthly web funnel LTV levels off around $44–55. The constraint works only when the first charge is about $100+ net: a quarterly or annual upfront charge on web checkout in a high-willingness-to-pay category such as job search, test prep, couples coaching or some niche health programs. It can also work when a hard paywall plus web2app quiz pushes the cost per payer well below $100. Two structural changes matter in 2026. The FTC is pursuing web2app "trial-price" funnels aggressively, and the US App Store currently lets apps link out to web checkout without Apple's commission.

### Cited Findings
**Market structure (RevenueCat State of Subscription Apps 2026, ~115,000 apps, >$16B revenue)**
- The top 10% of apps grew more than 300% YoY, the median app grew about 5%, and the bottom quartile shrank 33% [F/V] — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps); [ppc.land summary](https://ppc.land/the-app-middle-class-is-dying-and-revenuecats-data-shows-exactly-how-fast/)
- New subscription app launches went from about 2,000/month (2022) to nearly 15,000/month by early 2026. Apps launched in 2025 or later earn only about 3% of subscription revenue, and pre-2020 apps earn 69% [F/V] — [contentgrip summary of RevenueCat](https://www.contentgrip.com/subscription-app-market-2026-growth/); [arpubrothers summary](https://arpubrothers.com/blog/revenuecat-subscription-app-report-2026/)
- Hard-paywall apps convert about 11% of users vs about 2% for freemium [V] — [RevenueCat SOSA 2026 via secondary coverage](https://arpubrothers.com/blog/revenuecat-subscription-app-report-2026/)
- AI-powered apps earn about 41% more revenue per payer but churn about 30% faster. Median refund rate is 4.2% for AI apps vs 3.5% for non-AI [V] — [ppc.land](https://ppc.land/ai-apps-earn-41-more-per-user-but-churn-30-faster-revenuecat-finds/)
- 55% of 3-day-trial cancellations happen on Day 0 [V] — [arpubrothers summary](https://arpubrothers.com/blog/revenuecat-subscription-app-report-2026/)
- Median trial-to-paid by category: Health & Fitness 37.7% (top quartile >51.4%), Travel 43.5% (highest), Gaming 25.0%, Photo & Video 22.2% (lowest) [V] — [tasu.ai citing RevenueCat 2026](https://tasu.ai/library/trial-to-paid-conversion-rate-benchmark)
- Health & Fitness revenue per payer after one year: median $24.23 (top quartile >$39), with a different table giving $35.64. Top performers exceed $60 realized LTV. The two medians probably use different definitions [V] — [RocketShip HQ fitness paywall benchmarks](https://www.rocketshiphq.com/paywall-optimization-fitness-apps/); [tasu.ai](https://tasu.ai/library/trial-to-paid-conversion-rate-benchmark)
- Download-to-paid medians on iOS: Health & Fitness 3.5%, Education 3.1%, Business 3.0% [V] — [AppsOps / RevenueCat excerpt](https://appsops.store/blog/ios-free-to-paid-conversion-benchmarks-2026)

**Web2app (paywall-first quiz funnels bought with Meta/TikTok traffic)**
- FunnelFox State of Web2App 2026 (Jan 2026, partly built from Meta Ads Library parsing) covers 8 categories and 5 regions. Health & Fitness has the most funnels (about 196 high-volume funnels, roughly 5x the next category), with Fitness, Mental Health and Nutrition as the drivers. Finance & Career had the **highest growth**, followed by AI Tools, Language Learning, Astrology/Spirituality and Nutrition [V] — [GlobeNewswire press release](https://www.globenewswire.com/news-release/2026/01/20/3221719/0/en/FunnelFox-Releases-the-State-of-Web2app-2026-Report.html); [FunnelFox report page](https://funnelfox.com/state-of-web2app/)
- The US accounts for 63.6% of global web2app revenue, Europe about 12–14% and APAC about 7%. Web2app funnels grew 77% YoY. Monthly plans make up 48.8% of web2app revenue, and 56.9% of revenue comes without a free trial [V] — [GlobeNewswire](https://www.globenewswire.com/news-release/2026/01/20/3221719/0/en/FunnelFox-Releases-the-State-of-Web2app-2026-Report.html); [Martechvibe](https://martechvibe.com/article/why-subscription-growth-now-happens-before-installation/)
- LTV for weekly and monthly web plans "plateaus around $44–55". Pricing structure alone can create a 25–56% LTV gap between otherwise identical funnels [V] — [FunnelFox blog](https://blog.funnelfox.com/real-revenue-impact-of-web2app/)
- Health/fitness quiz funnel benchmarks: 50–70% quiz completion, 2–5% paywall-to-purchase, 15–25 quiz screens, about 3–6% average conversion [V] — [Adapty web2app guide](https://adapty.io/blog/what-is-web-to-app-and-how-does-it-work/)
- Median breakeven for funnels on Appfunnel's platform is about day 90. FunnelFox recommends CAC payback within 60 days and LTV:CAC of at least 3:1. Health & fitness web-acquired subscribers reportedly have about 2x the LTV of store-acquired ones [V] — [Appfunnel](https://appfunnel.net/what-is-web2app); [FunnelFox blog](https://blog.funnelfox.com/real-revenue-impact-of-web2app/)
- Meta and TikTok need server-side purchase events. Without them they optimize for quiz starters rather than payers. One photo/video app reportedly cut CAC 27% with revenue-verified postbacks [V] — [Appfunnel](https://appfunnel.net/what-is-web2app)

**Paid media costs**
- Meta median CPI: Subscription Health & Fitness $7.80 iOS / $4.90 Android; Subscription Productivity/Utility $6.20 iOS / $3.80 Android. Blended CPM is $10.20 (H&F) and $9.30 (Productivity) [V] — [RocketShip HQ](https://www.rocketshiphq.com/meta-cost-benchmarks-mobile-app-installs/)
- Other CPM readings for 2026 range from $8.47 (AdKit, all advertisers, Nov 2026) to $15.72 (Triple Whale, Nov 2025–Oct 2026) and $18.73 (Biddy, Jun–Aug 2026). AdManage reports $15 for its mobile-app cohort and $34 for health & wellness [V] — [AdKit](https://adkit.so/benchmarks); [Triple Whale](https://www.triplewhale.com/blog/facebook-ads-benchmarks); [Biddy](https://www.biddyco.com/blog-posts/meta-ads-benchmarks); [AdManage](https://admanage.ai/meta-ads-benchmarks)
- Meta's average price per ad rose 14% YoY in Q3 2026 (third-party tracker) [V] — [Balistro Meta cost benchmarks](https://www.balistro.com/benchmarks/meta-ads-cost)
- Adapty: at the median subscription app only about 3 of every 100 installs become first-month payers. Install-to-purchase on ROAS-healthy campaigns runs about 5–30% depending on price, paywall type and audience. Global install-to-trial is 11.2%. Weekly plans produce 55.5% of revenue with 27.8% trial-to-paid [V] — [Adapty Meta ads FAQ](https://adapty.io/blog/meta-ads-subscription-apps/); [RocketShip summary of Adapty benchmarks](https://www.rocketshiphq.com/adapty-subscription-app-benchmark-2025-summary/) (which Adapty article holds the "3 in 100" figure is uncertain)
- As of March 2026, Meta counts click-through attribution only on real link clicks [V] — [Adapty blog](https://adapty.io/blog/scale-meta-ads-for-subscription-apps/)

**Creative**
- Agencies say UGC-style video with minimal edits (jump cuts, text overlays, "no motion graphics") is the default for high-performing subscription advertisers. RocketShip HQ cites Liftoff 2025: UGC gets 2.4x higher engagement on TikTok/Reels than studio ads, and 30–40% lower cost per trial across 40+ clients [V] — [RocketShip HQ creative](https://www.rocketshiphq.com/creative-for-subscription-apps-vertical/); [Adligator 2026 trends](https://adligator.com/blog/facebook-ad-creative-trends-2026)
- UGC is described as "non-negotiable" for dating, fintech, health & wellness, language learning and journaling apps. AI-generated faces in end cards reportedly cut install rate 20–35% on otherwise identical creative [V] — [Social Operator playbook](https://socialoperator.ai/learn/mobile-app-creative-strategy/)
- The 2026 pattern is AI-produced "UGC-style" variants making up 70–90% of volume (about $5/variant), with real creators kept for trust-led hero ads. Winning accounts reportedly produce 5–10x more variants [V] — [Studioverse](https://studioverse.io/blog/meta-ads-ugc-creative-strategy-2026); [Rework AI ad tools](https://resources.rework.com/tools/ai-tools/best-ai-ad-creative-tools-2026)
- One tools guide says Meta has required disclosure on AI-generated/modified ads since March 2026. I could not confirm this in Meta documentation [V, unverified] — [Rework](https://resources.rework.com/tools/ai-tools/best-ai-ad-creative-tools-2026)

**Regulatory/platform shifts that affect paywall-first funnels**
- In June 2026 the FTC sued Genesis Tech (15 companies, 8 individuals, Cyprus/Ukraine/Delaware structure) under FTC Act §5 and ROSCA and obtained a TRO. Named apps: **Nebula (astrology), Wisey (self-help courses, including ADHD claims), MadMuscles, Harna, Unimeal, PDF Guru, PDF Master, Lumi**. The FTC alleges about $250M in revenue from early 2023 to mid-2025. The alleged pattern was low-cost "choose a trial price" / "$5 personalized reading" offers that rolled into undisclosed recurring charges (e.g., $45 every 30 days) with hidden cancellation [F] — [FTC press release](https://ftc.gov/news-events/news/press-releases/2026/06/ftc-sues-stop-sprawling-enterprise-operating-unlawful-subscription-schemes); [The Next Web](https://thenextweb.com/news/ftc-genesis-tech-subscription-schemes); [dev.ua](https://dev.ua/en/news/genesis-1781753702); [Davis+Gilbert](https://www.dglaw.com/ftc-continues-crackdown-on-subscription-businesses/). Filing dates are reported as June 2 or June 17, 2026. Headway and BetterMe are mentioned as spin-offs from the broader Genesis ecosystem, but the sources do not say they are defendants [F].
- The FTC's Click-to-Cancel rule was struck down in 2025, but enforcement under ROSCA continues. Goodwin (Feb 2026) reports the rule "gets new life" [F] — [Holland & Knight](https://www.hklaw.com/en/insights/publications/2025/09/ftc-steps-up-subscription-enforcement-after-click-to-cancel-rule-struck-down); [Goodwin](https://www.goodwinlaw.com/insights/publications/2026/02/alerts-practices-ba-ftcs-click-to-cancel-rule-gets-new-life)
- Apple external purchase links (US): in Dec 2025 the Ninth Circuit allowed Apple a cost-based commission. In April 2026 it reversed its stay, so the injunction requiring Apple to allow link-outs without its standard commission is active while the district court decides what fee, if any, Apple may charge [F] — [MacRumors Dec 2025](https://www.macrumors.com/2025/12/11/apple-app-store-fees-external-payment-links/); [MacRumors Apr 2026](https://www.macrumors.com/2026/04/29/epic-games-wins-reversal-app-store-fee-battle/)
- Sensor Tower State of Mobile 2026: in 2025 non-game app IAP revenue reached $85.6B (+21% YoY) and overtook games ($81.8B). Generative AI IAP revenue more than tripled to over $5B, with ChatGPT at $3.4B [F] — [TechCrunch](https://techcrunch.com/2026/01/21/consumers-spent-more-on-mobile-apps-than-games-in-2025-driven-by-ai-app-adoption)

### Inferences
- **CAC math (estimate, my calculation from the benchmarks above):** with an iOS H&F CPI of $7.80 and the median about 3% install→payer, cost per payer is about $260. With a hard paywall at about 11% it is about $71. App-store install funnels with freemium mechanics therefore cannot meet the $100 target. A hard paywall or a web quiz funnel is required.
- **Web quiz funnel (rough estimate):** CPM $12–15, CTR about 1–1.5%, so CPC about $1. If roughly 1–3% of clicks buy (quiz completion 50–70% × paywall conversion 2–5%), cost per payer is about $35–100. Reaching ≤$100 is plausible, but paying it back on the first charge requires a first payment of about $100 net. Typical wellness web plans (weekly/4-week, LTV levelling off at $44–55) do not reach that. They pay back over 60–90+ days at best.
- **The first-payment payback rule points the founder to (a) quarterly/annual upfront plans of about $99–$199 on web checkout** (Stripe about 3% vs 15–30% store fee; the US link-out ruling also lets an app send users to web checkout), and **(b) categories where buyers expect to pay that much** (career, test prep, couples, some niche health programs).
- **FTC risk is specific to this funnel style.** The "pick your trial price → 4-week auto-renew" design used by Ukrainian web2app studios is now the subject of an enforcement case. Clear pricing (one disclosed price, upfront term, one-click cancel) costs some conversion but is required for a Belgian company selling to US consumers.
- **Creative fit:** the evidence leans toward UGC-style over polished motion graphics. The founder's motion-design capability fits best where the product itself is the hero: screen-recorded AI output, before/after documents, "watch the AI apply to 50 jobs", progress dashboards. It fits worse in categories built on testimonials (weight loss, relationships). AI-avatar UGC is a workaround with measured downsides (AI faces in end cards) and possible disclosure rules.

### Gaps
- No independent, audited cost-per-trial or cost-per-payer benchmark by category for Meta/TikTok in 2026 was found. Adapty's Q3 2026 Meta benchmark (5K apps) exists, but its category tables were not reachable.
- The full FunnelFox and RevenueCat reports (category LTV tables, price points by category) could not be fetched because their domains are blocked in this session.
- TikTok and YouTube-specific CAC benchmarks for subscription apps were not found.

---

## Q2. AI job search (resume builders, auto-apply agents, interview copilots)

### Takeaway
Demand is acute and rising in 2026: longer unemployment spells, fewer openings than job seekers, and white-collar pay cuts. Willingness to pay is high and front-loaded, with monthly plans around $20–35 and annual upfront billing common. That makes this one of the few categories where a $100–200 CAC can be paid back on the first charge. The general tools are crowded (Final Round, Jobright, Teal, LazyApply and many clones) and carry reputational and billing-complaint risk. Narrow audience niches still have room.

### Cited Findings
- US labor market in 2026: median unemployment spell rose from about 8.9 weeks (2023) to 11.1 weeks (2026) and the average from 20.4 to 25.1 weeks. Long-term unemployed rose 68% from 1.1M to 1.9M [F] — [CPA Practice Advisor](https://www.cpapracticeadvisor.com/?p=192985)
- The vacancy-to-unemployment ratio fell to about 0.9 (fewer openings than unemployed people). Established workers are doing well, while people trying to break in or move "face hurdles" [F] — [Indeed Hiring Lab 2026 trends](https://hiringlab.org/2025/11/20/indeed-2026-us-jobs-hiring-trends-report/); [Hiring Lab Feb 2026](https://hiringlab.org/2026/02/19/february-2026-labor-market-update-new-year-same-resolutions/)
- 40% of white-collar workers who switched jobs at end-2025 took pay cuts of more than 10%, the highest in at least 10 years (Revelio Labs) [F] — [Yahoo Finance](https://finance.yahoo.com/economy/articles/white-collar-workers-now-taking-103000172.html)
- Final Round AI (interview copilot, founded 2023, $6.88M raised) is reported at $10M ARR, up from $1M in about 18 months. The ARR tracker's method is unclear [E] — [ARR Club](https://www.arr.club/final-round/final-round-reaches-10m-arr); [CB Insights](https://www.cbinsights.com/company/final-round-ai)
- Final Round complaints: competitor-run reviews say a "$25/month" price is billed as a full annual subscription upfront. As of Oct 2026, 27% of 277 Trustpilot reviews were one-star, citing surprise charges, refunds denied under a 3-day guarantee and cancellation trouble. Another source says 3.5/5 with 21% one-star. These sources are competitors, so they are self-interested [E] — [Interview Coder review](https://www.interviewcoder.co/blog/final-round-ai-review); [MockInterviewPro review](https://www.mockinterviewpro.com/reviews/final-round-ai); [Trustpilot](https://www.trustpilot.com/review/finalroundai.com)
- Employers are reported to be deploying detection for live AI interview assistance and treating its use as grounds for disqualification. Google reportedly retired its free Interview Warmup tool in April 2026. Both claims come from low-authority blogs [E, unverified] — [Your Career Place](https://yourcareerplace.com/ai-interview-copilots-in-2026-are-candidates-cheating-or-just-surviving-an-unfair-game/); [Seeduplex](https://seeduplex.io/blog/ai-interview-cheating-banned)
- Jobright.ai (AI job-search copilot/agent): $7.7M raised, the latest round $3.2M in June 2025 led by Translink with Indeed's venture arm. It reports 500k+ users by June 2025 "without any paid advertising" (self-reported). Trustpilot shows 4.8/5 from about 3,600 reviews as of Oct 2026 [F/E] — [Jobright blog](https://jobright.ai/blog/is-jobright-legit/); [The Register](https://www.theregister.com/2025/06/24/ai_may_take_jobs_but/); [6figr review Oct 2026](https://6figr.com/blog/?p=810); [CB Insights](https://www.cbinsights.com/company/jobright/financials)
- Jobright started out targeting foreign workers in the US job market (2024) [F, OLD] — [TechCrunch 2024](https://techcrunch.com/2024/06/25/jobright-uses-ai-to-help-foreign-workers-navigate-the-us-job-market)
- Auto-apply app pricing examples: one app charges $34.99/month or $14.99/week. Another tool has a free tier (10 applications/month) and paid plans from $19.99/month. Jobscan's auto-apply requires approval before each submission [F] — [Jobs AI App Store listing](https://apps.apple.com/app/id6751920695); [Blaze roundup](https://blaze.today/blog/ai-job-application-tools/); [Jobscan](https://jobscan.co/blog/auto-apply-job-tools)
- Resume builder funnel pricing: Resume.io is reported at $2.95 for a 7-day trial, then $29.95 every 4 weeks. A plaintiff firm is investigating "dark pattern" sign-ups at AI resume builders [F/E] — [PitchMeAI](https://pitchmeai.com/blog/manage-resume-io-subscription); [Migliaccio & Rathod investigation](https://classlawdc.com/?p=116785)
- FunnelFox identifies "Finance & Career" as the fastest-growing web2app category in 2026 [V] — [GlobeNewswire](https://www.globenewswire.com/news-release/2026/01/20/3221719/0/en/FunnelFox-Releases-the-State-of-Web2app-2026-Report.html)

### Inferences
- **Economics fit is the best of all categories reviewed:** job seekers accept $25–35/month, and quarterly or annual upfront plans of about $60–$150 are normal. The pain is urgent, so conversion happens fast. Churn is high by design (users stop paying once hired), so LTV is roughly the first one or two charges. That matches the "payback on first payment" rule.
- **Saturation:** high for generic resume builders (also an SEO/Google-intent market covered by another researcher) and for interview copilots, which carry reputational and anti-cheating risk. Moderate for auto-apply agents, where many clones exist but quality is poor (ATS coverage gaps reported for Workday/iCIMS).
- **Whitespace angles (hypotheses, not validated):** vertical job copilots for licensed or shift-based workers who apply across many portals (nurses/travel nurses, teachers leaving teaching, federal/government workers displaced in 2025–26, veterans, 50+ white-collar workers facing age bias); Spanish-language job search for US Hispanic workers; "career change" programs that bundle resume, portfolio and interview drills (practice, not live cheating).
- **Creative fit:** strong for motion design and screen-capture ads (the product output is visual: before/after resumes, application counters, interview drills). Google Search intent ("resume builder", "interview questions") is also a natural second channel for a Google Ads agency.
- **Risks:** billing complaints and FTC/ROSCA exposure if trial-to-auto-renew is used; reputational exposure for live interview copilots; LinkedIn/ATS terms of service for auto-apply bots.

### Gaps
- No Meta/TikTok ad-spend estimates for Final Round, Jobright, Teal or Kickresume were found. No CAC data for this category was found.
- Teal, Kickresume and LazyApply revenue or subscriber counts were not found.
- The claim of employer AI-copilot bans comes from low-authority sources only.

---

## Q3. Weight-loss companion apps, GLP-1 trackers (non-prescribing), and home fitness programs (wall pilates, walking)

### Takeaway
Health & Fitness is by far the largest web2app/Meta category (about 5x the next), so it is proven but also the most saturated. Its median first-year revenue per payer ($24–36) and weekly/monthly LTV ($44–55) fall short of a $100 CAC unless pricing is front-loaded. GLP-1 companion apps form a young, still-fragmented sub-niche led by organically grown Shotsy. Wall pilates and walking apps are dominated by Ukrainian studios (BetterMe, Welltech) that mass-produce creatives.

### Cited Findings
- Health & Fitness has about 196 high-volume web2app funnels, about 5x the next category, driven by Fitness, Mental Health and Nutrition [V] — [FunnelFox via search excerpt](https://funnelfox.com/state-of-web2app/)
- FunnelFox analyzed more than 75,000 BetterMe web2app ads, using creative count as a proxy for spend [V] — [FunnelFox blog](https://blog.funnelfox.com/betterme-web2app-ads-analysis/)
- **Shotsy (GLP-1 tracker):** built by solo engineer Aja Beckett (her 7th app). Growth was organic (r/GLP-1 subreddit, ASO on "GLP-1 tracker") rather than paid ads. It raised $2M from VCs for marketing and to "compete with copycats" [F] — [RevenueCat Launched podcast](https://www.revenuecat.com/blog/growth/aja-beckett-shotsy-launched-podcast-2025); [Business Insider via Ground News](https://ground.news/article/a-software-engineer-built-an-app-for-tracking-her-weight-loss-shots-in-8-months-its-crossed-100-000-downloads-and-has-2-million-from-vcs)
- Shotsy estimates: about $300K/month and 30K+ downloads/month (Adapty, Oct 2026). Screensdesign estimates $350K/month and 45K installs/month, while AppGoblin says about $10K+/month. Pricing is $9.99–14.99/month and $39.99–59.99/year. Google Play has about 300K downloads [E] — [Adapty paywall library](https://adapty.io/paywall-library/shotsy-glp-1-tracker/); [Screensdesign](https://screensdesign.com/discover/apps/shotsy-glp-1-tracker/); [AppGoblin](https://appgoblin.info/apps/6499510249)
- GLP-1 companion app directory: 20 apps, typical revenue about $81K/year (range $2K–$4.7M), Shotsy $4.7M, MeAgain $1.9M, typical founding year 2025. The source is unnamed, so this is low-confidence [E] — [Trends.vc](https://trends.vc/opportunities/glp-1-companion-apps)
- **Cal AI (AI photo calorie tracker):** 15M+ downloads and over $30M annual revenue in under two years (MyFitnessPal statement to TechCrunch). Acquired by MyFitnessPal (announced March 2026; close date reported as Dec 2025 or Mar 2026). ARR Club lists $50M ARR in Mar 2026, and one case study cites $5.7M in Jan 2026 alone [F/E] — [eWeek](https://www.eweek.com/de/news/myfitnesspal-acquires-cal-ai-teen-founders/); [TechCrunch](https://techcrunch.com/?p=3098039); [ARR Club](https://www.arr.club/cal-ai/cal-ai-hit-50m-arr); [Superframeworks](https://superframeworks.com/case-study/cal-ai)
- Cal AI clones are small. LensCal self-reports about $72K in 30-day revenue on TrustMRR, and other clones (EasyCal, Calsera) show no meaningful revenue [E] — [TrustMRR LensCal](https://trustmrr.com/startup/lenscal); [TrustMRR EasyCal](https://trustmrr.com/startup/easycal-ai)
- Wall pilates apps: several AppGoblin listings are under $10K/month. Screensdesign lists "Pilates at Home, Wall Pilates" at about $95K [E] — [AppGoblin](https://appgoblin.info/apps/6462659259); [Screensdesign](https://screensdesign.com/apps/pilates-at-home-wall-pilates/)
- WalkFit (Welltech) estimates range from $10K+/month (AppGoblin, about 508K MAU) to $400–550K/month (Screensdesign), roughly a 40x spread [E] — [AppGoblin](https://appgoblin.info/apps/1457956232); [Screensdesign](https://screensdesign.com/apps/walking-weight-loss-walkfit/)
- Two Genesis-linked fitness/nutrition brands (MadMuscles, Unimeal) and a fasting app (Harna) are among the apps named in the FTC's June 2026 subscription-trap suit [F] — [The Next Web](https://thenextweb.com/news/ftc-genesis-tech-subscription-schemes)
- **Menopause/perimenopause (adjacent, women 40+):** Flo (80M MAU) put perimenopause tools behind its premium paywall in May 2026. Recharge (20K+ subscription brands) calls menopause an under-served, long-lasting subscription category. Hers (prescribing, so excluded as a model but a demand signal) is on track for $1B+ revenue in 2026 and added menopause plans [F] — [The Next Web](https://thenextweb.com/news/flo-health-perimenopause-tools-awareness-gap); [Recharge](https://getrecharge.com/blog/menopause-subscription-category/); [Athletech News](https://athletechnews.com/hers-menopause-specialty-1b-revenue/)
- Many new small menopause apps launched in 2025–2026 (e.g., MenoPal, Menovation "Women Fitness 40+", SimplYou, NoPause) [F] — [App Store: Menovation](https://apps.apple.com/us/app/-/id6748364240); [App Store: MenoPal](https://apps.apple.com/app/id6753719489)

### Inferences
- **Generic weight loss, pilates, walking or calorie tracking: saturated.** Well-funded studios run thousands of creatives, Cal AI/MyFitnessPal owns AI calorie tracking, and FTC scrutiny is focused on this exact funnel style.
- **GLP-1 companion: demand is real (Shotsy at roughly $3–4M/year est.), but most apps earn little** (directory median about $81K/year). Many are tracker utilities priced at about $40–60/year, which cannot support a $100 CAC. A viable version would be a premium program (e.g., "GLP-1 muscle-preservation and protein plan for women 50+" or "coming off GLP-1 / maintenance program") sold quarterly at about $79–129 through a web funnel. These product angles are hypotheses.
- **Menopause / 40+ women's fitness is the most promising sub-niche** in this group. Demand is evidenced, the audience is the core Facebook demographic (large and cheap to reach), and WTP is higher. Flo's entry is competitive pressure, and claims must stay non-medical.
- **Creative fit:** testimonial and UGC-led (body transformation). The founder's motion-graphics edge is weaker here, and before/after claims bring Meta policy restrictions.

### Gaps
- No verified Meta spend or CAC data for GLP-1 apps. Pep, MeAgain and other GLP-1 competitors' pricing could not be verified.
- Welltech/BetterMe company revenue for 2025–2026 was not found.

---

## Q4. Self-improvement and learning (book summaries, brain training, language/speaking practice, ADHD planners)

### Takeaway
Large, proven web2app markets: Headway claims about $160M revenue, Speak about $100M ARR, Impulse an estimated $1–2M/month. They are dominated by well-capitalized studios, and the FTC's Genesis case (Wisey, Lumi) shows how exposed the "self-help course" funnel is. Generic book summaries and brain training are saturated. AI speaking practice for specific US sub-populations (Spanish-speaking adults learning English for work) and ADHD/neurodivergent planners carry moderate, niche-level opportunity.

### Cited Findings
- **Headway:** a secondary source says about $160M annual revenue and 150M users by 2025, bootstrapped, more than 4x Blinkist's estimated revenue (unverified). Company press says the US is more than half of revenue and targets $1B revenue and an IPO by 2029. The App Store shows 55M+ downloads [F/E] — [Behind the Feature substack](https://behindthefeature.substack.com/p/a-ukrainian-engineer-wrote-a-note); [Web Summit press PDF](https://websummit.com/wp-media/2025/11/Headway_Inc_Emerges_as_One_of_the_Worlds_Fastest-Growing_EdTech_Companies.pdf.pdf); [App Store](https://apps.apple.com/app/id1457185832)
- **Impulse (brain training):** Adapty (2026) estimates about $900K/month and 200K+ downloads/month. Another tracker says about $2M/month [E]. Its CMO said they tested quiz-style web2app funnels but rejected them because web-to-store conversion was too low, and cut CPAs 60% with other tactics [F, OLD ~2021–22] — [Adapty](https://adapty.io/paywall-library/impulse/); [PocketGamer.biz](https://www.pocketgamer.biz/brain-training-impulse-optimise-ua-cpas-post-idfa)
- **Speak (AI speaking practice):** surpassed $100M annualized revenue, mostly consumer plans. $1B valuation (Dec 2024, OpenAI-backed) [F] — [Forbes Australia](https://www.forbes.com.au/news/innovation/this-startup-is-racing-duolingo-to-replace-human-language-tutors-with-ai/); [Benzinga Nov 2025](https://www.benzinga.com/news/topics/25/11/48975908/this-1-billion-ai-startup-backed-by-openai-khosla-ventures-just-hit-100m-revenue-racing-to-beat-duolingo); [TechCrunch Dec 2024](https://techcrunch.com/2024/12/10/openai-backed-speak-raises-78m-at-1b-valuation-to-help-users-learn-languages-by-talking-out-loud)
- **Praktika (AI avatar tutor):** about $20M revenue in the trailing 12 months as of May 2024, 1.2M MAU [F, OLD]. Adapty estimates about $1M/month in 2026 [E] — [TechCrunch 2024](https://techcrunch.com/2024/05/22/praktika-raises-35-5m-to-use-ai-avatars-to-make-learning-languages-feel-more-natural); [Adapty](https://adapty.io/paywall-library/praktika/)
- Language Learning is one of the named high-growth web2app categories in 2026 [V] — [GlobeNewswire](https://www.globenewswire.com/news-release/2026/01/20/3221719/0/en/FunnelFox-Releases-the-State-of-Web2app-2026-Report.html)
- **US Hispanic angle:** Nielsen data cited by DCN shows online retailers spent $363M on English-language ads vs $3.4M on Spanish-language ads in Q1 2025. AdExchanger says advertisers often underserve this audience. Chamba is described as the first bilingual language app for the Hispanic community [F] — [DCN](https://digitalcontentnext.org/?p=45993); [AdExchanger](https://www.adexchanger.com/ctv-roundup/what-advertisers-miss-in-their-quest-to-reach-hispanic-audiences/); [US Chamber](https://uschamber.com/co/good-company/launch-pad/hispanic-app-entrepreneurs-fill-market-void)
- **ADHD planners:** Tiimo had 50K+ paying subscribers in Aug 2024 (14-day trial, $6.1M total funding) [F, OLD]. Inflow raised an $11M Series A in 2023 [F, OLD] — [Tiimo](https://www.tiimoapp.com/resource-hub/tiimo-raises-4-8m-neurodivergent-planner); [PitchBook](https://pitchbook.com/profiles/company/221771-08); [Tiimo Screensdesign](https://screensdesign.com/apps/tiimo-ai-plan-focus-to-do/)
- The FTC alleges Wisey marketed courses claiming to diagnose and treat ADHD symptoms [F] — [dev.ua](https://dev.ua/en/news/genesis-1781753702); [The Next Web](https://thenextweb.com/news/ftc-genesis-tech-subscription-schemes)

### Inferences
- **Book summaries, micro-learning and brain training: saturated.** Headway and Impulse-scale players have large creative operations, and FTC scrutiny of "self-help course" funnels is high. Avoid as a new entrant.
- **Language speaking practice: big winners exist** (Speak, Praktika, Duolingo), but vertical "English for work" products for US Spanish speakers (construction, hospitality, healthcare aides, trucking) look under-advertised. Spanish-language ad competition is far lower per the Nielsen figure. A $100 CAC needs about $99+/quarter or $149+/year upfront, which should be tested.
- **ADHD/neurodivergent planners: moderate.** The demand base is loyal (Tiimo's 50K payers on a small team), but claims must stay away from diagnosis or treatment (the Wisey precedent). Typical price ($6–12/month) gives weak first-payment payback unless sold annually.
- **Creative fit:** language and productivity apps suit motion design and app-screen demos well.

### Gaps
- No 2025–2026 verified revenue for Blinkist, Elevate, Tiimo or Inflow.
- No data on English-learning ad competition aimed at Spanish speakers specifically.
- Hypothesis needing verification (background knowledge, not sourced in this session): US DOT/FMCSA enforcement of English-proficiency rules for CDL truck drivers since 2025 could create an "English for truckers" niche. Check before use.

---

## Q5. AI tutoring / homework help, SAT/ACT prep, kids' reading

### Takeaway
Student homework helpers are dominated by free or cheap AI (ChatGPT, ByteDance's Gauth) and students have low willingness to pay. Avoid. Parent-paid products have much higher WTP: digital SAT prep at $49–149/month or $80–600/year, and AI reading/math coaches for young kids at $15/month or $139/year. These fit front-loaded pricing better, with seasonality (back-to-school, test dates) as the main drawback.

### Cited Findings
- Gauth (ByteDance) earned about $2.3M net in 2024 YTD (to Sept), $200K of it in August [E, OLD]. AppGoblin estimates about 2.3M MAU and $100K+/month (Apr 2026) [E] — [Appfigures 2024](https://appfigures.com/resources/insights/20240920/2-the-ai-study-helper-thats-riding-the-back-to-school-wave); [AppGoblin](https://appgoblin.info/apps/1542571008)
- RevenueCat 2026 Education vertical: Education has the lowest immediate (Day 0) conversion share at 28.5%, and its iOS download-to-paid median is 3.1% [V] — [RevenueCat Education](https://www.revenuecat.com/state-of-subscription-apps-2026-education); [tasu.ai](https://tasu.ai/library/trial-to-paid-conversion-rate-benchmark)
- SAT prep pricing: Acely $49/month billed annually ($588/yr), $99/month quarterly, $149/month monthly, AI tutor included. NextGen AI Digital SAT Prep $79.99/yr after a 7-day trial. "SAT Prep 2026" app $69.99/1 month, $119.99/3 months, $149.99/6 months (non-US storefront). PrepScholar $397–$995 [F] — [PrepScholar vs Acely](https://blog.prepscholar.com/prepscholar-vs-acely-sat); [NextGen App Store](https://apps.apple.com/app/id6756975778); [SAT Prep 2026 App Store](https://apps.apple.com/app/id6447761514); [PrepScholar pricing](https://www.prepscholar.com/sat/s/pricing)
- Ello (AI reading coach, K–3, now PreK–5 with math) is currently $14.99/month or $139/year on the App Store. In 2023 it charged $24.99/month and had 10K families [F; 2023 data OLD] — [App Store](https://apps.apple.com/us/app/read-with-ello/id1536720182); [TechCrunch 2023](https://techcrunch.com/2023/09/07/ai-reading-coach-startup-ello-raises-15-million-to-bolster-child-literacy)

### Inferences
- **Homework helpers for students: saturated and commoditized** (free LLMs, ByteDance distribution). Avoid.
- **Parent-paid test prep (digital SAT/ACT, also state tests, AP, PSAT, ISEE/HSPT private-school entrance exams): promising.** WTP of $100–600 per prep cycle fits CAC $100–200 with first-payment payback. Parents 40–55 are a strong Meta audience. Motion graphics (score-improvement visuals, question walkthroughs) fit well. Niche whitespace: lesser-served exams such as HSPT/ISEE, state 3rd-grade reading tests, and the GED for adults, possibly in Spanish.
- **Kids' reading/math AI coaches: moderate.** Annual pricing of about $139 matches the payback rule, but funded players (Ello) and COPPA/child-data considerations add friction.

### Gaps
- No CAC or ad-spend data for SAT prep or kids' learning apps on Meta.
- No revenue figures for Acely, Ello (2025–26) or other parent-facing AI tutors.

---

## Q6. Personal finance helpers (budgeting, bill negotiation, subscription cancellers, credit-building)

### Takeaway
Big incumbents dominate (Rocket Money 5M+ members, Cleo), and the biggest revenue pools sit next to lending: about 62% of Cleo's revenue is cash-advance fees, which is excluded here. Bank-linking costs and trust requirements are high. Fit for a small passive entrant is poor.

### Cited Findings
- Cleo: about $400M annualized revenue by May 2026 (from a $333M run-rate at end-2025). 2025 revenue was $254.1M, of which about $157M (62%) came from cash-advance express fees and about $90M (35%) from subscriptions. 1.3M paying subscribers at end-2025 [E, Sacra estimates] — [Sacra](https://sacra.com/c/cleo)
- Rocket Money: Premium is pay-what-you-want at about $7–14/month with a 7-day trial. As of Nov 2, 2026, bill negotiation moved to Premium+ at $15/month with no success fee (previously 35–60% of first-year savings). Claims 5M+ members [F] — [Rocket Money help center](https://help.rocketmoney.com/en/articles/2217739-how-much-does-rocket-money-cost); [Rob Berger](https://robberger.com/rocket-money-review/); [Rocket Money](https://www.rocketmoney.com/learn/personal-finance/does-rocket-money-work)
- Competitors: Billshark (about 40% of savings), Trim/OneMain (33% of savings), Experian BillFixer (within a $24.99/month membership), PocketGuard [F] — [Greenlight alternatives](https://greenlight.com/learning-center/reviews/rocket-money-alternatives)
- Sensor Tower: credit and lending app downloads rose 18% YoY in 2025 [F] — [TechCrunch on State of Mobile 2026](https://techcrunch.com/2026/01/21/consumers-spent-more-on-mobile-apps-than-games-in-2025-driven-by-ai-app-adoption)

### Inferences
- Saturated and capital-intensive (Plaid fees, security and trust, customer-support load from billing disputes). Monthly price ($7–15) gives weak first-payment payback. **Verdict: avoid**, except possibly very narrow non-bank-linked tools (e.g., a "subscription audit" from uploaded statements), which remain unvalidated.

### Gaps
- No CAC data for finance apps. Rocket Money's revenue is not disclosed separately from Rocket Companies.

---

## Q7. AI photo/video/voice apps and AI companions

### Takeaway
Both categories are large but are winner-take-most and declining or risky for newcomers. Photo & Video has the lowest trial-to-paid rate (22.2%), and the leading AI photo apps lost downloads in 2025. AI companions earned about $327M gross in H1 2026, with the top 10% taking most of it, plus content-policy, payment-processor, minor-safety and platform risks. Avoid both.

### Cited Findings
- AppTweak 2025: AI-branded photo apps "show signs of market saturation". Remini downloads fell 24.5% YoY and Picsart's 2.6%. The top 500 Photo & Video apps' downloads fell 3.8% [F/E] — [AppTweak report](https://www.apptweak.com/en/reports/most-downloaded-photo-video-apps)
- Photo & Video has the lowest median trial-to-paid rate, 22.2% (RevenueCat 2026) [V] — [tasu.ai](https://tasu.ai/library/trial-to-paid-conversion-rate-benchmark)
- AI companions H1 2026 (Appfigures via Decrypt): romantic/NSFW apps earned about $162.8M (214 apps), general companions about $164.8M, and Zeta ranked #1 at $33M. Cumulative spending since late 2022 is $427.3M. Figures are gross and exclude web-only platforms [E] — [Decrypt](https://decrypt.co/373395/this-is-how-much-your-boyfriend-is-spending-on-ai-girlfriends)
- In 2025, the top 10% of AI companion apps generated 89% of category revenue, and 128 of 337 revenue-generating apps launched in 2025 [E] — [TechCrunch Aug 2025](https://techcrunch.com/2025/08/12/ai-companion-apps-on-track-to-pull-in-120m-in-2025)

### Inferences
- **Verdict: avoid.** High supply growth, concentration among winners, collapsing novelty, and app-store/Meta policy risk (companions). Motion graphics can show AI output well, but the products commoditize quickly as model vendors ship the same features natively.

### Gaps
- No 2026 revenue data for AI voice apps or AI video generators aimed at consumers.

---

## Q8. Pets, parenting/baby, sleep

### Takeaway
Dog training has a proven paid-social and web-funnel winner (Woofz: about $20M in 2024 → about $30M targeted for 2025, 120K subscribers). The category is moderately competitive, with room for problem- or breed-specific programs. Parenting/baby apps have high WTP (Huckleberry's $119.99/year premium) and loyal users, but incumbents are established. Sleep was not researched in depth.

### Cited Findings
- Woofz (dog training): the founder reports $20M gross revenue in 2024 (4x YoY), about $30M expected in 2025, and 120K active subscribers [F, self-reported]. Third-party estimates disagree ($10K+/month on AppGoblin vs about $350K/month on Screensdesign) [E] — [Pulse 2.0 interview](https://pulse2.com/woofz-profile-natalia-shahmetova-interview/); [AppGoblin](https://appgoblin.info/apps/1532020050)
- Woofz growth tactics: Google broad match on "how to train your dog" and a "Don't punish your dog" social campaign. Over 95% of payers went on to download the app (a web-first payment flow) [F] — [Think with Google](https://thinkwithgoogle.com/intl/en-emea/marketing-strategies/app-and-mobile/dog-training-app-awareness)
- Dogo claims 10M+ "parents" and 11M dogs. A Spanish startup registry lists about $4M revenue (2022–23) [F/E, OLD] — [Dogo App Store](https://apps.apple.com/au/app/dog-training-clicker-by-dogo/id1153294767); [Startups ONE](https://startups.one.gob.es/companies/dogo)
- Huckleberry (baby sleep): 5M families. Huckleberry Plus $11.99, Premium $119.99 (likely annual). Revenue is not disclosed. Dealroom estimates $1–10M, and one secondary source says about $1M/month [F/E] — [App Store](https://apps.apple.com/us/app/huckleberry-baby-child/id1169136078); [Dealroom](https://dealroom.co/companies/huckleberry-labs/)

### Inferences
- **Pets: moderate opportunity.** The web-funnel playbook is proven, US pet spending is large, and the motion-graphics fit is good (training step animations). Whitespace hypotheses: reactive or aggressive dogs, separation anxiety, rescue/adopted dogs, senior dogs, cats (under-served). First-payment payback needs a quarterly program of about $60–$100.
- **Parenting/baby: moderate.** Strong annual WTP, but Huckleberry dominates sleep and trust demands (expert credibility) are high. Niche angles: toddler behavior/tantrum programs, picky eating, potty training (time-boxed programs that suit one-time-plus-subscription pricing).

### Gaps
- Sleep apps (Calm, BetterSleep, ShutEye) were not researched because of the tool budget.
- No CAC data for pet or parenting apps.

---

## Q9. Relationships, dating coaching AI, faith/spirituality, quit-habit and looksmaxxing apps

### Takeaway
Faith apps are a large, under-hyped category (Hallow about $40M net in 2025 est., Bible Chat downloads about 10x since early 2024), bought mostly through Apple Search Ads and Christian influencers. Astrology is proven but now carries FTC exposure (Nebula is named in the Genesis suit). Dating "rizz" and looksmaxxing apps grew through TikTok virality and then faded. Couples coaching AI is a crowded field of small apps with one interesting pricing signal: $24.95/month and $249/year.

### Cited Findings
- Hallow: about $40M net revenue in 2025 (Appfigures est.). Peaks at Lent ($10M net in March 2024, $9.7M in April 2025). Downloads look near a ceiling [E] — [Appfigures](https://appfigures.com/resources/insights/hallow-lent-surge-prayer-app-revenue)
- Bible Chat: downloads doubled in 2025 and rose about 10x since early 2024. Best month was March 2025 at $750K net. It bids on about 2,000 US Apple Search Ads keywords, more than double its competitors [E] — [Appfigures 2025](https://appfigures.com/resources/insights/20250418/5-this-is-how-to-drive-demand-for-the-oldest-book-in-the-world)
- Quittr (quit-porn app) reportedly reached $200K/month within 3 months and about $35K in one day, growing through influencers including Christian TikTokers plus Reddit [E, founder posts] — [Indie Hackers](https://indiehackers.com/post/71h2PPGYn1VnPOkj9qi6); [vc.ru](https://vc.ru/growth/1762617-kak-quittr-dorosli-do-35k-den); [Starter Story](https://www.starterstory.com/businesses/quittr/growth-channels)
- Umax (looksmaxxing): about $2M revenue after its early-2024 launch, then monthly revenue fell 52% [E, OLD] — [AppMagic](https://appmagic.rocks/blog/tiktok-trends-non-gaming-apps)
- Rizz (dating reply AI): reported $500K/month run-rate and $10M+ cumulative (April 2025, founder-circle posts), driven by faceless TikTok creator networks (550M views across 15+ accounts) [E] — [Stormy AI](https://stormy.ai/blog/rizz-app-viral-growth-hacking-lessons); [YouMind](https://youmind.com/landing/x-viral-articles/rizz-app-faceless-creator-growth)
- Couples AI coaching pricing: CoupleWork $24.95/month, $64.90/3 months, $249/year; Coupla $9.99/month, $79.99/year; Compatably $9.99/month, $59.99/year. OurCouple self-reports $25K in 30-day revenue (RevenueCat-verified on TrustMRR). LovOn raised an $850K pre-seed [F/E] — [CoupleWork](https://apps.apple.com/app/id6504302751); [Coupla](https://apps.apple.com/us/app/id6753996082); [Compatably](https://apps.apple.com/us/app/compatably/id6748323345); [TrustMRR OurCouple](https://trustmrr.com/startup/ourcouple); [Startups Magazine](https://startupsmagazine.co.uk/index.php/article-lovon-raises-850k-ai-relationship-coach-couples)
- Match Group and Bumble revenue growth has slowed significantly (GV commentary) [F] — [GV](https://www.gv.com/news/ai-romance)
- Nebula was the highest-grossing US astrology app in July 2024 (Statista/AppMagic) [E, OLD]. It is now a named app in the FTC Genesis suit ($45/30-day hidden renewal allegation) [F]. A jobs aggregator also claims Meta blocked Nebula's ad accounts in Aug 2026 [unverified] — [Statista](https://statista.com/statistics/1451664/top-horoscope-apps-us-market-revenue); [Yahoo Tech](https://tech.yahoo.com/apps/articles/ftc-lawsuit-reveals-subscription-scam-194616692.html); [Simplify](https://simplify.jobs/c/OBRIO)

### Inferences
- **Faith/Christian apps: moderate-to-good opportunity.** The audience is large, loyal and older (strong on Facebook), and the content suits AI production and motion design (scripture visuals). WTP is moderate (about $50–70/year typical; specific prices unverified). Whitespace hypotheses: Spanish-language Catholic/Christian daily prayer and Bible study, denomination-specific AI study guides, Christian habit or quit-vice programs (the Quittr angle).
- **Astrology/psychic: avoid** (FTC case, ad-account risk).
- **Dating rizz and looksmaxxing: avoid** for a paid-media entrant. These are fads driven by organic TikTok and decay fast.
- **Couples coaching AI: moderate.** It is crowded with small apps, but the $249/year and $64.90/quarter price points show couples will pay upfront. It is testimonial-driven, though, which suits UGC more than motion design.

### Gaps
- No Hallow or Bible Chat pricing found in this session. No Meta spend data for faith apps.
- Paired and Lasting (couples) revenue not found.

---

## Q10. Home-owner utilities and search-intent "trial-to-subscription" utilities

### Takeaway
Homeowner software subscriptions show little evidence of consumer willingness to pay. Funded players are either services (Casa, about $200/month memberships) or affiliate models (Hint). Search-intent utilities (PDF, resume, forms) monetize well through $1–3 trials that roll into $25–45 four-week plans, but this is the exact pattern the FTC sued over in 2026 (PDF Guru, PDF Master). Low priority for this brief; another researcher covers search-intent utilities.

### Cited Findings
- Casa raised $27M (April 2026) for subscription home maintenance that bundles handymen and AI, which is a human-service model [F] — [Pulse 2.0](https://pulse2.com/casa-raises-27-million-to-automate-home-maintenance-for-monthly-members/amp/)
- Hint (co-founded by Martha Stewart, $10M seed) launched July 2026 as an AI homeowner assistant monetized through affiliate referrals to service providers, not subscriptions [F] — [TechCrunch](https://techcrunch.com/2026/07/29/hint-a-new-AI-startup-co-founded-by-martha-stewart-offers-an-AI-assistant-for-homeowners/); [Fortune](https://fortune.com/2026/05/13/exclusive-martha-stewart-ai-startup-hint-seed-funding-slow-ventures/)
- A home-maintenance app listed for sale had about $30K trailing-12-month revenue at a net loss, with a $30K asking price [F] — [Acquire.com listing](https://app.acquire.com/public/26zdmqbpft-home-maintenance-app-for-homeowners-to-simplify-property-upkeep)
- One home-maintenance company dropped its mobile app because users preferred texting their home manager [F, date unclear] — [TechCrunch](https://techcrunch.com/?p=2561862)
- PDF Guru and PDF Master are named in the FTC Genesis suit [F] — [The Next Web](https://thenextweb.com/news/ftc-genesis-tech-subscription-schemes)

### Inferences
- **Homeowner utilities: weak.** Pain is episodic, consumers expect affiliate/free tools, and paid-software WTP is unproven. Avoid as a subscription. It may suit lead generation (closer to the agency's existing business) rather than a subscription.
- **Search-intent utility trials:** they work, but the trial-to-auto-renew mechanics face active FTC risk. If pursued, use transparent pricing.

### Gaps
- No revenue data for home-value or contractor-quote consumer apps.

---

## Q11. Ranked map for a small entrant (CAC about $100, payback in 2–3 months or on first payment, passive software, US)

### Takeaway
Ranked by fit with the founder's constraints (high first-payment price point, acute need, Meta/Google reach, motion-design creative fit, low regulatory/platform risk, room left for a niche player): **(1) niche AI career and job-search programs, (2) parent-paid test prep, (3) women 40+ / menopause and GLP-1 premium programs (web funnel, quarterly pricing), (4) "English for work" speaking practice for US Spanish speakers, (5) problem-specific dog training, (6) faith/Christian daily-practice apps**, then moderate options (couples coaching, kids' reading, ADHD planners, parenting programs). Avoid: generic fitness/pilates/walking, calorie tracking, book summaries/brain training, astrology, AI photo, AI companions, personal finance, homeowner utilities, rizz/looksmaxxing.

### Cited Findings
(The ranking is an inference. The supporting facts and sources are in Q1–Q10. Key anchors:)
- First-year revenue per payer in Health & Fitness is about $24–36 at the median (RevenueCat 2026) — [RocketShip HQ](https://www.rocketshiphq.com/paywall-optimization-fitness-apps/)
- Web weekly/monthly LTV levels off at $44–55 (FunnelFox) — [FunnelFox blog](https://blog.funnelfox.com/real-revenue-impact-of-web2app/)
- Hard paywall converts about 11% vs freemium about 2% — [arpubrothers/RevenueCat](https://arpubrothers.com/blog/revenuecat-subscription-app-report-2026/)
- Finance & Career is the fastest-growing web2app category, and the US is 63.6% of web2app revenue — [GlobeNewswire](https://www.globenewswire.com/news-release/2026/01/20/3221719/0/en/FunnelFox-Releases-the-State-of-Web2app-2026-Report.html)
- FTC Genesis suit (June 2026) targets astrology, self-help/ADHD, fitness, nutrition and PDF funnels — [FTC](https://ftc.gov/news-events/news/press-releases/2026/06/ftc-sues-stop-sprawling-enterprise-operating-unlawful-subscription-schemes)
- High upfront price points observed: SAT prep $588/yr (Acely), couples coaching $249/yr (CoupleWork), Ello $139/yr, Huckleberry $119.99, Final Round annual-upfront billing — see Q2, Q5, Q8, Q9

### Inferences
Ranked table (my judgment; "Saturation" and "Whitespace" are qualitative):

| # | Category | Demand evidence | Typical pricing | First-payment payback at $100–200 CAC? | Saturation | Creative fit for AI motion design | Whitespace angles (hypotheses) | Verdict |
|---|---|---|---|---|---|---|---|---|
| 1 | AI career / job-search programs (resume + auto-apply + interview *practice*) | Unemployment spells 11.1 wks, V/U 0.9, Final Round ~$10M ARR [E], Jobright 500K users | $20–35/mo; annual/quarterly upfront common | Yes, with quarterly/annual upfront | High (generic); medium (vertical) | Strong (screen demos, before/after) | Nurses, teachers leaving teaching, federal workers, veterans, 50+ professionals, Spanish-speaking; Google Search as second channel | **Top pick**, with transparent billing and practice not live cheating |
| 2 | Parent-paid test prep (digital SAT/ACT, PSAT, ISEE/HSPT, GED) | Acely $49–149/mo; many AI-tutor apps | $80–600 per cycle | Yes | Medium | Strong (score charts, walkthroughs) | Private-school entrance exams, GED in Spanish, state tests | **Strong**, seasonal |
| 3 | Women 40+ / menopause fitness & GLP-1 premium programs | Flo, Hers, Recharge signals; Shotsy ~$300K/mo [E] | Trackers $40–60/yr (too low); programs need $79–129/quarter | Only with premium quarterly or annual program | High (generic weight loss), medium (menopause, GLP-1 maintenance) | Medium (UGC and testimonials win) | GLP-1 muscle and protein for 50+, post-GLP-1 maintenance, perimenopause strength | **Good if priced as a program**; avoid medical claims |
| 4 | AI speaking practice, "English for work" (US Spanish speakers) | Speak $100M ARR; Spanish ad spend tiny vs English | $15–20/mo; $80–150/yr | Borderline; needs annual upfront | High (general), low (vertical, Spanish-language) | Strong | Construction, healthcare aides, hospitality, CDL drivers (verify) | **Promising niche** |
| 5 | Dog training (problem-specific) | Woofz $20M (2024) → ~$30M (2025) [F self-reported] | Program/subscription | Borderline; quarterly program | Medium | Strong (animated training steps) | Reactive dogs, separation anxiety, rescue dogs, cats | **Moderate-good** |
| 6 | Faith / Christian daily practice | Hallow ~$40M (2025) [E]; Bible Chat ~10x downloads | ~$50–70/yr (unverified) | Weak (annual only) | Medium | Strong (scripture visuals) | Spanish-language Catholic/Christian, quit-vice faith programs | **Moderate**; LTV good, first payment low |
| 7 | Couples / relationship coaching AI | Many small apps; $249/yr price exists | $10–25/mo; $60–249/yr | Possible at the $249/yr tier | Medium-high | Weak (UGC/testimonial) | Pre-marriage, couples with kids, 50+ couples | Moderate |
| 8 | Kids' reading/math AI coach | Ello funded, $139/yr | $15/mo; $139/yr | Possible annually | Medium | Strong | Bilingual reading, dyslexia-friendly | Moderate (COPPA friction) |
| 9 | ADHD / neurodivergent planners | Tiimo 50K payers (2024) | $6–12/mo | Weak | Medium | Strong | Adult women late-diagnosed, students | Moderate-weak; no health claims |
| 10 | Parenting programs (toddler behavior, potty, picky eating) | Huckleberry 5M families, $119.99 | $12/mo; $120/yr | Possible annually | Medium | Medium | Time-boxed programs | Moderate |
| 11 | Generic fitness / pilates / walking / calorie AI | Largest web2app vertical; Cal AI $30–50M acquired | Weekly/4-week | No (LTV $44–55) | **Very high** | Medium | Only via the niches in row 3 | **Avoid generic** |
| 12 | Book summaries / brain training / micro-learning | Headway ~$160M claimed; Impulse ~$1–2M/mo [E] | Weekly/annual | No | **Very high** + FTC (Wisey, Lumi) | Strong but crowded | Few | **Avoid** |
| 13 | Astrology / psychic | Nebula #1, FTC-named | $45/30 days alleged | n/a | High + legal | — | — | **Avoid** |
| 14 | AI photo/video, AI companions | Remini −24.5% downloads; companions top-10% take 89% | Weekly | No | **Very high** + platform risk | Strong but commoditized | — | **Avoid** |
| 15 | Personal finance / bill negotiation | Rocket Money 5M+, Cleo (lending-heavy) | $7–15/mo | No | High; capital-intensive | Medium | — | **Avoid** |
| 16 | Homeowner utilities | Casa (service), Hint (affiliate); $30K/yr app on Acquire | Unproven | No | Low supply because of low demand | Medium | Lead-gen rather than subscription | **Avoid as subscription** |
| 17 | Rizz / looksmaxxing / quit-habit fads | Umax −52%; Rizz/Quittr organic TikTok | Weekly | Possible but fades | Fad cycles | Weak (faceless TikTok) | — | **Avoid for paid media** |

Cross-cutting recommendations (inferences):
- Sell **web-first (Stripe) with a hard paywall and a disclosed quarterly or annual upfront price**, deliver through a simple app or web app, and send purchase events server-side to Meta (CAPI). This is the only structure in the evidence that matches "CAC about $100 and payback on first payment".
- Do not copy the "choose your trial price → 4-week auto-renew" pattern. It is the center of FTC enforcement in 2026.
- Expect AI-generated UGC-style ads to beat pure motion graphics in wellness and relationship categories. Motion graphics and screen demos are more competitive in career, test prep, language and pet training. Test both formats.
- Google Ads (the agency's core skill) works as a second channel mainly where there is search intent: job search/resume, SAT prep, dog training ("how to train your dog" broad match was Woofz's lever), English courses.

### Gaps
- No category-level CAC or ROAS data observed for Meta/TikTok/YouTube in 2026. All CAC feasibility judgments above are derived estimates, not observed figures.
- No Meta Ad Library counts per category were gathered (needs a manual Ad Library or tool scan for terms such as "resume", "GLP-1", "menopause", "SAT", "dog training", "Bible").
- TikTok and YouTube-specific evidence is thin. Most cited growth stories (Rizz, Quittr, Cal AI) rely on organic or influencer TikTok rather than paid TikTok ads.
- Several revenue numbers rest on third-party estimates that disagree by 10–40x (Shotsy, WalkFit, Headway, Woofz). Treat every [E] figure as an order of magnitude at best.
