# Other no-touch B2B SaaS ideas for US SMBs, contractors, freelancers and small agencies (ad → checkout → automated onboarding, $49–$299/mo), as of 2026-12-02

Scope: Google/Meta ads-optimization tools and AI-search-visibility (GEO) tools are excluded; other researchers cover them. This file compares the other candidate ideas.

Method and source-quality notes (read first):
- Research date: 2026-12-02. Every fact comes from web-search result summaries. WebFetch could not reach several hosts (www.cpapracticeadvisor.com and datasignalai.pages.dev failed DNS resolution in this sandbox), so I could not open full pages. The search tool's summary is the only view of each page, so a figure may occasionally be attributed to the wrong vendor on a multi-vendor page. Those cases are flagged.
- Most prices come from vendor pages, Capterra/GetApp/G2 listings or affiliate comparison blogs. Listing dates vary: Capterra/GetApp "2026" listings, a July 2026 PropStream snapshot, an August 2026 Landvoice snapshot, and G2 Localo data from March–April 2026.
- Facts marked "(carried over)" come from this project's earlier notes (`research_notes/Opportunités SaaS B2B marché US/categories_emergentes.md` and `benchmark_prospectcrew_et_pairs.md`) and were not re-verified this session. Their original URLs are kept.
- All scores, rankings and verdicts are my **inferences**, not facts.

---

## Q1. Which ideas rank best overall on the seven criteria (search intent, Meta hook, instant time-to-value, price, competition, build feasibility, churn)?

### Takeaway
Three ideas come out on top. All are estimates built from the findings in Q2–Q13.
1. **An "instant quote / estimate widget" sold per trade.** Roofr's $125–$149/mo Instant Estimator and Roofle's $350/mo show the price works for roofing. Other trades look less served, but I have not verified that.
2. **A permit- or storm-triggered "neighbor mailer autopilot" for a single trade.** It has the strongest Meta hook and thin self-serve competition. Its weak points are data cost and coverage gaps.
3. **A government/SLED bid finder with AI proposal drafts.** It has the strongest Google intent ("government contracting" gets about 22,200 US searches/month), but 2026 brought a flood of cheap clones and churn driven by low win rates.

Generic missed-call text-back, AI receptionists, AI SEO autopilots, AI UGC ads, FMCSA new-authority feeds and real-estate investor data are crowded or commoditized at $17–$99/mo. I would avoid them.

### Cited Findings
- Price anchors that support the top ideas:
  - Roofr Instant Estimator: $149/mo billed monthly, $125/mo billed yearly — [Roofr pricing](https://roofr.com/pricing); [Capterra Roofr](https://www.capterra.com/p/208102/Roofr/pricing/)
  - Roofle: "starts at $350 per month" (undated third-party listing) — [Slashdot Roofle](https://slashdot.org/software/p/Roofle)
  - AI government-proposal tools: $49–$299/mo — [Capterra BidWritePro](https://www.capterra.com/p/10050249/BidWritePro/); [Capterra ProposalApp](https://www.capterra.com/p/10039949/Proposal-App/)
- Search demand: "government contracting" has about 22,200 US monthly searches; "government contracts business" has 140, at a $6.37 CPC. Source is seodata.dev, which says its figures come from the Google Ads API (2026 snapshot) — [seodata.dev](https://www.seodata.dev/keyword/government-contracts-business)
- Price collapse in the crowded categories:
  - Missed-call text-back: $17–$49/mo — [Onvert](https://onvert.com/best-missed-call-text-back-for-contractors); [Don't Miss The Lead](https://dont-miss-the-lead.pages.dev/best-missed-call-text-back-tools)
  - SEO autopilots: SEObot $49, Arvow $39–$69 — [Swetrix](https://swetrix.com/blog/top-10-seo-autopilot-software); [ThatMarketingBuddy](https://thatmarketingbuddy.com/best/ai-seo-content-autopilots)
  - UGC tools: MakeUGC $49, Creatify from $39, UGCad $23 — [Superscale MakeUGC](https://superscale.ai/alternatives/makeugc/pricing); [Capterra UGCad](https://www.capterra.com/p/10049593/ugcad-ai/)
  - FMCSA feeds: $39–$249/mo, Carrier Hunt Pro $49 (carried over) — [NewTruckingCompanies](https://newtruckingcompanies.com/compare/)

### Inferences
Scoring matrix. All scores are subjective estimates. 5 = best, so for competition and churn, 5 means the least competition and the lowest churn.

| # | Idea (packaged for one buyer) | Google intent | Meta hook | Instant TTV | Price $49–299 achievable | Competition (5=low) | Build feasibility | Churn (5=low) | Total /35 | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Instant-quote / estimate widget for one trade (start outside roofing, or roofing via Google Solar API roof data) | 3 | 5 | 5 | 4 | 3 | 4 | 3 | **27** | **GO (test first)** |
| 2 | Trigger "neighbor mailer" autopilot: permits and/or hail swaths → postcards to nearby homes, for one trade | 2 | 5 | 4 | 4 | 4 | 2 | 3 | **24** | **GO for a narrow test (one trade, a few metros)** |
| 3 | Federal + SLED bid finder with AI bid/no-bid and proposal/capability-statement drafts for one trade (e.g., janitorial, landscaping, facilities) | 5 | 3 | 5 | 4 | 2 | 3 | 2 | **24** | **CONDITIONAL**: only with SLED or vertical depth |
| 4 | Hail/storm map alerts for roofers (map only, no mailer) | 3 | 4 | 5 | 3 | 2 | 4 | 2 | 23 | Fold into #2 |
| 5 | Google Business Profile autopilot for one trade | 3 | 4 | 4 | 3 | 2 | 3 | 3 | 22 | Maybe (price pressure, API-access hurdle) |
| 6 | New-mover / new-homeowner mail autopilot for local trades | 3 | 4 | 4 | 3 | 2 | 3 | 3 | 22 | Fold into #2 |
| 7 | New-business-filings feed + auto-outreach for insurance agents / bookkeepers | 2 | 3 | 5 | 3 | 3 | 3 | 2 | 21 | Niche or side product |
| 8 | Review generation for one trade | 4 | 3 | 3 | 3 | 1 | 4 | 3 | 21 | Avoid (bundled into field-service-management (FSM) tools and CRMs) |
| 9 | Vertical missed-call text-back / AI receptionist | 3 | 4 | 5 | 1 | 1 | 4 | 3 | 21 | Avoid (price collapse) |
| 10 | Real-estate investor / realtor trigger lists | 4 | 3 | 5 | 4 | 1 | 2 | 2 | 21 | Avoid (consolidated incumbents) |
| 11 | AI SEO content autopilot | 3 | 3 | 4 | 3 | 1 | 4 | 2 | 20 | Avoid (saturated) |
| 12 | AI UGC / ad-creative generator for SMBs | 3 | 4 | 5 | 3 | 1 | 3 | 1 | 20 | Avoid |
| 13 | FMCSA new-authority feed for insurance agents / factoring / dispatchers | 2 | 2 | 5 | 2 | 1 | 5 | 2 | 19 | Avoid |

- Common pattern: an idea scores well when (a) the free tool or preview can show the buyer's **own** data before checkout (their ZIP's permits, their roof-quote widget on their site, their matching bids) and (b) what it delivers is a **lead or revenue outcome**, not a content or utility feature. That pattern also fits the founder's Google Ads skills: the widget and the mailer both raise the ROI of the ads he already runs for clients.
- The two top ideas share infrastructure: address lists, a print-mail API and a lead-capture widget. They could be built as one platform with two front ends.

### Gaps
- I found no reliable US keyword volumes for "missed call text back", "building permit leads", "roof quote widget", "review management software" or "new business leads". seodata.dev has no indexed pages for these phrases. The cheapest way to fill this gap is seodata.dev itself: it offers 20–50 free lookups a day or unlimited lookups for $4.99/mo, using Google Ads API data — [seodata.dev](https://www.seodata.dev/).
- I found no evidence on whether any competitor in these categories acquires customers profitably with paid Google or Meta ads.

---

## Q2. Permit-triggered lead feeds for roofers, solar, pool and HVAC contractors (with homeowner contact and automated postcard/SMS)

### Takeaway
Raw permit data is cheap at the scraper level ($4–$50 per 1,000 permits on Apify). Self-serve products sit at $14.99–$99/mo with weak traction, and the data layer (Shovels) costs $599–$999/mo. The opportunity is not selling the list. It is turning a permit into an action (a mailer to neighbors or a postcard to the homeowner) for an adjacent trade. Self-serve coverage gaps by county are the main conversion risk.

### Cited Findings
- **Apify permit-lead actors** charge per 1,000 records: about $4, $5, $7, $29 and $50. Coverage varies, for example five metros, or seven city open-data portals with scoring. One feed is roofing/HVAC-specific — [Apify oldbie](https://apify.com/oldbie/construction-permit-leads); [Apify staticxviper](https://apify.com/staticxviper/permits); [Apify nerolabs](https://apify.com/nerolabs/building-permit-leads); [Apify dabomb1177](https://apify.com/dabomb1177/permit-leads-solar-roofing-hvac); [Apify zentrafoundry](https://apify.com/zentrafoundry/us-building-permit-roofing-hvac-leads). The search summary did not reliably map each price to each actor.
- **DataSignal AI** (self-reported, unverified):
  - Roof-permit lead plans from $99/mo, covering Florida counties.
  - Claims $1.66–$1.98 per lead, versus $10–$50 on Thumbtack and $20–$60 on BuildZoom.
  - Source: [DataSignal AI](https://datasignalai.pages.dev/contractors). The page itself could not be fetched; this comes from the search summary.
- **Permit Ledger** (Product Hunt launch):
  - Covers 26 major US cities, updated weekly.
  - Sold as one-time snapshots or weekly subscriptions, "starts at $14.99".
  - No platform login and no annual contract.
  - Filters permits for contractors, solar, HVAC and real-estate investors.
  - Source: [Product Hunt Permit Ledger](https://www.producthunt.com/products/permit-ledger)
- **Shovels** (carried over): free tier of 500 credits/mo; $599/mo for 25,000 credits; Pro $999/mo for 50,000 (Oct 2026; 1 credit = 1 record) — [Scout Data](https://scoutdata.com/guides/shovels-pricing). Shovels raised a $5M seed in June 2025 and covers 170M+ permits (carried over) — [Shovels](https://www.shovels.ai/blog/shovels-raises-5m-seed-round-to-scale-ai-powered-building-permit-platform/)
- **TrustMRR traction for a comparable product:** "nextjobconnect llc" sells real-time job leads to home-service contractors at $79–$500/mo flat.
  - 22 paying customers, about $5K MRR, 30 active subscriptions.
  - Listed for sale at $550K; last updated Jun 6, 2026.
  - Source: [TrustMRR nextjobconnect](https://trustmrr.com/startup/nextjobconnect-llc?metric=mrr)
- **Search demand:** "building permits" gets about 8,100 US searches/month at a $5.18 CPC, and "building permit application" about 1,000. These are mostly homeowner and informational searches, not contractors looking for leads. The search summary did not say exactly which seodata.dev page carried the "building permits" figure — [seodata.dev building-permit keywords](https://www.seodata.dev/keyword/when-to-get-a-building-permit)
- Data cost for homeowner contact: skip tracing runs about $0.12 per record on PropStream (April 2026 comparison) — [Jamil Academy](https://www.jamilacademy.com/blog/propstream-vs-batchleads-vs-dealmachine)

### Inferences
- **Permits work as a lead for adjacent trades, not the same trade.** A roof permit means the roof job is already sold. It is a lead for solar, gutters, insulation or windows. Pool permits are leads for fencing, landscaping, pool service and outdoor lighting. New-construction permits are leads for blinds, security, landscaping and pest control.
- For roofers, the strong angle is **"neighbor marketing"**: a competitor's re-roof permit means nearby homes of the same age are likely due. The automatic play is to mail the 20–50 surrounding addresses. Neighbor addresses come from parcel or address data, so no personal-data skip tracing is needed. This is my inference, not a sourced tactic.
- **Automated SMS to homeowners is a TCPA problem** that fundamentally blocks the "automated SMS" part of a no-touch product. Postcards avoid it, so I would build postcard-only.
- **Self-serve conversion hinges on a coverage checker.** A free "enter your ZIP → see last 30 days of permits" tool is both the ad landing page and the qualifier. Uncovered ZIPs should go to a waitlist, not checkout.
- **Unit economics** (estimate): Shovels at $599/mo covers about 25,000 records. At $149/mo per customer who uses about 300 records/mo, data COGS is about $7/customer (estimate). Print and postage would be passed through at cost plus a markup.
- **Churn will track measurable ROI and seasonality.** nextjobconnect's 22 customers in roughly a year of operation suggest list products alone grow slowly. Its launch date is not shown, so that is an inference.

### Gaps
- I found no verified MRR for BuildZoom's contractor products, Construction Monitor, or other self-serve permit-lead brands.
- I could not confirm Permit Ledger's monthly price or DataSignal AI's full price table (pages unreachable).
- I found no data on what share of US jurisdictions Shovels covers in residential trades (pool, re-roof).

---

## Q3. New-business-filings feeds for B2B service providers (insurance, payroll, bookkeeping, web agencies)

### Takeaway
The data is commoditized at $1.25–$10 per 1,000 records from state registries, but coverage is patchy: many scrapers cover only Florida, Colorado, New York or Oregon. The few subscription players (FiledToday for Florida commercial insurance, BizProfile weekly CSVs) don't publish prices. A self-serve product for commercial insurance agents is feasible, but it caps at a low price and churn will be high.

### Cited Findings
- **Apify new-business-filing actors:** about $1.25–$10 per 1,000 records, "no subscription, no minimums", often limited to CO/NY/OR/FL. One lists "$4/1K". Listings warn that NY and OR list only active businesses — [Apify esco.api](https://apify.com/esco.api/new-business-filings); [Apify lergassy](https://apify.com/lergassy/us-business-filings); [Apify tidyfold](https://apify.com/tidyfold/new-business-filings); [Apify freezefoundry](https://apify.com/freezefoundry/new-biz-leads)
- **FiledToday:** a Florida-only lead service for commercial insurance agents, sourced from Florida state filings and refreshed each weekday. Month-to-month billing and a free county sample; no price shown — [GetApp FiledToday](https://www.getapp.ca/software/2378585/filedtoday)
- **BizProfile:** sells weekly nationwide CSV lists of new businesses; price not shown in the search result — [BizProfile](https://www.bizprofile.net/fresh-leads-landing)
- **Buyer demand signal:** CPA Practice Advisor ran "Finding Your Next Clients in Public Business Filings" (Oct 29, 2026), aimed at accounting firms. Only the title was retrievable; the page could not be fetched — [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2026/10/29/finding-your-next-clients-in-public-business-filings/192690/)
- **Buyer fit:** listings name commercial insurance (new LLCs "need general liability and workers' comp immediately") and accountants, bookkeepers and payroll providers as buyers. Listings also flag CAN-SPAM/TCPA considerations — [Apify filingradar](https://apify.com/filingradar/us-new-business-leads)

### Inferences
- **Instant value is easy:** show yesterday's filings in the buyer's county before checkout.
- **Contact quality is weak:** many filings list a registered-agent address rather than the owner. Postcards to the business address and LinkedIn/email enrichment are the realistic channels.
- **A $49–$99/mo ceiling seems realistic** unless the product bundles outreach (auto welcome postcard plus email). Commercial insurance agents are the best buyer: high LTV per policy and an existing lead-buying habit.
- Ranked below #1–#3 because state-by-state data fragmentation limits nationwide paid-ads scale. A launch would have to be state-by-state (FL first).

### Gaps
- I found no price or traction figures for FiledToday or BizProfile, and no US keyword volume for "new business leads".
- I found no data on Google Ads CPC for "commercial insurance leads".

---

## Q4. New MC/DOT trucking-authority feeds for insurance agents, factoring companies and dispatchers

### Takeaway
This is commoditized: the data is free from FMCSA, and the sold products are priced $39–$249/mo. I would avoid it as a standalone product.

### Cited Findings
- (Carried over) Prices in this category:
  - New Trucking Companies: $39 (1 state), $79 (5 states), $129 (nationwide), $249 (team)
  - AuthorityAlerts: $9 per 100 contacts or $200/yr
  - Carrier Hunt: free (5/day); Pro $49/mo
  - PollyAI: $39/mo plus $40 per state bundle
  - Apify scrapers: about $4 per 1,000 leads
  - Sources: [NewTruckingCompanies compare](https://newtruckingcompanies.com/compare/); [AuthorityAlerts](https://authorityalerts.com/); [Apify FMCSA feed](https://apify.com/jobito/fmcsa-new-authority-feed)

### Inferences
- **Not worth entering:** there are at least five cheap competitors, the data is a free public source, and the buyers (insurance agents, factoring, dispatch) also get it from Carrier Hunt for free. Weak Meta hook outside a narrow audience.
- The only defensible angle would be a full outreach workflow, such as auto-quoting for trucking-insurance agents, which looks more sales-led than self-serve.

### Gaps
- I found no traction or MRR data for any FMCSA-feed vendor.

---

## Q5. New-homeowner / new-mover lists with automated mail

### Takeaway
New-mover direct mail is an established category run by print companies (PostcardMania, Modern Postcard, Postalytics, Click2Mail, PostGrid) and list sellers (Plum Grove at $44.95/mo for 5 ZIPs). It works better as a feature of a trigger-mail autopilot (Q2) than as a standalone SaaS.

### Cited Findings
- **Plum Grove:** New Movers Mailing List subscription at $44.95/month for 5 ZIP codes, or $449.50/yr (page date unclear) — [Plum Grove](https://plumgroveinc.com/products/direct-mail-marketing/new-movers-mailing-lists/)
- **Click2Mail:** "no subscription fees, no minimums", next-business-day mailing (2026 blog) — [Click2Mail](https://blog.click2mail.com/2026/05/13/new-movers-mailing-list/)
- **PostcardMania:** launched an automated direct-mail product with daily pre-mover data; pricing "varies based on the needs of your specific business" — [PostcardMania pre-mover](https://www.postcardmania.com/products-services/premoverpostcards); [PR Newswire](https://prnewswire.com/news-releases/postcardmania-debuts-new-direct-mail-automation-product-featuring-daily-pre-mover-data-302069887.html)
- **Postalytics:** has a new-mover list builder and "Free, Subscription & Annual Plans" (prices not retrieved) — [Postalytics](https://www.postalytics.com/leads/new-movers-list/). **PostGrid:** shows the matching new-mover count and per-contact price before purchase — [PostGrid](https://www.postgrid.com/?p=77712)

### Inferences
- The incumbents are print shops with large existing distribution, not SaaS. They rarely offer a $99/mo set-and-forget program for a single trade with tracked call or QR attribution. Tracked attribution is where a Google Ads agency founder's call tracking and landing pages add value.
- **Strong Meta hook** ("Be the first plumber every new homeowner in your ZIP hears from"). But print costs make a "$99 all-in" price hard, so price as a subscription plus per-piece charges.

### Gaps
- I found no current per-record prices for new-mover data from ATTOM, Melissa or Postalytics, and no churn data for automated new-mover programs.

---

## Q6. Added idea: storm/hail trigger leads for roofers

### Takeaway
There is an established paid market: HailWatch at $65–$119/mo, HailRecon at roughly $999–$1,999/yr (ambiguous), and HailTrace and Interactive Hail Maps on quote only. GAF offers a free hail map to its contractors. The core weather data (NOAA) is free. A map alone is crowded and seasonal. **"Hail swath → automatic postcards to every roof in it"** is a differentiated variant of Q2.

### Cited Findings
- **AccuLynx article:**
  - HailWatch at $65–$119/month.
  - HailTrace: "contact for pricing".
  - HailRecon at $999–$1,999/year, though the text is ambiguous about which product that figure belongs to.
  - Source: [AccuLynx](https://acculynx.com/making-hail-apps-work-better-for-insurance-restoration-contractors/)
- **HailTrace** subscription cost "can be high for small businesses" per a self-described friend of HailTrace — [Hook Agency](https://hookagency.com/blog/hail-trackers-for-roofing/)
- **Interactive Hail Maps** advertises "Unlimited Access to over 10 Years of Hail History" and unlimited maps for 12 months; no price shown — [Interactive Hail Maps](https://www.interactivehailmaps.com)
- **GAF** offers an interactive hail map tool for professionals — [GAF](https://gaf.com/en-us/for-professionals/tools/interactive-hail-map)
- **Verisk (2026):** hail volatility and aging roofs are driving higher residential roof-replacement severity — [Verisk](https://verisk.com/company/newsroom/roofing-reality-check-risk-is-rising-even-in-quiet-storm-years/)

### Inferences
- **Meta hook** ("Hail hit 4,000 homes in your ZIP last night — here they are") and **instant time-to-value** (map of the last storm in the buyer's area) are both very strong.
- **Churn is the problem:** roofers will subscribe in storm season and cancel in winter. Annual-only plans or "storm credits" would reduce this. That conflicts with a no-touch, month-to-month promise.
- Storm-chasing roofers are heavy Google Ads and Meta advertisers, and the founder already knows that buyer. I recommend combining this with permit triggers in one "trigger mailer" product for roofers.

### Gaps
- I found no current, verified 2026 prices for HailTrace or Interactive Hail Maps, and no subscriber counts.

---

## Q7. Government contract finder with AI bid matching and AI proposal/capability-statement drafting

### Takeaway
This idea has the best Google intent in the list. "Government contracting" gets about 22,200 US searches/month, and SAM.gov's federal data is free. Pricing is proven: finders at $49/mo, AI proposal tools at $49–$299/mo, enterprise suites at about $29K/yr. But low-end competition exploded in 2026, and churn is driven by low win rates. Differentiation would need SLED (state/local) bids, which matter more to local trades and are harder to aggregate, or a single-trade focus.

### Cited Findings
- **AI proposal tools** (Capterra/GetApp 2026 listings):
  - BidWritePro: $199/mo solo (5 full drafts), $299/mo small business (20 drafts) — [Capterra BidWritePro](https://www.capterra.com/p/10050249/BidWritePro/)
  - ProposalApp: $49/mo Starter, $199/mo Pro. Volume limits conflict: 1–5 and 10–20 proposals on Capterra vs up to 10 and 30 on AWS Marketplace — [Capterra ProposalApp](https://www.capterra.com/p/10039949/Proposal-App/); [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-gpj2bibsie3ks)
  - WinBidIQ AI: Pro at $49/mo flat — [GetApp WinBidIQ](https://www.getapp.com/all-software/a/winbidiq-ai/)
  - Unanet ProposalAI: "pricing upon request" on Capterra, from $20/mo on Software Advice — [Capterra Unanet ProposalAI](https://www.capterra.com/p/10028521/Unanet-ProposalAI/)
- **Enterprise end:** Sweetspot reportedly averages about $29,000/yr, with enterprise packages up to $119,000. The search summary attributed this to "one guide", either Rework or Sweetspot's blog — [Rework](https://resources.rework.com/tools/ai-tools/best-ai-tools-for-government-contractors-2026); [Sweetspot blog](https://www.sweetspot.so/blog/govcon-ai-tools-small-business-federal-contractors/)
- **Finders** (carried over): HigherGov from about $500/yr; GovTribe $1,350–$6,000/yr; Jorpex $49/mo; SAM.gov free; GovSpend (SLED) quote-based — [GovContractFinder report](https://govcontractfinder.com/data/government-contracting-software-comparison-report); [Jorpex](https://jorpex.com/compare/government-contract-finder/)
- **New entrants** (carried over): many indie/AI entrants in 2026 (govcontractfinder, autotender.ai, bidsparq, winacontract, fedfinder, fedoverwatch, fedopp, jorpex) — [GovContractFinder](https://govcontractfinder.com/data/government-contracting-software-comparison-report)
- **Search demand:** "government contracting" about 22,200 US monthly searches; "government contracts business" 140/mo at $6.37 CPC (seodata.dev, from the Google Ads API, May 2026 snapshot) — [seodata.dev](https://www.seodata.dev/keyword/government-contracts-business)
- **Capability statements:** I found no dedicated AI capability-statement generator or price in search.

### Inferences
- **Instant time-to-value is excellent:** enter a NAICS code or website → see live matching bids plus a draft capability statement before paying. A free capability-statement generator is a natural Google/Meta lead magnet, and the gap noted above suggests it is not yet a crowded keyword (unverified).
- **Churn risk is high:** most first-time small bidders don't win quickly, so they cancel after 2–3 months. Annual plans and a "bid-ready kit" positioning help.
- **The moat is SLED and vertical focus.** Example: "every city/county/school-district janitorial, landscaping and snow-removal bid in your state, with an auto-drafted response". These are local trades the founder already serves. SLED data is fragmented across state and local portals, which is why GovSpend is quote-priced.
- Federal-only finders built on the free SAM.gov API are being cloned rapidly by AI coding tools.

### Gaps
- I found no MRR or traction for ProposalApp, BidWritePro, WinBidIQ or Jorpex, and no data on SLED data-acquisition costs (e.g., BidNet, DemandStar, Periscope licensing).

---

## Q8. Self-serve missed-call text-back / AI receptionist for one trade — is there still room?

### Takeaway
There is not much room for a new generic or semi-vertical self-serve player. Missed-call text-back sells for $17–$49/mo standalone and is bundled into $97–$297/mo CRMs. AI receptionists start at $29–$49 (Rosie $49/$149/$299; Jobber bundles one at $29). Vertical winners such as Avoca are VC-funded, integrated with ServiceTitan, and sales-led.

### Cited Findings
- **2026 vendor and review pages:**
  - One vendor charges $17/mo or $170/yr (7-day trial, no card).
  - CallCatch is about $29/mo; newer tools typically $30–$50/mo; team routing about $49/mo.
  - Missed-call text-back is included in a CRM starter at $97/mo; one all-in-one is $297/mo.
  - The search summary did not reliably attribute each price to a page — [Onvert](https://onvert.com/best-missed-call-text-back-for-contractors); [Don't Miss The Lead](https://dont-miss-the-lead.pages.dev/best-missed-call-text-back-tools); [aibrify (Oct 2026)](https://aibrify.com/blog/missed-call-text-back)
- **Positioning debate:**
  - SkipCalls argues that "in 2026, for high-stakes, high-value jobs, a text message is no longer enough" (vendor of a voice product) — [SkipCalls](https://skipcalls.com/blog/missed-call-text-back-vs-ai-voice)
  - Joist says text-back "may be enough" for contractors who only miss the occasional call — [Joist](https://www.joist.com/?p=27550)
- **AI receptionists** (carried over):
  - Rosie: $49 (250 min), $149 (1,000 min), $299 (2,000 min) — [getmacha](https://www.getmacha.com/blog/rosie-complete-guide)
  - A value competitor charges $29/mo for 50 calls — [claudessa](https://claudessa.com/vs/rosie)
  - Avoca: $1B valuation (Apr 2026), ServiceTitan integration, 800+ customers — [krasa.ai](https://www.krasa.ai/news/avoca-ai-125-million-series-b-1-billion-valuation-services-economy)

### Inferences
- **Setup can be no-touch** (conditional call forwarding plus a test call in onboarding), and the Meta hook is strong ("You missed 27 calls last month"). But the price ceiling has collapsed to $17–$49, FSM tools (Jobber, Housecall Pro) bundle it, and many low-cost clones exist.
- **A $99–$299 vertical product would need deep FSM integration and booking logic** (Avoca-style). That means a sales-led motion, contrary to the brief.
- Verdict: avoid as a standalone. Text-back could be a free add-on inside idea #1 or #2.

### Gaps
- I found no keyword volume for "missed call text back" and no churn data for standalone text-back tools.

---

## Q9. AI SEO content autopilot (Outrank / Arvow / SEObot type) — how saturated in 2026?

### Takeaway
It is saturated. At least eight lookalike autopilots sell $39–$299/mo plans, often with "backlink exchange" features. Outrank's success ($60K → reportedly about $300K MRR) came from organic and SEO flywheels, not paid ads. Google's scaled-content risk adds churn risk.

### Cited Findings
- **2026 pricing:**
  - SEObot: $49/mo (9 articles), $99 (20), $199 (50); its old $19 entry price is no longer published.
  - Outrank: $99/mo for 30 articles.
  - Arvow: $39/mo billed yearly ($69 monthly).
  - Sources: [Swetrix](https://swetrix.com/blog/top-10-seo-autopilot-software); [ThatMarketingBuddy](https://thatmarketingbuddy.com/best/ai-seo-content-autopilots); [Ryze](https://www.get-ryze.ai/blog/seo-autopilot-tools-2027)
- **Crowding:** a roundup groups RankYak, RankPine, SEObot, Arvow and Sight AI as content autopilots; BlazeHive matches Outrank's price and volume. Reviewers note limited editorial control — [ThatMarketingBuddy](https://thatmarketingbuddy.com/best/ai-seo-content-autopilots); [eesel](https://www.eesel.ai/blog/automated-seo-software)
- **Traction** (carried over):
  - Outrank: $60K/month (founder post) — [tmaker](https://www.tmaker.io/blog/outrank-just-hit-60-000-month); about $274K/month across 2,500+ sites (teardown) — [appliedaihub](https://appliedaihub.org/ai-digests/case-studies/outrank/); $300K MRR founder claim (Sep 2026) — [MRRTrack](https://mrrtrack.com/saas/outrank.so)
  - BabyLoveGrowth: $99/$299 per month (conflicting) — [seonix](https://seonix.ai/alternatives/babylovegrowth)
  - The teardown credits Outrank's growth to an SEO and backlink-network flywheel, not ads — [appliedaihub](https://appliedaihub.org/ai-digests/case-studies/outrank/)

### Inferences
- **A late entrant in 2026 would compete on price against eight-plus clones,** with a product whose outcome (rankings) takes 3–6 months to show. That makes for poor instant time-to-value and high early churn.
- A "local contractor SEO autopilot" (service-area pages plus GBP posts) is the only angle I see, and it overlaps with Q12 (GBP autopilot) and with the excluded GEO category.

### Gaps
- I found no churn data for SEO autopilots and no evidence of paid-ads-driven acquisition in the category.

---

## Q10. Self-serve review generation / reputation for one vertical

### Takeaway
It is crowded and bundled. NiceJob owns the home-services low end at $75/mo with a no-card trial. Birdeye (~$299/location) and Podium (~$249–$399) sit above it with annual contracts. FSM and CRM suites also include review requests. A new vertical entrant would have little pricing room.

### Cited Findings
- **NiceJob:**
  - Base tier about $75/mo; 14-day trial without a credit card; no contracts.
  - Sites add-on $99/mo plus $199 setup.
  - Sources: [NiceJob blog (vendor)](https://get.nicejob.com/resources/the-best-review-software-for-small-home-service-businesses-in-2026); [WiserNotify](https://wisernotify.com/blog/nicejob-alternatives/); [Capterra NiceJob pricing](https://www.capterra.com/p/142037/NiceJob/pricing/)
- **Birdeye:** about $299/mo per location on an annual contract, aimed at businesses with 3+ locations (some sources say $350+). **Podium:** about $249–$399/mo on annual contracts. Neither publishes prices — [MyQuoteIQ](https://myquoteiq.com/best-review-automation-software-plumbing-businesses-2026/); [dev.to HVAC review software 2026](https://dev.to/byronwade/best-review-management-software-for-hvac-contractors-in-2026-20k5)

### Inferences
- **Self-serve is feasible** (CSV upload of past customers → requests sent the same day), and the Meta hook is decent ("50 new 5-star reviews in 60 days").
- **But differentiation is near zero, and the buyer often already has review requests inside Jobber, Housecall Pro or a CRM.** I would not lead with it; at most, include it as a free retention feature.

### Gaps
- I found no keyword volume for "review management software" or "get more Google reviews", and no NiceJob MRR or churn data.

---

## Q11. AI proposal / estimate / quote generators for contractors or agencies, including instant-quote widgets

### Takeaway
Back-office AI estimators are cheap and crowded at $19–$149/mo. A customer-facing **instant-quote widget** (the homeowner gets a price on the contractor's website, and the contractor gets the lead) commands more: Roofr at $125–$149/mo and Roofle from $350/mo. Its value is lead generation, which is exactly the founder's domain. This is my highest-ranked idea.

### Cited Findings
- **Back-office AI estimating tools** (Capterra/G2/GetApp 2026 listings):
  - FastEstimate Pro: $19/mo — [Capterra FastEstimate](https://www.capterra.com/p/10043845/FastEstimate/)
  - LightWork: $25 / $65 / $125 per month — [Capterra LightWork](https://www.capterra.com/p/10048428/LightWork-AI-Estimates-for-Contractors/)
  - Estimate Assistant: $29/mo — [Capterra Estimate Assistant](https://www.capterra.com/p/10040318/Estimate-Assistant/)
  - EstimateIn10: $29/mo (page updated May 8, 2026) — [G2 EstimateIn10](https://www.g2.com/products/estimatein10/pricing)
  - EstiMatrx.ai: Pro $149/mo, Team $299 per user (electrical/low-voltage trades) — [Capterra EstiMatrx](https://www.capterra.com/p/10050496/EstiMatrx-ai/)
  - Probuild AI: 179 / 280 / 440 per month (currency and date unspecified) — [GetApp Probuild AI](https://www.getapp.com/all-software/a/probuild-ai/)
- **Instant-quote widgets:**
  - Roofr Instant Estimator: $149/mo monthly, $125/mo annual; "$149/mo add-on on any plan" per other sources — [Roofr pricing](https://roofr.com/pricing); [Capterra Roofr](https://www.capterra.com/p/208102/Roofr/pricing/)
  - Roofle: "starts at $350 per month" (single undated third-party listing) — [Slashdot Roofle](https://slashdot.org/software/p/Roofle)
  - A separate "Instant Estimator" product is listed on Capterra UK (no price retrieved) — [Capterra UK Instant Estimator](https://www.capterra.co.uk/software/1111542/Instant-Estimator)

### Inferences
- **Why it fits the brief:**
  - The onboarding is no-touch: enter website URL, service area and price per unit → get a live widget preview and an embed snippet or hosted quote page.
  - The value is visible at checkout: the contractor sees their own branded quote tool working.
  - It plugs straight into the Google Ads and Meta landing pages the founder already builds for local SMBs. The Meta hook writes itself ("Homeowners get a price in 30 seconds — you get their phone number").
- **Build:** roofing widgets rely on satellite or aerial roof measurement; Google's Solar API "building insights" is one possible source (not verified here). Simpler trades (fencing, concrete, painting, pressure washing, gutters, junk removal, landscaping) need only calculators plus a map-area tool, so they are much easier to build with AI coding tools.
- **Competition:** roofing has Roofr and Roofle; other trades appear less served, but this is unverified and the most important thing to check before building (see Gaps).
- **Churn:** moderate. A widget embedded on the contractor's site that produces leads every week is stickier than a list. Churn will track lead volume, which depends on the contractor's traffic. A bundled "widget plus Google Ads landing page" offer from the founder's agency would lower it.

### Gaps
- I did not search for instant-quote widgets in fencing, concrete, painting, pressure washing, solar or HVAC (e.g., "fence quote calculator for contractors"). Competition outside roofing is unverified.
- I found no MRR or customer counts for Roofr's Instant Estimator or Roofle, and did not verify Google Solar API pricing or terms for reselling roof measurements.

---

## Q12. Added idea: Google Business Profile (GBP) autopilot for one trade

### Takeaway
The Meta and Google hook is strong ("rank in the Map Pack on autopilot"), and a free GBP or local-rank audit gives instant value. But prices have drifted down to $25–$99/mo (Localo, GMBMantra, Lead Oracle AI), and Merchynt's Paige and the Birdeye/BrightLocal suites already cover it. This is a mid-ranked option. It is not GEO, so it falls within scope.

### Cited Findings
- **Localo:** Pro $69/mo per G2 (updated Mar–Apr 2026) with a free local rank checker. Another source gives a single-business plan at $39–$49/mo and agency Pro at $149–$169. Some tiers are custom quotes — [G2 Localo](https://www.g2.com/products/localo/pricing); [Deployhyre](https://deployhyre.com/?p=193); [Localo pricing](https://localo.com/pricing)
- **GMBMantra:** $25/mo standard plan (another figure on the same page: $79) — [Software Advice GMBMantra](https://www.softwareadvice.com/product/537839-GMBMantra/)
- **Lead Oracle AI:** AI GBP plan with autopilot posting at $99 per user per month — [GetApp Lead Oracle AI](https://www.getapp.com/all-software/a/lead-oracle-ai/)
- **Merchynt Paige** continuously manages a GBP and auto-publishes posts; add-ons extra, managed tiers custom-quoted; no price found — [Gappsy Merchynt](https://gappsy.com/tools/merchynt/)

### Inferences
- **Feasible no-touch:** OAuth into GBP → auto-posts, Q&A, review replies and photo cadence, plus a weekly rank-grid report.
- **Hurdles:** Google Business Profile API access requires an application and approval (my knowledge, not verified this session), and price competition is strong at $25–$69.
- **Better as a retention module** bundled with #1 or #2 than as the lead product.

### Gaps
- I found no Paige price, no keyword volume for "google business profile management", and no churn data.

---

## Q13. AI tools for real-estate investors, realtors, insurance agents and recruiters; AI UGC ad creatives; and what is growing on TrustMRR

### Takeaway
- **Real estate:** real-estate investor data is consolidated: PropStream ($99–$699) bought BatchLeads in July 2025, and DealMachine is the other major player. The realtor trigger-lead market (Landvoice $87–$227, REDX about $70–$130, Vulcan7 about $299 on 12-month terms) shows that trigger-lead subscriptions do sell at $60–$300/mo. That validates the trigger-lead model behind Q2, but these specific markets are hard to enter.
- **AI UGC ad generators** are saturated and falling in price ($23–$119/mo entry), while the leaders (Arcads, Creatify) reached $8–$10M ARR with sales teams.
- **TrustMRR:** contractor-focused indie SaaS listings there show small traction ($5K MRR or less).

### Cited Findings
- **Real-estate investor data:**
  - PropStream: Essentials $99, Pro $199, Elite $699 per month (annual about $81 / $165 / $583), 7-day trial with 50 free leads (July 2026 snapshot); skip tracing about $0.12 per record — [Jamil Academy](https://www.jamilacademy.com/blog/propstream-vs-batchleads-vs-dealmachine); [PropStream cost (May 2026)](https://www.propstream.com/news/how-much-does-propstream-cost)
  - BatchLeads: $119 / $349 / $749, skip tracing included — [REsimpli](https://resimpli.com/blog/batchleads-pricing/)
  - PropStream (a Stewart Title company) announced the acquisition of BatchLeads and BatchDialer on July 7, 2025 — [Jamil Academy](https://www.jamilacademy.com/blog/propstream-vs-batchleads-vs-dealmachine)
  - DealMachine prices conflict (about $49–$279/mo depending on source and billing) — [DealMachine blog](https://dealmachine.com/blog/best-real-estate-investing-software-in-2026); [PropertyReach](https://www.propertyreach.com/blog/best-propstream-alternatives)
- **Realtor expired-listing leads:**
  - Landvoice publishes its pricing: bundles $87–$227/mo, Expired Basic $60/mo for one MLS, Expired Pro $120, no long-term contracts (Aug 2026 blog).
  - REDX sells à la carte: Expired about $70/mo, Expired PLUS $130, Power Dialer $99.99.
  - Vulcan7: about $299/mo flat (Capterra), reportedly on a 12-month agreement.
  - Sources: [Jamil Academy](https://www.jamilacademy.com/blog/redx-vs-vulcan7-vs-mojo-vs-landvoice-what-each-actually-costs); [The Close REDX](https://theclose.com/redx-review/); [Capterra Vulcan7](https://www.capterra.com/p/10037867/Vulcan7/)
  - Anecdotal lead-quality complaint: one user got no listing appointments in 3–6 months with REDX — [BiggerPockets](https://www.biggerpockets.com/forums/21/topics/182239-redx-vs-landvoice-vs-archagent?page=1)
- **AI UGC ads:**
  - Arcads: no public pricing, entry about $110 for roughly 10 videos, Creator about $220, no free trial — [eesel](https://www.eesel.ai/en/blog/arcads-ai-pricing); [Creatify blog](https://creatify.ai/blog/arcads-pricing-(2026)-plans-credits-and-what-you-ll-actually-pay)
  - Creatify: from $39/mo ($33 Starter per another source) — [AIVideoPicks](https://aivideopicks.com/posts/arcads-vs-creatify-vs-makeugc.html)
  - MakeUGC: $49 (5 videos), $69 (10), $119 (20) — [Superscale](https://superscale.ai/alternatives/makeugc/pricing)
  - UGCad AI: from $23/user/mo — [Capterra UGCad](https://www.capterra.com/p/10049593/ugcad-ai/)
  - AdCreative.ai (carried over): $39 / $249 / up to $999 per month — [Hackceleration](https://hackceleration.com/labs/adcreativeai-pricing)
  - Arcads (carried over): bootstrapped to $10M ARR by Nov 2025, with growth credited to AI video ads "and a sales team" — [Founderpath](https://founderpath.com/resources/romain-torres-arcads-10m-arr-ai-video-ads-sales)
  - Creatify (carried over): about $8M ARR (single unverified source) — [D2C Times](https://d2c-times.com/arcads-vs-creatify-in-2026-the-ai-video-ad-war-dtc-cant-ignore/)
- **TrustMRR contractor-focused listings:**
  - nextjobconnect: $5K MRR, 22 paying, $79–$500/mo — [TrustMRR](https://trustmrr.com/startup/nextjobconnect-llc?metric=mrr)
  - Synto: web design and SEO for contractors at $99/mo all-in, 8 active subscriptions — [TrustMRR Synto](https://trustmrr.com/startup/synto?metric=mrr)
  - Promatic: permit and compliance automation for HVAC/plumbing at $99 per project, no active subscriptions — [TrustMRR Promatic](https://trustmrr.com/startup/promatic?metric=mrr)
  - Snippets on some TrustMRR pages mixed numbers from neighboring listings, so these figures are low-confidence — [TrustMRR Halo](https://trustmrr.com/startup/halo?metric=mrr)
- **TrustMRR data quality** (carried over): 6 of 106 "verified" AI-agent revenue figures came from dashboards with expired payment API keys, so they had stopped updating — [dev.to/soloearn](https://dev.to/soloearn/6-of-106-verified-ai-agent-revenue-fig)
- **Fastest indie ramps** (carried over): Gojiberry, PROSP and Outrank grew mostly through organic, audience and affiliate loops, with no paid-ads evidence found — [benchmark notes, YC Gojiberry](https://ycombinator.com/companies/gojiberry-ai); [TrustMRR PROSP](https://trustmrr.com/startup/prosp)

### Inferences
- **Real estate:** don't enter real-estate investor or realtor data directly. But Landvoice publishing its prices with no contracts at $60–$227 is a useful template: a trigger-lead subscription with a self-serve checkout can work in an SMB vertical.
- **Insurance agents:** the best self-serve wedge is the new-business-filings feed (Q3) plus auto-outreach for commercial lines. I found no evidence of a dominant self-serve player (not searched deeply).
- **Recruiters and staffing:** not researched in this session, for budget reasons; see Gaps.
- **AI UGC:** avoid. Local trades rarely buy UGC-style video ads, the price floor is falling, and foundation video models commoditize the core. The category is also close to the excluded ads category.
- **TrustMRR:** the contractor-SaaS listings there are small, which suggests that selling to contractors without a sales motion is hard. Paid ads plus an instant-value free tool is an untested route in this data.

### Gaps
- Recruiter/staffing self-serve AI tools were not researched (time budget).
- Insurance-agent self-serve tools beyond lead feeds were not researched.
- I found no TrustMRR or IndieHackers category ranking of B2B self-serve SaaS growing through paid ads in 2026. The project's earlier notes reached the same conclusion.
