# Funding signals: finding newly funded Indian startups that will hire interns (as of 22 Dec 2026)

## Which funding sources are fastest and easiest for an agent to parse each week?

### Takeaway
The two best free weekly sources are the **Inc42 weekly funding roundup** (published Saturdays 09:00 IST, with a clean table of date / startup / sector / subsector / amount / stage / lead investor) and the **Entrackr weekly funding report** (published Friday/Saturday, prose plus city, sector and series breakdowns). YourStory's weekly roundup is a useful third check. Inc42's table is the easiest for an agent to parse, because "Ecommerce / D2C" is its own sector label, so consumer deals can be filtered in one pass.

### Cited Findings
- **Inc42 weekly roundup.** The title format is "From <Co A> To <Co B> — Indian Startups Raised <$X> Mn This Week". The URL pattern is `inc42.com/buzz/from-<co-a>-to-<co-b>-indian-startups-raised-...-this-week/`, which is unpredictable, so find each week's link by searching the phrase "Indian Startups Raised" "This Week" rather than by building the URL. It is published on Saturdays (the 12 Dec 2026 edition carries a 09:00 IST timestamp). Each edition has a deal table with Date, Name, Sector, Subsector, Business Model (B2C/B2B), Amount, Round, Investors and Lead Investor. The 14–18 Dec 2026 week raised $253.1 Mn across 25 deals, and Ecommerce was the top sector ($134.9 Mn over 6 deals) — [Inc42, 19 Dec 2026](https://inc42.com/buzz/from-skillmatics-to-country-delight-indian-startups-raised-over-253-mn-this-week/); [Inc42, 12 Dec 2026](https://inc42.com/buzz/from-navi-to-raphe-mphibr-indian-startups-raised-about-410-mn-this-week/)
- **Entrackr weekly funding report.** The URL pattern is `entrackr.com/report/weekly-funding-report-weekly-funding-report/funding-and-acquisitions-in-indian-startups-this-week-<mon-dd>-<mon-dd>-<id>`, and the category index is at `entrackr.com/category/weekly-funding-report/weekly-funding-report-weekly-funding-report/`. Each report gives growth-stage and early-stage deals as prose, then city, sector and series breakdowns, an eight-week average, and sections on M&A, layoffs, shutdowns and leadership moves. The 14–19 Dec 2026 week had $340M across 28 startups (Series A: 7 deals) — [Entrackr Dec 14–19](https://entrackr.com/report/weekly-funding-report-weekly-funding-report/funding-and-acquisitions-in-indian-startups-this-week-dec-14-dec-19-12927593); [Entrackr category index](https://entrackr.com/category/weekly-funding-report/weekly-funding-report-weekly-funding-report/)
- Entrackr's 7–12 Dec 2026 week had $390.47M across 28 startups. The report names only about 17 of them, so it is not a complete list. Inc42 is more complete for a table-based pass — [Entrackr Dec 07–12](https://entrackr.com/report/weekly-funding-report-weekly-funding-report/funding-and-acquisitions-in-indian-startups-this-week-dec-07-dec-12-12901403)
- **YourStory weekly roundup.** The URL pattern is `yourstory.com/2026/12/weekly-funding-roundup-<dates>-...`, and it runs on a Friday-to-Thursday window (e.g. "Dec 12-18", "Dec 5-11", "Nov 28-Dec 4") — [YourStory Dec 12-18](https://yourstory.com/2026/12/weekly-funding-roundup-dec-12-18-vc-inflow-maintains-momentum); [YourStory Dec 5-11](https://yourstory.com/2026/12/weekly-funding-roundup-dec-5-11-vc-inflows-surge-100m-deals)
- **Other weekly roundups.** Entrepreneur India also publishes a weekly roundup (e.g. "Navi Leads India's Top Startup Deals") — [Entrepreneur India](https://india.entrepreneur.com/business-news/weekly-funding-roundup-navi-leads-indias-top-startup-deals-with-usd-100-mn). Indian Retailer runs "{Funding Alert}" posts, which are useful for retail and D2C deals — [Indian Retailer, Henfruit](https://www.indianretailer.com/news/funding-alert-d2c-egg-brand-henfruit-raises-15-mn-first-external-funding-round)
- **Monthly "startups to watch" list.** Inc42 publishes "30 Startups To Watch" each month, which is good for finding early-stage hirers — [Inc42 Nov 2026](https://inc42.com/startups/30-startups-to-watch-startups-that-caught-our-eye-in-november-2026/)
- **Entrackr per-deal "snippets".** These live at `entrackr.com/snippets/<slug>-<id>`, e.g. "D2C brand Rabitat raises Rs 40 Cr in Series A round" — [Entrackr snippet](https://entrackr.com/snippets/d2c-brand-rabitat-raises-rs-40-cr-in-series-a-round-9389652)

### Inferences
- Suggested cadence: every Saturday or Sunday, pull the latest Inc42 roundup (filter Sector = Ecommerce/D2C, Foodtech, Consumer services, or Business Model = B2C, and Round = Series A or later), then cross-check against Entrackr and YourStory for deals Inc42 missed. A mid-week check (Wed) of Entrackr snippets and the Indian Retailer funding alerts catches deals earlier.
- Because the roundup URLs contain company names, the agent should find them by searching each week ("Indian Startups Raised This Week" site:inc42.com; "funding and acquisitions in Indian startups this week" site:entrackr.com) rather than guessing the URL.

### Gaps
- I did not fetch or verify the Tracxn, Venture Intelligence, VCCircle, ET Startups or Moneycontrol pages, and I did not verify the VC portfolio pages (Peak XV, Accel, Elevation, Lightspeed, Fireside, DSG, Z47, Blume, Stellaris, Sauce.vc, Rukam) or their URL patterns or update cadence. The search results show these investors leading consumer rounds (see the examples below), but I have no sourced URL patterns for them.
- I found no RSS or API documentation for Inc42 or Entrackr. Whether `/feed/` endpoints work is unverified.
- The Entrackr Nov 16–21 report failed to fetch.

## How to go from a funding headline to an open intern role in 2–3 steps? What ATS URL patterns cover most Indian startups?

### Takeaway
Step 1: take the company name and domain from the weekly roundup. Step 2: check, in order, `<domain>/careers` (or `careers.<domain>`), then the ATS subdomains (Keka, Darwinbox, Lever, Ashby, Greenhouse, Zoho Recruit), then Wellfound, Internshala and LinkedIn Jobs. Step 3: if there is no posting, look for founder or HR LinkedIn posts from the 4–8 weeks after the round and reach out directly. Stipends at funded consumer startups usually fall between ₹10k and ₹40k a month, depending on role.

### Cited Findings
- **Keka.** A Keka careers portal sits at `<tenant>.keka.com/careers`, with jobs at `<tenant>.keka.com/careers/jobdetails/<id>`. Keka's own hiring uses the tenant `hr` (e.g. hr.keka.com/careers/jobdetails/57420). Keka Hire is Keka's ATS product, and Keka is widely used by Indian SMBs and startups — [hr.keka.com job](https://hr.keka.com/careers/jobdetails/57420); [Keka Hire ATS](https://www.keka.com/ats)
- **Stipend benchmarks for India (Weekday, Nov 2026, monthly):** marketing, content, HR or ops ₹5k–15k; sales or BD ₹8k–20k; design ₹8k–25k; data or analytics ₹10k–30k; software ₹10k–40k ("well-funded startups ... pay more"). For AI/ML roles: early-stage ₹10k–25k, growth-stage ₹20k–40k, large or well-funded ₹40k+ — [Weekday stipend guide](https://www.weekday.works/post/internship-stipend-india-employer-guide)
- **Weekday listing counts.** On 16 Nov 2026 Weekday listed 4,188 live internships in India: 931 were posted in the previous 7 days and 94.2% were remote — [Weekday](https://www.weekday.works/post/internship-stipend-india-employer-guide)

### Inferences
- These ATS URL patterns are widely known public conventions, but I did not verify each one with a source in this session: `jobs.lever.co/<company>`, `jobs.ashbyhq.com/<company>`, `boards.greenhouse.io/<company>` (or `job-boards.greenhouse.io/<company>`), `<company>.darwinbox.in/ms/candidate/careers`, `<company>.zohorecruit.in/jobs/Careers` (or `.com`), `wellfound.com/company/<slug>/jobs`, `internshala.com/company/<slug>`, `<company>.freshteam.com/jobs`. An agent should try each pattern and treat a 404 as "no portal".
- Consumer and D2C brands (Frido, Basil, SOLARA, Henfruit and the like) are more likely to hire marketing, brand, category or ops interns through Internshala, LinkedIn posts or Google Forms than through Lever or Ashby. Lever, Ashby and Greenhouse are more typical of VC-heavy consumer-internet and tech companies.
- The best moment to reach out is 2–8 weeks after the funding announcement, when the "use of funds" (team expansion, marketing, offline retail) turns into hiring.

### Gaps
- **No reliable source found** for the share of newly funded Indian startups that post intern roles within 1–3 months. No public study exists that I could locate.
- I did not source ATS market-share data for Indian startups (Keka vs Darwinbox vs Zoho vs Lever vs Ashby).

## 10–20 concrete Indian consumer/D2C/quick-commerce startups that raised Series A or later, Sep–Dec 2026

### Takeaway
At least 15 consumer companies raised Series A or later (or large growth rounds) between October and December 2026. Fireside, Elevation, Blume, Vertex, Temasek and Premji Invest appear repeatedly. Careers links were not verified for any of them.

### Cited Findings
| Company | Category | Round / amount | Date | Lead investor(s) | Source |
|---|---|---|---|---|---|
| Skillmatics | Kids games/toys (D2C) | $65 Mn (Rs 600 Cr), growth | 14 Dec 2026 | Premji Invest (+ Asiana Fund, Sofina) | [Inc42](https://inc42.com/buzz/from-skillmatics-to-country-delight-indian-startups-raised-over-253-mn-this-week/); [Entrackr](https://entrackr.com/report/weekly-funding-report-weekly-funding-report/funding-and-acquisitions-in-indian-startups-this-week-dec-14-dec-19-12927593) |
| SOLARA | Home/kitchen appliances (D2C) | ~$27 Mn (Rs 250 Cr), first institutional round | 15 Dec 2026 | Faering Capital | same as above |
| Country Delight | D2H dairy/grocery subscription | $25 Mn | 15 Dec 2026 | Temasek | same as above |
| Sugar.fit | B2C health/fitness | $17 Mn Series B | 18 Dec 2026 | Bertelsmann India Investments | [Inc42](https://inc42.com/buzz/from-skillmatics-to-country-delight-indian-startups-raised-over-253-mn-this-week/) |
| Creme Castle | Bakery/desserts (D2C) | $5 Mn Series A | 15 Dec 2026 | Sharrp Ventures | same |
| Jewelbox | Jewellery (D2C) | $3.9 Mn Series A | 17 Dec 2026 | Physis Capital | same |
| Frido | Consumer health/comfort (D2C) | $26.9 Mn (Rs 250 Cr), growth | 10 Dec 2026 | Claypond Capital, MEMG (+ OrbiMed) | [Inc42](https://inc42.com/buzz/from-navi-to-raphe-mphibr-indian-startups-raised-about-410-mn-this-week/); [Entrackr](https://entrackr.com/report/weekly-funding-report-weekly-funding-report/funding-and-acquisitions-in-indian-startups-this-week-dec-07-dec-12-12901403) |
| Basil | Kids lifestyle (D2C) | $6.5 Mn (Rs 60 Cr) Series A | 9 Dec 2026 | Vertex Ventures SEA & India | same |
| Curefoods | Cloud kitchens (foodtech) | Rs 125 Cr | Dec 7–12 week | BlackSoil (venture debt) | [Entrackr](https://entrackr.com/report/weekly-funding-report-weekly-funding-report/funding-and-acquisitions-in-indian-startups-this-week-dec-07-dec-12-12901403) |
| Style Union | Fashion (D2C/omnichannel) | $51.8 Mn (Rs 485 Cr) Series E | 19 Nov 2026 | Venturi Partners, Elev8 | [Inc42](https://inc42.com/buzz/from-dreamteam-to-boba-bhai-indian-startups-raised-over-291-mn-this-week/) |
| Boba Bhai | QSR (foodtech) | $18 Mn Series B (primary + secondary) | 19 Nov 2026 | Left Lane Capital | same |
| Henfruit | Eggs (D2C) | $15 Mn Series A (first external round) | 20 Nov 2026 | not listed | same; [Indian Retailer](https://www.indianretailer.com/news/funding-alert-d2c-egg-brand-henfruit-raises-15-mn-first-external-funding-round) |
| The Pant Project | Apparel (D2C) | $11.5 Mn Series B | 19 Oct 2026 | Mirae Asset Venture Investments | [Inc42](https://inc42.com/buzz/from-even-health-to-the-pant-project-indian-startups-raised-over-184-mn-this-week/) |
| Boldfit | Fitness products (D2C) | $41.8 Mn Series B | 12 Oct 2026 | Bharat Value Fund | [Inc42](https://inc42.com/buzz/from-boldfit-to-origin-indian-startups-raised-about-236-mn-this-week/) |
| Spill Games | Consumer gaming | $10.5 Mn Series A | 14 Oct 2026 | Elevation Capital | same |
| DailyObjects | Accessories/lifestyle (D2C) | $34.3 Mn Series C (primary + secondary) | 8 Oct 2026 | Xponentia, Anicut, Axiom Asia | [Inc42](https://inc42.com/buzz/from-dailyobjects-to-stockgro-indian-startups-raised-about-123-mn-this-week/) |
| Lumio | Consumer electronics (D2C) | $12 Mn Series A | 7 Oct 2026 | Blume Ventures | same |
| Beyond Appliances | Kitchen appliances (D2C) | $10.4 Mn Series B | 6 Oct 2026 | Fireside Ventures | same |
| KISAH | Menswear (D2C) | $3.7 Mn Series A | 9 Oct 2026 | Fireside Ventures | same |

Other consumer deals from the same weeks that are below Series A or have no listed stage: Drip Club ($9M seed, 17 Dec), Chapter Homes ($6.6M, Bessemer, 22 Oct), The Stack ($2.2M, Sauce.vc, 14 Oct), Lorazzo ($1.5M, Sauce.vc, 6 Oct), P-TAL (Dec, amount not disclosed) — [Inc42](https://inc42.com/buzz/from-skillmatics-to-country-delight-indian-startups-raised-over-253-mn-this-week/); [Inc42](https://inc42.com/buzz/from-even-health-to-the-pant-project-indian-startups-raised-over-184-mn-this-week/); [Inc42](https://inc42.com/buzz/from-boldfit-to-origin-indian-startups-raised-about-236-mn-this-week/)

Quick commerce: FirstClub raised a $55M Series B led by Peak XV and Sofina, but in June 2026, which is outside the Sep–Dec window — [YourStory](https://www.yourstory.com/2026/06/firstclub-raises-55-million-series-b-co-led-by-peak-xv-partners-sofina)

### Inferences
- In this period Fireside Ventures (KISAH, Beyond Appliances), Elevation (Spill Games, MESA School), Blume (Lumio) and Sauce.vc (The Stack, Lorazzo) were the most active consumer investors. Watching their portfolio and news pages is worthwhile.
- The Inc42 weekly tables gave about 3–6 D2C/ecommerce deals a week. Filtering for Series A or later leaves about 1–3 a week, which is a manageable outreach list.

### Gaps
- I did not cover September 2026. I fetched no roundup from that month.
- Careers or ATS links for the companies above were not checked.
- No quick-commerce Series A+ round between Sep and Dec 2026 turned up in the sources I checked.
