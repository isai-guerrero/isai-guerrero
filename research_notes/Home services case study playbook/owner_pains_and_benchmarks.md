# Home Service Owner Pains and Benchmarks (software, lead handling, follow-up)

Scope: US home service shops (HVAC, plumbing, roofing, electrical, remodeling, pest, landscaping), roughly 5 to 100 employees. Research date: December 2026. Labels used below: **[VENDOR]** = number published by a company that sells a fix for the problem. **[OLD]** = data from before 2023. **[UNVERIFIED ORIGIN]** = widely repeated, original study not found.

## (a) Software stack and what it costs

### Takeaway
The three main field service platforms run from about $29/user/month (Jobber, annual billing) to an estimated $245 to $500 per tech/month (ServiceTitan, plus a $5k to $50k setup fee and a 12 to 36 month non-cancelable contract). For a 10 to 20 tech shop that means anything from a few hundred dollars a month up to six figures in year one. The main complaints are add-on creep, lock-in and getting your data out.

### Cited Findings
**Jobber (published pricing, checked Dec 2026)**
- Core $49/mo monthly or $29/mo annual; Connect $139 / $99; Grow $199 / $149; Plus $399/mo (annual). Each plan includes 1 user, **+$29/mo per extra user**. Teams of 16+ are priced from the 15-user version plus $29 per added user. — [Jobber pricing page](https://www.getjobber.com/pricing/)
- Implication for a 10-person crew on Grow (annual): $149 + 9 × $29 = about **$410/mo** (my arithmetic from the page above).

**Housecall Pro (published pricing, checked Dec 2026)**
- Basic $59/mo annual ($79 monthly), 1 user; Essentials $149 ($189), 5 users; Max $299 ($329), 8 users, **+$35/mo per user after 8**. Add-ons (CSR AI, Pipeline, Payroll, Accounting, Coaching) appear without prices; card processing "as low as 2.59%", 1% on bank payments. — [Housecall Pro pricing page](https://www.housecallpro.com/pricing/)
- Competitor blog says add-ons push a $189 plan to "$300+", citing a Reddit owner paying about $328/mo. **[VENDOR, competitor]** — [GoDispatchPro](https://www.godispatchpro.com/blog/housecall-pro-alternatives-reddit)

**ServiceTitan (no public prices; tiers only)**
- The pricing page lists packages behind a "request pricing" form. — [ServiceTitan pricing](https://www.servicetitan.com/pricing)
- Third-party estimates: **$245 to $500 per technician/month**; **one-time implementation fee $5,000 to $50,000**; 2 to 12 months to go live; add-ons (Marketing Pro, Dispatch Pro, Fleet Pro, Phones Pro, Pricebook Pro) sold separately. ServiceTitan's own annual report describes "annual or multi-year, noncancelable" agreements; contractors report 12 to 36 month terms. — [Projul analysis, 2026](https://projul.com/blog/servicetitan-pricing-analysis-2026/) **[VENDOR, competitor; figures unconfirmed by ServiceTitan]**
- Reported renewal increase of 15 to 20% after the first term (one Reddit commenter, no link given). — [Projul](https://projul.com/blog/servicetitan-pricing-analysis-2026/)
- One estimate puts a 20-tech company at up to $145,000 in year one including implementation. — summarized in search results from [GetOneCrew](https://www.getonecrew.com/post/servicetitan-pricing) **[VENDOR, competitor]**
- Small-team floor reported at $500 to $700/month before implementation, which "routinely" runs $5,000 to $10,000 for small shops. — [FieldProxy](https://www.fieldproxy.ai/resources/blog/best-servicetitan-alternatives-for-small-hvac-companies-under-50-techs) **[VENDOR, competitor]**
- Early termination fees of $5,000 to $20,000+ reported in BBB complaints, per a competitor. — [QuoteIQ](https://intercom.help/quoteiq/en/articles/14443761-quoteiq-vs-servicetitan) **[VENDOR, competitor; not independently checked]**
- ServiceTitan's own case-study pages include owners who left over price ("as the owner of a small company, he couldn't justify the price anymore") and came back. — [ServiceTitan success story, The Air Squad](https://www.servicetitan.com/blog/success-story-the-air-squad)

**Tools in use (survey data)**
- Scorpion survey of "nearly 1,000" home service operators, marketers and leaders (date not stated): CRM used by only **39%**, field service management software by **38%**, social/content tools 67%, email marketing 57%, reputation management 53%, AI tools 47%. **85%** outsource some marketing, and **78%** of those use 2+ outside vendors. — [Scorpion](https://www.scorpion.co/home-services/insights/blog/verticals/home-services/marketing-that-actually-works-for-home-services-) **[VENDOR]**
- Housecall Pro 2025 AI report: 400+ US home service contractors surveyed; 70%+ had tried AI tools, mostly for admin rather than field work. — [Contractor Magazine](https://www.contractormag.com/technology/article/55294441/more-than-70-of-home-service-pros-use-ai-to-cut-admin-work-but-not-field-jobs) **[VENDOR]**

### Inferences
- Per-seat pricing hits growing shops hardest: every new office person or tech raises the bill by $29 (Jobber) or $35 (HCP above 8 users), and ServiceTitan costs scale per tech. That makes "one system, no seat tax" a strong angle for a consolidation case study.
- With only about 38 to 39% using FSM/CRM tools (Scorpion), many 5 to 20 person shops are probably still on spreadsheets, paper, texts and lead-platform inboxes. I found no neutral survey that measures this directly.

### Gaps
- ServiceTitan has published no official price; every figure is a third-party estimate, usually from a competitor.
- I did not find current FieldEdge, Service Fusion or HubSpot-for-trades pricing in this pass.
- I found no survey measuring how many owners still use spreadsheets or work out of Angi/Thumbtack/LSA inboxes.

## (b) Tool sprawl and "data in too many places"

### Takeaway
The survey data on app counts comes from vendors and mostly covers commercial contractors: 4 to 6 core platforms on average, and 80% using 2 to 10+ disconnected systems per job. I found no clean residential home-services number.

### Cited Findings
- ServiceTitan 2025 survey of 1,000+ **commercial** specialty contractors: the average business runs **4 to 6 software platforms** for core functions. — [Plumbing & Mechanical, citing ServiceTitan](https://www.pmmag.com/articles/107106-what-software-is-powering-todays-contractors) **[VENDOR]**
- "Just 1 in 5 run their business on a single, unified platform. The other 80% rely on two to ten or more disconnected systems to manage a single job." (commercial contractors; no sample size or date on the page) — [ServiceTitan](https://www.servicetitan.com/toolbox/state-of-the-trades/trends/commercial-contractors-execution-and-technology) **[VENDOR]**
- Intuit/QuickBooks says the typical construction firm uses about 10 apps, creating data silos (method unclear). — [QuickBooks](https://quickbooks.intuit.com/r/enterprise/construction-digital-transformation-survey) **[VENDOR]**
- Example owner cost stack: "That's just HCP at $328 a month… I'm spending $457 a month for CRM and photo storage." — u/Papa_Grizz, [r/WhichCRM](https://www.reddit.com/r/WhichCRM/comments/1t4ob7q/housecall_pro_alternatives/) (via [GoDispatchPro](https://www.godispatchpro.com/blog/housecall-pro-alternatives-reddit))
- ServiceTitan's 2026 Roofing & Exteriors report frames the market as "shifting from basic CRMs to end-to-end software." — [ServiceTitan](https://www.servicetitan.com/blog/roofing-exteriors-market-report-2026) **[VENDOR]**

### Inferences
- A defensible line for owners: "most contractors run 4 to 6 separate systems" (ServiceTitan, commercial, 2025), labeled as a vendor stat. Don't quote "10 apps" without a caveat.

### Gaps
- No neutral or residential-specific count of apps per shop. No survey found that measures hours lost to re-entering data.

## (c) Speed-to-lead

### Takeaway
The often-quoted "call within 5 minutes = 21x" comes from a 2007 MIT/InsideSales study, not from the 2011 HBR article it's usually credited to. For home services, the hard current data is consumer-side: 54% pick a provider within 4 hours, per Scorpion (vendor). Only 48% of home service businesses answer after-hours inquiries immediately (CallRail, vendor).

### Cited Findings
- Oldroyd, McElheran and Elkington, "The Short Life of Online Sales Leads," **HBR, March 2011** **[OLD]**: audit of 2,241 US companies found firms that contacted a lead within an hour were about 7x more likely to qualify it than those waiting longer, and 60x more likely than those waiting 24+ hours; average response time was about 42 hours. — [BYU ScholarsArchive record](https://scholarsarchive.byu.edu/facpub/9711). (The 7x/60x/42h figures are as commonly reported; I verified the citation record but not the article text.)
- The "**21x more likely to qualify if called within 5 minutes vs 30 minutes**" figure comes from the **2007 MIT / InsideSales.com Lead Response Management study** (Oldroyd; Elkington was InsideSales CEO), not the HBR article. **[OLD] [VENDOR-co-authored]** — [LeadResponseManagement.org deck on SlideShare](https://pt.slideshare.net/slideshow/insidesales-mit/1809952); attribution conflict noted in [Rework](https://resources.rework.com/libraries/marketing-sales-alignment/five-minute-response-sla)
- Consumers: **54% choose a home services provider within 4 hours**; **90% expect a reply within 24 hours** (The Scorpion Pulse, date not given). — [Scorpion](https://www.scorpion.co/home-services/insights/blog/verticals/home-services/marketing-that-actually-works-for-home-services-) **[VENDOR]**
- CallRail 2025 survey: only **48% of home services businesses respond to after-hours inquiries immediately**. — reported via [CallRail blog](https://www.callrail.com/blog/save-home-services-business-from-missed-calls-lost-jobs) **[VENDOR]** (summary from search; full report not opened)
- Google bills Local Services Ads calls even when missed, if they last over 20 seconds (per trade coverage), so unanswered LSA calls cost money. — [PPC Land](https://ppc.land/invoca-packages-ai-agents-as-google-bills-missed-lsa-calls-over-20-seconds/)

### Inferences
- For the case study, frame speed in hours and same-day, not minutes: the home-services-specific evidence points to a decision window of a few hours.

### Gaps
- "78% of customers buy from the first company to respond" and "35 to 50% of sales go to the first responder" are repeated everywhere (e.g., [US Tech Automations](https://ustechautomations.com/resources/blog/home-services-chase-unsigned-estimates-with-timed-followups-recipe-2026)). **[UNVERIFIED ORIGIN]**: I couldn't find the original studies. Don't use without a caveat.
- No home-services-specific study tying response minutes to booked-job rate was found from ServiceTitan, Hatch or Podium in this pass.

## (d) Missed calls

### Takeaway
Credible current numbers: Invoca 2026 says only **52%** of calls to home service businesses reach a person; CallRail Jan 2025 puts the **missed-call rate at 14%**; Invoca says under **3%** of callers sent to voicemail leave a message. The famous "62% of calls go unanswered" comes from a 2016 study of 85 businesses across 58 industries and should not be used as a home-services stat.

### Cited Findings
- **Invoca 2026 Home Services Lead Conversion Benchmarks (July 2026):** **52%** of callers speak with a person (65% for calls over 15 seconds, 73% over 30 seconds); answer rates range from **32% to 74%** by sub-industry; **38%** of answered calls are leads; **45%** of leads convert on the call; **55% of home services businesses don't ask leads to buy or book**. Raising answer, lead and conversion rates 5 points each = about 38% more conversions. Sample: Invoca customer calls (70M+ calls across 10 industries overall; home-services n not stated; skews to larger, ad-spending brands). — [Invoca report](https://invoca.com/reports/the-invoca-home-services-lead-conversion-benchmarks-report-2026) **[VENDOR]**
- **Invoca (May 2024 blog): 27%** of calls to home services businesses go unanswered; **fewer than 3% of callers sent to voicemail leave a message** ("platform data", no sample stated). — [Invoca blog](https://www.invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses) **[VENDOR]**
- **CallRail Jan 2025 benchmark** (1.1M de-identified conversations): home services missed **14%** of calls, vs healthcare 32%, legal 28%, real estate 9%. — [Business Wire release](https://www.businesswire.com/news/home/20250114793850/en/CallRail-Releases-Report-Benchmarking-Marketing-Efforts-for-Small-Businesses); [Plumber Magazine](https://www.plumbermag.com/online_exclusives/2025/01/callrail-releases-report-analyzing-which-marketing-efforts-best-convert-leads-into-business) **[VENDOR]**
- **Service Direct 2019 Home Service Call Performance Report** **[OLD] [VENDOR]**: owners *estimated* they answered **97%** of calls; actual was **66%** (1,000 recorded calls, 94 US home service businesses, 42 categories, pay-per-call leads only). In-house staff captured caller info 75% of the time; answering services 86%. — [Service Direct](https://blog.servicedirect.com/home-service-call-performance-report)
- The "62% of small-business calls go unanswered" figure traces to a **January 2016 411 Locals study of 85 businesses across 58 industries over 30 days**. **[OLD]**, not home-services-specific. — summarized from search results citing [Medium analysis](https://medium.com/@jtgrahamm/the-silent-profit-killer-why-62-of-your-business-calls-go-unanswered-and-what-its-costing-you-7619af72cce4)
- "80% of callers sent to voicemail don't leave a message" (credited to Forbes) and "85% of people whose calls aren't answered won't call back" (credited to Message Direct) are cited secondhand by Service Direct 2019. — [Service Direct](https://blog.servicedirect.com/home-service-call-performance-report) **[UNVERIFIED ORIGIN]**
- Revenue lost: Invoca models a furnace replacement at $4,500 average / ~$900 profit but shows no audited per-call loss. Signpost cites "$75 to over $1,000 per missed call" with no source. — [Invoca](https://www.invoca.com/blog/how-much-missed-sales-calls-cost-home-services-businesses); [Signpost](https://www.signpost.com/blog/how-much-revenue-do-home-services-businesses-lose-from-missed-calls) **[VENDOR; illustrative, not data]**
- An r/sweatystartup plumber reportedly logged 184 inbound calls, of which 71 were answered (113 went nowhere). — via [PipelineOn](https://pipelineon.com/blog/ai-tools-for-home-service-businesses/) **[secondhand, unverified]**

### Inferences
- The numbers differ because of what each one counts (CallRail = missed; Invoca = reached a person, including IVR/abandoned/short calls). Use one source at a time; never add them up.
- Strongest owner hook: the 2019 gap between what owners think (97%) and what actually happens (66%). Label it 2019.
- A per-call loss is best calculated from the owner's own average ticket × close rate rather than taken from a vendor.

### Gaps
- No neutral (non-vendor) study of home-service answer rates. Share of callers who go straight to a competitor: no primary source found.

## (e) Estimate follow-up and close rates

### Takeaway
No neutral study gives the share of estimates that get zero follow-up. Typical residential close rates are usually quoted at 25 to 40%, and vendor case studies show large dollar recovery from automated unsold-estimate follow-up.

### Cited Findings
- Typical close-rate ranges quoted by vendors: 25 to 35% residential, 15 to 25% commercial; "30 to 40%" average elsewhere. — [Simpro](https://www.simprogroup.com/blog/estimate-close-rate) **[VENDOR]**
- Top-quartile shops close 54% vs 31% for bottom quartile (credited to ServiceTitan, not found at source). — [US Tech Automations](https://ustechautomations.com/resources/blog/home-services-chase-unsigned-estimates-with-timed-followups-recipe-2026) **[UNVERIFIED ORIGIN]**
- Same post: no follow-up 28 to 35% close vs 40 to 52% with a 3-touch sequence, credited to "NAHB" and "Attentive" reports I could not locate. **[UNVERIFIED ORIGIN]**
- Structured follow-up users "report" 50 to 65% close rates (self-reported, no method). — [DripJobs](https://dripjobs.com/blog/close-more-painting-estimates) **[VENDOR]**
- ServiceTitan case examples (April 24, 2026): Cooper Heating Cooling Plumbing & Electrical got **$1.8M YTD** from one automated text sent on day 10 of an unsold estimate; Above + Beyond recovered **$1M (2024)** and **$1.2M (H1 2025)** from unsold estimates, with a 55 to 60% close-rate rise (no baseline dates). — [ServiceTitan blog](https://www.servicetitan.com/blog/automation-follow-ups-unsold-estimates) **[VENDOR case studies]**
- Invoca 2026: 55% of home services businesses don't ask phone leads to book on the call. — [Invoca](https://invoca.com/reports/the-invoca-home-services-lead-conversion-benchmarks-report-2026) **[VENDOR]**

### Inferences
- The honest pitch is "a day-10 text recovered $1.8M for one shop" (named example) rather than a made-up industry percentage.

### Gaps
- No primary source for "X% of estimates never get a follow-up." Close rates by trade (roofing vs HVAC replacement vs remodeling) were not found from a neutral source.

## (f) Lead source attribution

### Takeaway
One vendor survey: **67%** of home service companies struggle to tell which marketing channels work.

### Cited Findings
- **67%** struggle to understand which marketing channels are working; businesses reviewing marketing weekly average 6x ROI vs 4.8x quarterly (Scorpion survey, ~1,000 respondents, undated). — [Scorpion](https://www.scorpion.co/home-services/insights/blog/verticals/home-services/marketing-that-actually-works-for-home-services-) **[VENDOR]**
- CallRail claims businesses that don't track leads pay 20% more per lead. — [CallRail](https://callrail.com/blog/avoid-home-services-marketing-mistakes) **[VENDOR, method not shown]**
- Common cause: web forms without a source field and phone intake that doesn't require one. — [The Rivet Report](https://the-rivet-report.beehiiv.com/p/if-you-can-t-tie-ad-dollars-to-closed-jobs-you-re-not-marketing-you-re-gambling) (consultant opinion)

### Inferences
- Pairs well with "the 85% who outsource marketing, 78% of them to 2+ vendors" (Scorpion): several agencies each report their own numbers, and the leads land in different inboxes.

### Gaps
- No neutral survey on attribution; no data on Angi/Thumbtack/LSA lead-to-job tracking.

## (g) Owner language (verbatim)

### Takeaway
Owners talk about money and leaks in plain terms: the sticker price isn't the real price, "I'm spending $X a month for…", contracts they can't get out of, and missing data. Most verbatims available without logging in come through competitor blogs; check against the original threads before quoting publicly.

### Cited Findings
- "That's just HCP at $328 a month… I'm spending $457 a month for CRM and photo storage." — u/Papa_Grizz, [r/WhichCRM thread](https://www.reddit.com/r/WhichCRM/comments/1t4ob7q/housecall_pro_alternatives/)
- "House call pro is great, but doesn't track your leads with two-way text. You'll miss a lot of the data." — u/Better_Couple2346, [r/Contractor](https://www.reddit.com/r/Contractor/comments/1o8hq6p/comment/nkts7l5/)
- "If it's not a Google review, it's worthless in my opinion." — u/delloj, [r/Contractor](https://www.reddit.com/r/Contractor/comments/1o8hq6p/comment/nkb4kgu/)
- "My disappointing experience leaving ServiceTitan after 10 years." — Reddit thread title on exit and data export, quoted by [Projul](https://projul.com/blog/servicetitan-pricing-analysis-2026/) (no link given)
- "took almost 8 months before we were fully operational" — G2 reviewer, 2024, on ServiceTitan implementation (~$25k cost), quoted by [Projul](https://projul.com/blog/servicetitan-pricing-analysis-2026/)
- "initiated our cancellation in writing more than 30 days prior" — BBB complaint about ServiceTitan, quoted by [Projul](https://projul.com/blog/servicetitan-pricing-analysis-2026/)
- A Capterra reviewer reported being "locked into a two-year contract" with no way to cancel (paraphrase in search summary; page returned 403). — [Capterra ServiceTitan reviews](https://capterra.com/p/150053/ServiceTitan/reviews/?page=7)
- Vendor framing that matches owner pain: "Home service professionals aren't answering the phone as much as they think." — [Service Direct, 2019](https://blog.servicedirect.com/home-service-call-performance-report)

### Inferences
- Recurring words to reuse in copy: "the real price," "add-ons," "locked in," "per tech," "miss a lot of the data," "calls went nowhere," "voicemail," "can't tell what's working."

### Gaps
- Reddit and Capterra couldn't be fetched directly (403 / not indexed), so the verbatims come via secondary pages. Open the linked threads before quoting them in a lead magnet.
