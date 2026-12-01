# Benchmark: prospectcrew.app and comparable "productized AI / done-for-you" B2B SaaS scaling in the US via paid acquisition (as of 2026-12-01)

Method and access notes (read first):
- Research date: 2026-12-01. Anything dated before 2025 is flagged **[DATED]**.
- prospectcrew.app (and www.prospectcrew.app) could not be opened from this research environment: the outbound proxy refused the connection (HTTP 403 on CONNECT). WebFetch was also refused for web.archive.org, bigideasdb.com and dev.to, and Reddit is not reachable by the search tool. **To verify ProspectCrew first-hand, prospectcrew.app must be allowed in the session's network settings, or the founder can paste the landing/pricing page text.**
- The Meta Ad Library and Google Ads Transparency Center were **not** checked directly (both are JS/login-gated and outside the reachable network here). Paid-ads evidence below comes only from third-party ad trackers or press; where none was found, this is stated.
- Most revenue figures are founder-reported or from aggregators (Latka, TrustMRR mirrors, teardown blogs). TrustMRR is Stripe-connected ("verified") but has known staleness issues (see Q4). Verified = primary or payment-verified source; Estimate/claim = everything else, labelled as such.

## Q1. What exactly does prospectcrew.app do?

### Takeaway
ProspectCrew could not be verified: the site is unreachable from this environment and is not indexed by the web search tool, nor found on Product Hunt, X, LinkedIn, YouTube, G2, IndieHackers or TrustMRR. Its pricing, founders, launch date, traction and ad activity are all unconfirmed; the only name match found is an unlinked GitHub "ProspectCrew Worker" beta release.

### Cited Findings
- A direct web search for "prospectcrew.app" returned no page for the domain itself; results were unrelated (e.g., a motocross "Prospect" app; similarly named apps) — [search results incl. MX Sports](https://mxsports.com/2026/02/17/mx-sports-and-vurbmoto-announce-partnership-naming-prospect-app-the-official-fan-engagement-platform)
- The only name match: a GitHub repo "ProspectCrew-releases" by user `anantharyo` publishing **"ProspectCrew Worker v0.1.0"**, a pre-release described only as a "Windows x64 beta worker package", released 18 Sep (year not shown), with no link to prospectcrew.app or any website, and no description of what the worker does — [GitHub release](https://github.com/anantharyo/ProspectCrew-releases/releases/tag/v0.1.0). **Relation to prospectcrew.app unconfirmed.**
- Searches restricted to x.com, linkedin.com, producthunt.com, trustmrr.com, indiehackers.com, youtube.com, facebook.com and g2.com returned no ProspectCrew SaaS; only unrelated "Prospect"-named entities (a dance crew, ProspectEye, Prospect CRM) — [G2 Prospect CRM (unrelated)](https://www.g2.com/products/prospect-crm/reviews); [ProspectEye on X (unrelated)](https://x.com/prospecteye)
- "Crew" is the standard term for a multi-agent workflow in the CrewAI framework, which even publishes a "Prospect Analysis Crew" template (agents that research target companies) — [CrewAI template](https://www.crewai.com/templates/prospect-analysis-crew)
- Similarly named AI prospecting tools exist and could be confused with it: Prospect AI (prospectai.co, AI SDR that scans buying signals, ranks accounts, drafts sequences), Prospectory (prospectory.ai) — [prospectai.co](https://prospectai.co/); [prospectory.ai](https://prospectory.ai/)

### Inferences
- The name ("Prospect" + "Crew") plus the GitHub "worker" package suggests (unverified) an AI multi-agent "crew" that finds and/or contacts prospects, possibly with a desktop worker running locally (e.g., browser/LinkedIn automation that avoids cloud IP bans, a pattern common in LinkedIn tools). Treat this as a hypothesis only.
- The absence of any index footprint (no Product Hunt, no reviews, no TrustMRR listing, no press) suggests a very young product (likely launched in late 2025 or 2026) or one that gets its traffic from ads and direct outreach rather than SEO/communities. That fits the founder's interest in "ads-driven" SaaS, but it cannot be confirmed.
- For the benchmark, the closest verifiable archetypes for an "AI prospecting crew" are Gojiberry AI, PROSP, AiSDR, Artisan and Upscale System (Q3/Q4).

### Gaps
- Target customer, headline/promise, pricing tiers, trial/demo model, guarantees, onboarding, page structure, founders, launch date, traction: **all unknown**, because the site could not be opened (proxy 403) and there is no third-party coverage.
- Whether ProspectCrew runs Google or Meta ads: not checkable here (no Ad Library or Transparency Center access; no third-party ad-tracker page found).
- Whether the GitHub "ProspectCrew Worker" is the same product: unknown. The GitHub API for that repo was blocked in this session.

## Q2. What is the common "pattern" of this SaaS style?

### Takeaway
The comparables share one recipe: an "AI employee/agent" that replaces a specific role (SDR, receptionist, SEO writer, ads manager, UGC creator), sold on an outcome (meetings, answered calls, warm leads, published articles, booked jobs), usually aimed at a niche, with a simple UI and recurring pricing. Prices fall into two clusters: self-serve at $49–$299/month with a free trial, and demo/sales-led at about $900–$2,500+/month. Entry prices are under downward pressure in 2026.

### Cited Findings
- **Role replacement / "AI employee" framing:**
  - Sintra sells 12 character-named "Helpers" (chat assistants for social media, email, SEO and support) — [enrichlabs Sintra review](https://www.enrichlabs.ai/blog/sintra-ai-review)
  - Marblism sells "AI employees" at roughly $24–$44/month — [enrichlabs Marblism review](https://www.enrichlabs.ai/blog/marblism-review); [crevio](https://crevio.co/blog/marblism-review)
  - Artisan sells "Ava", an AI BDR — [marketbetter Artisan review 2026](https://marketbetter.ai/blog/artisan-ai-review-2026/)
  - Avoca markets an "AI workforce" for the trades — [yespress Avoca](https://yespress.io/avoca)
- **Outcome-based promises:**
  - Gojiberry: AI agents "find warm leads from buying signals (engagement, lookalikes, website visitors) and contact them on LinkedIn and email" — [runwhatworks review](https://runwhatworks.com/blog/gojiberry-ai-review)
  - AEO Engine: "makes you the answer in AI Overviews, ChatGPT, and Google" — [PulseMRR AEO Engine](https://pulsemrr.app/startup/aeo-engine)
  - Avoca books jobs, confirms appointments, runs promotional campaigns and coaches CSRs, and is "on track to book $1B in jobs" in 2026 — [Enterprise DNA](https://enterprisedna.co/resources/news/avoca-voice-ai-trades-unicorn-2026/); [idlen.io](https://www.idlen.io/news/avoca-ai-1-billion-valuation-kleiner-perkins-services-economy-voice-agents-april-2026/)
- **Niche/vertical targeting:**
  - Rosie targets home services — [contractortoolstack](https://contractortoolstack.com/software/rosie/)
  - Avoca targets HVAC/plumbing/roofing with a ServiceTitan integration — [krasa.ai](https://www.krasa.ai/news/avoca-ai-125-million-series-b-1-billion-valuation-services-economy)
  - Owner.com targets independent restaurants — [Bloomberg, May 2025](https://www.bloomberg.com/news/articles/2025-05-13/restaurant-tech-startup-owner-com-hits-1-billion-valuation)
- **Low-ticket self-serve cluster:**
  - Rosie: $49 (250 min), $149 (1,000 min) and $299 (2,000 min) per month, 7-day free trial, overage auto-upgrades to the next tier — [getmacha Rosie guide](https://www.getmacha.com/blog/rosie-complete-guide); [oncrew.ai](https://oncrew.ai/blog/rosie-ai-pricing-2026)
  - Gojiberry Pro: $99/month (2 AI agents, 2 LinkedIn seats, up to 1,800 prospects/month; +$59 per extra agent, +$29 per extra lead source) — [zen-mode review](https://www.zen-mode.io/reviews/gojiberry)
  - PROSP: $79.99 → $39.99 per LinkedIn account per month, free trial with no credit card — [prosp.ai](https://www.prosp.ai/)
  - Outrank: $99/month for 30 articles — [appliedaihub teardown](https://appliedaihub.org/ai-digests/case-studies/outrank/)
- **High-ticket cluster:**
  - AiSDR: Solo $250, Explore $900, Scale $2,500 per month (competitor-sourced, via Artisan's blog; another review says it "starts at $750/mo") — [Artisan blog on AiSDR](https://www.artisan.co/blog/aisdr-pricing-and-reviews); [moderninbound](https://moderninbound.com/blog/artisan-vs-aisdr)
  - Artisan "typically lands between $1,000 and $2,500 per month", sold through sales (July 2026 index) — [cleanlist.ai pricing index](https://www.cleanlist.ai/blog/2026-07-23-ai-sdr-pricing-statistics)
  - Groas autonomous Google Ads agent: $1,499/month per service, flat, no lock-in (vendor) — [groas.com](https://groas.com/post/google-ads-agency-vs-ai-in-2026-the-real-cost-and-performance-comparison)
- **Price compression signal:** Artisan's Ava 2.0 relaunch reportedly cut entry pricing about 10x, from $2,500/month to $250/month, and opened self-serve signup (May 2026 review) — [marketbetter.ai](https://marketbetter.ai/blog/artisan-ai-review-2026/)
- **Benchmark for "AI vs agency" pricing in ads management:** one 2026 guide says most SMBs pay $99–$649/month for software-only AI ad tools versus $1,500–$5,000/month for a fully managed service, and agency fees of 10–20% of ad spend — [battlebridge](https://battlebridge.com/blog/what-does-ai-ad-management-cost-in-2026/); [automationatlas](https://automationatlas.com/blog/how-much-does-ai-ad-management-cost) (the search summary did not pin which of these two carried the figures)

### Inferences
- The "style" is best described as **"service-as-software"**: package the output of a job the SMB would otherwise hire for (an SDR, receptionist, content writer or ad manager), give it a persona, price it as a fraction of that salary or retainer, and promise a countable outcome.
- **Price follows the sales motion.** Self-serve plus free trial clusters at $49–$299. The $900–$2,500+ tier is almost always behind "book a demo" (AiSDR, Artisan, Groas, Avoca, Owner). For the founder's $200–$2,000/month target, the funnel is likely *ad → VSL/landing → demo call → paid onboarding*, not ad → card checkout.
- Vertical depth (ServiceTitan integration, restaurant ordering, trades scripts) is what separates the VC-scale winners (Avoca, Owner) from the generic tools that are getting cheaper (Artisan's 10x entry cut, Rosie at $49).

### Gaps
- No verified data on landing-page guarantees (e.g., "X meetings or money back") across comparables. This needs a direct look at the landing pages, which were not reachable here.
- Owner.com's and Avoca's exact price points were not found in this session.

## Q3. Which comparable SaaS are currently acquiring SMB/mid-market US customers, and what evidence is there of paid ads?

### Takeaway
About 20 comparables have usable data (below). Hard evidence of paid social is thin: only Sintra's Meta ads were confirmed, via a third-party tracker. The strongest disclosed acquisition engines are outbound sales (Owner.com), sales teams (Arcads), LinkedIn lead magnets (Gojiberry) and affiliate/creator marketing (Instantly). Claims that these products scale mainly through paid ads should be treated as unverified until the Meta Ad Library is checked.

### Cited Findings
Comparables table (price, traction and evidence of acquisition channel):

| # | Product (URL) | What it does / target | Price points | Acquisition-channel evidence | Traction (label) |
|---|---|---|---|---|---|
| 1 | Gojiberry AI (gojiberry.ai) | AI agents detect LinkedIn/web buying signals and run outreach; founders/B2B sales teams | Pro $99/mo; add-ons $59/$29 — [zen-mode](https://www.zen-mode.io/reviews/gojiberry) | A free "blueprint" lead-magnet post reportedly added $5K MRR in under 24h at no cost (organic LinkedIn) — [siela.in teardown](https://siela.in/blog-gojiberry-ai-growth-teardown) | YC profile: $0 → $112K MRR in 9 months, 44% MoM (claim) — [YC](https://ycombinator.com/companies/gojiberry-ai); ~$424K MRR on TrustMRR per a dev.to dataset (could not open; snippet only) — [dev.to](https://dev.to/storeintel/we-analyzed-60-stripe-verified-saas-startups-on-trustmrr-tech-stacks-mrr-vs-one-time-sales--54h7) |
| 2 | PROSP (prosp.ai) | LinkedIn outreach automation (French; founded 2025) | $79.99 / $59.99 / $39.99 per account per mo; free trial, no card — [prosp.ai](https://www.prosp.ai/) | Not found | **TrustMRR (Stripe-verified): $98,483 last 30 days, $128,005 MRR, 1,108 active subs, listed for sale at $1M** — [TrustMRR](https://trustmrr.com/startup/prosp) |
| 3 | AiSDR (aisdr.com) | AI SDR (email/LinkedIn), SMB/mid-market | $250 / $900 / $2,500 per mo (competitor-sourced) — [Artisan blog](https://www.artisan.co/blog/aisdr-pricing-and-reviews) | Not found | ~$188.8K MRR on TrustMRR per dev.to dataset (snippet) — [dev.to](https://dev.to/storeintel/we-analyzed-60-stripe-verified-saas-startups-on-trustmrr-tech-stacks-mrr-vs-one-time-sales--54h7); $500K ARR Sep 2023 **[DATED]** — [newmarketpitch](https://newmarketpitch.com/blogs/news/ai-sales-agents-top-revenue) |
| 4 | Artisan (artisan.co) | "Ava" AI BDR | Was ~$2,500/mo entry, cut to $250/mo self-serve (May 2026); typical $1K–2.5K/mo — [marketbetter](https://marketbetter.ai/blog/artisan-ai-review-2026/); [cleanlist](https://www.cleanlist.ai/blog/2026-07-23-ai-sdr-pricing-statistics) | Not verified in this session | $25M Series A (Glade Brook) Apr 2025 with 250 customers / $5M ARR; ~$9M ARR Apr 2026 per a tracker (claim) — [agentsdr.ai](https://agentsdr.ai/blog/ai-sdr-startups-by-revenue-who-actually-books-meetings/) |
| 5 | 11x (11x.ai) | AI SDR "Alice" / AI phone rep | Not found | n/a | Claimed ~$10M ARR; TechCrunch (Mar 2025) reported trial contracts counted as ARR and non-customer logos; an ex-employee put it nearer $3M; 70–80% churn among inbound customers alleged; 11x said 79% retention — [ai-founder-atlas](https://ai-founder-atlas.pages.dev/cases/11x/); [deathtocoldemails](https://deathtocoldemails.com/ai-sdr-post-mortem/) |
| 6 | Instantly.ai | Cold-email infrastructure + lead DB | Not captured | "Genius customer acquisition strategy" teardown (channel detail not captured) — [whatastartup](https://whatastartup.substack.com/p/how-this-cold-email-saas-instantly) | Bootstrapped; $200K MRR in 6 months with 2,900 customers; $2.4M ARR in 9 months; $20M ARR Feb 2025 (claims) — [startupspells](https://startupspells.com/p/instantly-ai-cold-email-saas-growth-playbook); [arr.club](https://www.arr.club/signal/instantly-ai-arr-hit-20m); "$40M+ by 2025" (unverified) — [ideaindex](https://www.ideaindex.so/case-studies/instantly-ai) |
| 7 | Smartlead | Cold-email automation | Not captured | n/a | $20M ARR in 2025, bootstrapped (self-reported, unverified) — [revenueflow](https://www.revenueflow.com/blog/smartlead-bootstrapped-gtm-teardown) |
| 8 | Upscale System LLC | Outbound sales system (outreach, enrichment, nurture, follow-up) / CRM + lead gen for B2B | Not found | Not found | $124,070 MRR (TrustMRR ranking) vs $92.1K per 30 days (~$1.1M ARR) — [neewp TrustMRR mirror](https://neewp.com/en/product/trustmrr-upscale-system-llc) |
| 9 | Arcads (arcads.ai) | AI UGC video ads for performance marketers/brands | Not captured | Growth credited to "AI video ads **and a sales team**" — [founderpath](https://founderpath.com/resources/romain-torres-arcads-10m-arr-ai-video-ads-sales) | $6M ARR (May 16, 2025) → $10M ARR (Nov 14, 2025) with a team of 8, bootstrapped then $16M seed (Eurazeo); 6,000+ customers — [Latka interview](https://getlatka.com/companies/arcads.ai/interviews/arcads-romain-torres-2025); $15M ARR (less reliable) — [Latka](https://getlatka.com/companies/arcads.ai#funding) |
| 10 | Sintra AI (sintra.ai) | 12 "AI helpers" for SMB marketing/admin | Low-ticket monthly (exact price not captured) | **Meta ads confirmed:** running on Facebook, Instagram, Messenger, tracked since Mar 25, 2025 — [adrio.ai Sintra Facebook ads](https://adrio.ai/facebook-ads/sintra-ai/113229318341221) | "$12M+ ARR within ~12 months" (secondary, unverified; claim on one of [arahi.ai](https://arahi.ai/blog/sintra-ai-vs-marblism-vs-arahi-ai) / [agently.dev](https://agently.dev/blog/sintra-ai-vs-marblism), not pinned) |
| 11 | Marblism (marblism.com) | "AI employees" for SMBs; YC, founded 2024, team of 5 | ~$24–$44/mo — [crevio](https://crevio.co/blog/marblism-review) | Not found | Not found — [YC](https://ycombinator.com/companies/marblism) |
| 12 | Owner.com | All-in-one online ordering/marketing for independent restaurants | Flat monthly fee, 0% commission — [restaurantvelocity](https://restaurantvelocity.com/blog/restaurant-facebook-ads/) (agency page) | **Outbound** documented: "How Owner.com scaled outbound to $40M+ ARR" — [outbound.kitchen](https://newsletter.outbound.kitchen/p/how-ownercom-scaled-outbound-to-30m) | $21M ARR Apr 2024 **[DATED]**; $120M Series C at $1B (May 2025) — [Bloomberg](https://www.bloomberg.com/news/articles/2025-05-13/restaurant-tech-startup-owner-com-hits-1-billion-valuation); $240M Series D at $2.3B led by Goldman Sachs, ">$100M ARR", 10,000+ restaurants — [saassentinel](https://saassentinel.com/news/owner-com-raises-240m-at-2-3b-valuation-to-expand-ai-platform-for-restaurants) |
| 13 | Avoca (avoca.ai) | AI voice agents + CSR coaching for HVAC/plumbing/roofing (ServiceTitan) | Not published | Not found | $125M+ raised; $1B valuation (Apr 27, 2026); >$10M ARR (Apr 2026, per Fortune via secondary); 800+ customers — [krasa.ai](https://www.krasa.ai/news/avoca-ai-125-million-series-b-1-billion-valuation-services-economy); [idlen.io](https://www.idlen.io/news/avoca-ai-1-billion-valuation-kleiner-perkins-services-economy-voice-agents-april-2026/) |
| 14 | Rosie (heyrosie.com) | AI phone answering for home services / SMB | $49 / $149 / $299 per mo; 7-day trial — [getmacha](https://www.getmacha.com/blog/rosie-complete-guide) | Not found | Not found |
| 15 | My AI Front Desk / "Frontdesk" (myaifrontdesk.com) | AI receptionist with an **agency white-label** program | Wholesale $54.99 per receptionist; resellers charge $250–$500+/mo per client (vendor); white-label platform from ~$500/mo (2026 third party) — [vendor reseller page](https://llms.myaifrontdesk.com/white-label-reseller-agencies); [trillet.ai](https://trillet.ai/blogs/my-ai-front-desk-white-label-alternative) | Pitches marketing agencies to resell ("new revenue stream") — [vendor video page](https://www.myaifrontdesk.com/videos/unlock-a-new-revenue-stream-resell-ai-receptionists-for-marketing-agencies) | Not found |
| 16 | Beside | AI receptionist for small businesses | Not captured | Not found | $32M raise (Nov 11, 2025); "millions of calls per month" — [Fortune](https://fortune.com/2025/11/11/beside-ai-voice-startup-raises-32-million-ai-receptionist-for-small-business/) |
| 17 | Groas (groas.com) | Autonomous AI Google Ads agent replacing an agency | $1,499/mo per service, flat (vendor) — [groas.com](https://groas.com/post/google-ads-agency-vs-ai-in-2026-the-real-cost-and-performance-comparison) | Not found | Not found |
| 18 | Ryze AI (get-ryze.ai) | Autonomous Google Ads bid/budget/negatives agent | ~$40/mo core; ~$10/week to $89/mo Pro (competitor-sourced) — [useadstudio](https://useadstudio.com/blog/best-ai-agents-for-google-ads-2026) | Not found | Not found |
| 19 | Outrank (outrank.so) | "SEO on autopilot": daily AI articles + backlink network | $99/mo for 30 articles — [appliedaihub](https://appliedaihub.org/ai-digests/case-studies/outrank/) | Teardown credits long-tail SEO + backlink-network flywheel (not ads) — [appliedaihub](https://appliedaihub.org/ai-digests/case-studies/outrank/) | Founder statement: $300K MRR (Sep 21, 2026), not payment-verified — [MRRTrack](https://mrrtrack.com/saas/outrank.so); $1M ARR in ~6 months, 2,500+ paying sites; earlier $60K/mo milestone — [tmaker.io](https://www.tmaker.io/blog/outrank-just-hit-60-000-month) |
| 20 | AEO Engine | Done-for-you AI SEO/AEO "agency" (visibility in ChatGPT, AI Overviews, Perplexity) | Not captured | Not found | $195.7K MRR (one TrustMRR ranking) vs $80.6K MRR, +29.6% MoM (PulseMRR) — [PulseMRR](https://pulsemrr.app/startup/aeo-engine) |
| 21 | BabyLoveGrowth (babylovegrowth.ai) | Autopilot SEO content | $99/mo Grow, $299/mo Scale (listing) vs $708/yr (vendor), conflicting — [seonix](https://seonix.ai/alternatives/babylovegrowth); [vendor blog](https://www.babylovegrowth.ai/en/blog/seo-platforms-for-startups-comparison) | Not found | ">$100K revenue after 6 months" (review, unverified) — [ryandoser](https://ryandoser.com/babylovegrowth-review/) |
| 22 | GoHighLevel (SaaS Mode) | White-label CRM/automation that agencies resell to local SMBs | SaaS Mode on $497/mo Agency Pro; illustrative resale of $297/mo per client — [automationclarityhub](https://automationclarityhub.com/gohighlevel/gohighlevel-saas-mode/); [techintelpro](https://techintelpro.com/news/marketing/ai/gohighlevel-saas-mode-guide-how-agencies-build-recurring-revenue-2025) | Not verified | "Hundreds of millions in ARR" (unsourced claim) — [ghlexperts](https://www.ghlexperts.com/blog/gohighlevel-for-agencies) |

Other price anchors:
- Apollo.io: $49–$119 per user per month, with free AI Assistant across paid tiers in 2026 — [MutinyHQ](https://www.mutinyhq.com/blog/the-15-best-ai-sales-agents-for-b2b-teams-in-2026)
- Lindy moved from "$49.99/mo" to a free plan with $50 of credits for 7 days, Team from $29.99 per user per month (May–Nov 2026) — [arahi.ai](https://arahi.ai/blog/ai-agents-for-marketing)

### Inferences
- **Direct-response paid ads (Meta/YouTube) are confirmed only for Sintra**, a low-ticket "AI employees for SMB" product. That fits the economics: Meta video works for impulse-priced self-serve offers ($20–$100/mo). Higher-ticket products ($900+/mo) mostly disclose outbound, sales teams or partner channels.
- For a **Google Ads agency founder**, the closest "same DNA" comparables are:
  1. Groas: AI replaces the Google Ads agency, at $1,499/mo.
  2. My AI Front Desk white-label: an agency resells AI receptionists at $250–$500/mo on a $54.99 wholesale cost.
  3. Avoca/Rosie: vertical home-services AI, the same local-SMB verticals that buy Google Ads.
  4. GoHighLevel SaaS Mode: agency-to-SaaS by reselling.

  These map onto the founder's existing customer base (local SMBs already buying lead-gen).
- The AI prospecting/outbound tools that look most like ProspectCrew (Gojiberry, PROSP, AiSDR, Upscale System) reach $100K–$400K+ MRR. Their visible channel is LinkedIn/founder content and the outbound "eat your own dog food" approach, not Google Search ads.

### Gaps
- **No Meta Ad Library or Google Ads Transparency Center verification** for any listed company. To confirm paid-ads activity, check facebook.com/ads/library (search each brand, filter US, "active", and note ad count and longest-running creatives) and adstransparency.google.com.
- No paid-ads evidence was found for Gojiberry, PROSP, AiSDR, Artisan, Rosie, Avoca, Owner.com, Outrank, Arcads, Groas or Ryze in this session.
- Artisan's "Stop Hiring Humans" billboard campaign is widely known but no source was retrieved here, so it is not cited.
- Missing price data: Owner.com, Avoca, Sintra, Instantly, Smartlead, AEO Engine, Upscale System, Beside.

## Q4. Which bootstrapped/indie SaaS publicly report revenue (TrustMRR, IndieHackers, Starter Story, founder posts), at what MRR, and how fast did they get there?

### Takeaway
Several indie and bootstrapped "AI does the job" tools report $100K–$425K MRR within 6–20 months: PROSP ($128K MRR, Stripe-verified), Gojiberry ($112K MRR in 9 months), Outrank ($60K → about $300K claimed), Arcads ($10M ARR in about 20–22 months, bootstrapped) and Instantly ($200K MRR in 6 months). Most figures are self-reported, and TrustMRR data can be stale.

### Cited Findings
- **PROSP:** TrustMRR Stripe-verified $98,483 revenue in the last 30 days, $128,005 MRR, 1,108 active subscriptions; founded 2025; asking price $1,000,000 (implies about 0.65x ARR) — [TrustMRR PROSP](https://trustmrr.com/startup/prosp)
- **Gojiberry AI:** $0 → $112K MRR in 9 months at 44% MoM (YC profile, company-reported) — [YC](https://ycombinator.com/companies/gojiberry-ai). Later about $424K MRR on TrustMRR, per a dev.to analysis of 60 Stripe-verified startups (snippet only; page blocked here) — [dev.to](https://dev.to/storeintel/we-analyzed-60-stripe-verified-saas-startups-on-trustmrr-tech-stacks-mrr-vs-one-time-sales--54h7)
- **Same dev.to dataset (snippets):**
  - AiSDR ~$188.8K MRR, AEO Engine ~$191.2K MRR, PROSP ~$128.0K MRR — [dev.to](https://dev.to/storeintel/we-analyzed-60-stripe-verified-saas-startups-on-trustmrr-tech-stacks-mrr-vs-one-time-sales--54h7)
  - Postiz (social scheduling) ~$408.8K MRR; another October 2026 article put Postiz at $251.3K MRR (conflict) — [dev.to](https://dev.to/storeintel/we-analyzed-60-stripe-verified-saas-startups-on-trustmrr-tech-stacks-mrr-vs-one-time-sales--54h7)
- **BigIdeasDB, Nov 2026 (snippet; page blocked):** seven AI companies on TrustMRR exceed $100K MRR, including AEO Engine, PROSP, Resonant Mail, Rezi, ThesisAI and Upscale System LLC — [BigIdeasDB](https://bigideasdb.com/top-ai-saas-companies)
- **Upscale System LLC:** $124,070 MRR (TrustMRR ranking) vs $92.1K per 30 days (~$1.10M ARR) — [neewp](https://neewp.com/en/product/trustmrr-upscale-system-llc)
- **AEO Engine:** $80.6K MRR, +29.6% MoM on PulseMRR vs $195.7K on a TrustMRR ranking (different snapshot dates) — [PulseMRR](https://pulsemrr.app/startup/aeo-engine)
- **Outrank:**
  - $60K/month milestone (founder post) — [tmaker.io](https://www.tmaker.io/blog/outrank-just-hit-60-000-month)
  - $1M ARR in ~6 months; $274K/month across 2,500+ paying websites (teardown) — [appliedaihub](https://appliedaihub.org/ai-digests/case-studies/outrank/)
  - $300K MRR founder statement, Sep 21, 2026 (estimate, not payment-verified) — [MRRTrack](https://mrrtrack.com/saas/outrank.so)
  - The TrustMRR "Outrank" page is a different, unrelated company — [TrustMRR](https://trustmrr.com/startup/outrank)
- **Arcads:** bootstrapped to $10M ARR (Nov 14, 2025) with 8 people, then raised a $16M seed; $6M ARR on May 16, 2025 — [Latka interview](https://getlatka.com/companies/arcads.ai/interviews/arcads-romain-torres-2025); [Latka blog](https://getlatka.com/blog/arcads-revenue-ceo)
- **Instantly:** $200K MRR in 6 months with 2,900 customers; $2.4M ARR in 9 months; $20M ARR by Feb 2025 (all founder/press claims) — [startupspells](https://startupspells.com/p/instantly-ai-cold-email-saas-growth-playbook); [whatastartup](https://whatastartup.substack.com/p/how-this-cold-email-saas-instantly); [arr.club](https://www.arr.club/signal/instantly-ai-arr-hit-20m)
- **Smartlead:** $20M ARR in 2025, bootstrapped (self-reported, "not verified") — [revenueflow](https://www.revenueflow.com/blog/smartlead-bootstrapped-gtm-teardown)
- **BabyLoveGrowth:** ">$100K revenue after six months" (review, unclear if verified) — [ryandoser](https://ryandoser.com/babylovegrowth-review/)
- **Data-quality caveat:** 6 of 106 "verified" AI-agent revenue figures on TrustMRR came from dashboards whose payment API keys had expired, so the figures had stopped updating — [dev.to/soloearn](https://dev.to/soloearn/6-of-106-verified-ai-agent-revenue-figures-come-from-dashboards-that-stopped-syncing-1663)

### Inferences
- **Indie benchmark:** a well-positioned "AI does X for you" tool at $79–$99/mo reaching $100K MRR needs roughly 1,000–1,300 paying accounts (PROSP: 1,108 subs at $128K MRR). At the founder's target of $200–$2,000/mo, the same MRR needs only about 50–500 customers, but each needs a sales touch.
- The fastest indie ramps (Instantly, Gojiberry, Outrank) came from **audience/organic loops**: founder content, lead magnets, affiliates, SEO flywheels. They did not come from cold paid ads. Paid ads look like an accelerant layered on later, not the ignition.
- TrustMRR listing prices (PROSP at about 0.65x ARR) suggest that indie AI tools in crowded categories are valued as fragile, consistent with the churn concerns in Q5.

### Gaps
- No IndieHackers or Starter Story first-party pages were retrieved (search did not surface them). Reddit is not accessible to the search tool.
- Exact months-to-$X for PROSP, AEO Engine and Upscale System were not found.

## Q5. Which ones failed or stalled, and why?

### Takeaway
The clearest stall and failure signals are in generic AI SDRs and thin "AI wrappers": 11x's disputed ARR and high churn, Artisan's roughly 10x entry-price cut, reported 50–70% annual churn for AI SDR tools, and low-quality but consistent reports of high churn and shutdowns among thin wrappers. Vertical, workflow-embedded players (Avoca, Owner.com) are the ones raising at unicorn valuations.

### Cited Findings
- **11x:**
  - TechCrunch's March 2025 investigation (via secondary sources) reported trial contracts counted as ARR and non-customer logos on the site.
  - An ex-employee estimated about $3M retained ARR vs the ~$10M claimed, and an employee cited 70–80% churn among inbound customers; 11x said 79% retention. The secondary sources trace back to a single TechCrunch report.
  - Sources: [ai-founder-atlas](https://ai-founder-atlas.pages.dev/cases/11x/); [deathtocoldemails post-mortem](https://deathtocoldemails.com/ai-sdr-post-mortem/)
- **Artisan:** price compression. Entry pricing reportedly fell from $2,500/mo to $250/mo with the Ava 2.0 relaunch and self-serve signup (May 2026) — [marketbetter.ai](https://marketbetter.ai/blog/artisan-ai-review-2026/)
- **Category churn:** blogs cite a UserGems benchmark of 50–70% annual churn for AI SDR tools vs about 30–35% turnover for human SDRs. The primary UserGems report was not traceable — [linkedcamp](https://www.linkedcamp.com/blog/ai-sdr-churn-post-mortem-50-70-percent)
- **AI wrapper churn:** about 65% of users lost within 90 days, roughly double a ~35% SaaS baseline. This is a widely repeated figure with no primary source found — [founderventures.io](https://founderventures.io/intel/ai-wrapper-churn-vertical-saas-moats-2026)
- **Projected wrapper failures:** 80–90% of AI wrapper startups projected to fail by end of 2026 (speculative) — [buildmvpfast](https://www.buildmvpfast.com/blog/ai-wrapper-shakeout-survival-thin-saas-2026); [machinebrief](https://www.machinebrief.com/news/death-of-ai-wrapper-startups-wont-survive-2026)
- **Zams:** named shutdown after seven years. The founder post-mortem said the application layer went "from differentiated to crowded to indistinguishable." It surfaced among 2026 failure-report results, but the exact page was not pinned by the search tool — [ideaproof.io 2026 failures report](https://ideaproof.io/startup-failures-2026)
- **Exits:** AI writing tools reportedly sold in Q1 2026 for 2–3x annual revenue, with buyers wanting the customer base rather than the tech (unverified) — [indiestartup.net](https://www.indiestartup.net/guides/ai-microsaas-defensibility-crisis-2026)
- **Low barrier to entry in AI receptionists:**
  - Two undergraduates launched OrbitPhone in late Nov 2025 — [University of Rochester](https://www.rochester.edu/newscenter/undergraduates-launch-orbitphone-affordable-ai-receptionist-service-690412/)
  - Rosie's main value competitor bills $29/mo for 50 calls — [claudessa](https://claudessa.com/vs/rosie)
  - A third-party verdict on "AI receptionist" as a business idea is "MAYBE" — [IdeasBerg](https://ideasberg.com/verdicts/ai-receptionist)
- **Vertical winners:** Avoca at a $1B valuation (Apr 2026) with ServiceTitan integration and 800+ customers — [krasa.ai](https://www.krasa.ai/news/avoca-ai-125-million-series-b-1-billion-valuation-services-economy). Owner.com at a $2.3B valuation with >$100M ARR — [saassentinel](https://saassentinel.com/news/owner-com-raises-240m-at-2-3b-valuation-to-expand-ai-platform-for-restaurants)
- **GoHighLevel SaaS-Mode reality check:** an agency-run guide says real timelines are longer and failure rates higher than the guru content admits — [automationclarityhub](https://automationclarityhub.com/gohighlevel/gohighlevel-saas-mode/)

### Inferences
- The main failure modes are:
  1. Outcome over-promising, which leads to churn after the trial (11x and AI SDR churn).
  2. Commoditization by foundation models and cheaper clones, which compresses prices (Artisan, $29–$49 receptionists).
  3. Thin wrappers with no proprietary data or workflow integration.
- For a $200–$2,000/mo product sold through ads to US SMBs, the risk is greatest in generic AI SDR or AI receptionist positioning. It is smaller in a **vertical, outcome-tied, integration-heavy** offer where the founder's Google Ads expertise is itself the moat: for example, "AI Google Ads manager for HVAC/plumbers", or "AI speed-to-lead plus Google Ads for home services".

### Gaps
- No primary post-mortems retrieved for named AI SDR or receptionist startups (beyond the secondary 11x coverage and the unpinned Zams reference).
- No reliable data on CAC or payback for paid-ads-driven B2B AI SaaS in 2025–2026 was found.
