# Job sites/platforms for funded-startup business internships in India: coverage, URL patterns, automation feasibility (as of Dec 2026)

Scope note: about 20 search/fetch calls. Most sites resist automated fetching (several were fetched only through stored copies), so many per-site details come from secondary sources: Apify scraper listings and third-party blogs. These are flagged. Anything stated only from general knowledge is kept in Inferences or Gaps, not Cited Findings.

## Which 6–8 sites give the best signal-to-noise for funded-startup business internships in India?

### Takeaway
Volume favors Internshala and LinkedIn, but both carry a lot of training-company and aggregator spam. The best signal for *funded* startups comes from YC (Work at a Startup / ycombinator.com/jobs), Wellfound and Instahyre, with Cutshort, Unstop and LinkedIn (filtered by recency) as complements. A sensible core set is: LinkedIn (guest endpoint), Internshala (filtered), Wellfound, YC jobs, Instahyre, Unstop, Cutshort, plus LinkedIn/X posts for founder's-office roles.

### Cited Findings
- Internshala's own "startup jobs" roundup lists 17 sites: Internshala, LinkedIn, Indeed, Naukri, Wellfound, Foundit, StartupJobs Asia, Hirist.Tech, CutShort, Instahyre, Startup.jobs, YCombinator.com, Built In, TimesJobs, Glassdoor, Shine and Snaphunt. It gives volume claims only for CutShort (3.5M+ talent pool) and Instahyre (10,000+ companies). Both are self-reported. — [Internshala blog](https://internshala.com/blog/?p=27393)
- The same roundup describes Wellfound (formerly AngelList India) as aimed at early-stage or high-growth startups, with filters for remote, role, experience and **company stage**, and with salary and equity shown upfront. — [Internshala blog](https://internshala.com/blog/?p=27393)
- Hirist.Tech is tech-focused (filters for domain, tech skills, experience and city), so it is a poor fit for business or ops internships. — [Internshala blog](https://internshala.com/blog/?p=27393)
- YC's India jobs page showed 31 listings (stored copy dated 21 Dec 2026). Some are operations, growth or sales roles, e.g. SigNoz, Human Archive, Attack Capital, GoSats. Internships are on a separate Work at a Startup internships page. — [YC jobs India](https://www.ycombinator.com/jobs/location/india)
- YC/WaaS listings include India business internships such as "CEO's Office" at AlgoUniversity (S21), "Sales Executive / GTM Strategy Intern" (AlgoUniversity), "Technical GTM Founders Office Intern" (Alder), "Product Manager Intern – paid, India remote" (Peakflo) and "Community Growth Intern" (FrontPage S21). — [YC AlgoUniversity CEO's Office](https://www.ycombinator.com/companies/algouniversity/jobs/NvJtiyq-ceo-s-office); [YC AlgoUniversity GTM intern](https://www.ycombinator.com/companies/algouniversity/jobs/JE7sPTw-sales-executive-gtm-strategy-intern); [YC Alder](https://www.ycombinator.com/companies/alder/jobs/rPtK6G4-technical-gtm-founders-office-intern); [YC Peakflo](https://www.ycombinator.com/companies/peakflo/jobs/rYzXu6z-product-manager-intern-paid-india-remote); [WaaS FrontPage](https://www.workatastartup.com/jobs/76128)
- Wellfound has "Founder's Office Intern" and similar postings from small Indian startups, e.g. Strix Engineering Studio, InstaWeb Labs and Shortfundly. Wellfound is not limited to funded companies. — [Wellfound Strix](https://wellfound.com/jobs/4289811-founder-s-office-intern); [Wellfound InstaWeb](https://wellfound.com/jobs/3880505-founders-office); [Wellfound Shortfundly](https://wellfound.com/jobs/3385767-founder-s-office-associate)
- Cutshort has a "funded startups" company directory, which is useful as an allow-list. — [Cutshort funded startups](https://cutshort.io/companies/funded-startups)
- Instahyre's public search supports a job function filter, job type (`full_time` or `internship`) and company size (`small`/`medium`/`large`). The source is a vendor page. — [Apify Instahyre actor](https://apify.com/themineworks/instahyre-jobs-scraper)

### Inferences
- Recommended ranking for business, ops, founder's-office, growth and analyst internships at funded startups, best signal first:
  1. YC jobs / WaaS: every company is YC-backed, so the funding check is built in. Volume is low.
  2. Wellfound: startup-only, with a company-stage filter.
  3. LinkedIn guest search: high volume, and the 24h and internship filters are reliable. Needs company vetting.
  4. Instahyre: has an internship job type and is curated.
  5. Internshala: highest intern volume and a stipend filter, but the highest spam rate.
  6. Unstop: campus-oriented. Strong for large-company and brand programs, weaker for startups.
  7. Cutshort: tech-leaning, but its funded-startup directory makes a good allow-list.
  8. LinkedIn and X posts with "founder's office intern" or "hiring intern": many such roles are never posted on boards.
- Naukri, Foundit, Apna, Hirect, Glassdoor and Shine are dominated by mass recruiting, BPO and sales-field roles, or re-posted aggregator content. They are low priority for funded-startup business internships. This view comes from the general positioning above, not from measured data.

### Gaps
- I found no reliable per-site counts of startup business internships in India. Every volume figure found is a self-reported platform claim.
- I could not verify TopStartups.io coverage of India: no page about it surfaced in search. I also found no current sources on Hirect, Apna, The Product Folks, GrowthX or NextLeap job boards, or Founders' Office job boards.

## Exact URL patterns with filters for each site

### Takeaway
LinkedIn (guest endpoint), Internshala, Unstop and YC all encode filters in the URL, so a scheduled agent can open a fixed list of URLs. Wellfound, Instahyre and Cutshort rely more on JavaScript or login state, so the agent should open them in a signed-in browser and read the page text.

### Cited Findings
**LinkedIn**
- Search parameters:
  - `f_TPR=r86400` means the last 24h (`r3600` is 1h, `r604800` is 1 week).
  - `sortBy=DD` sorts newest first.
  - `f_JT=I` is job type internship (`F` full-time, `P` part-time, `C` contract).
  - `f_E=1` is experience level internship (`2` entry).
  - `f_WT`: `1` on-site, `2` remote, `3` hybrid.
  - `f_AL=true` is actively hiring; `f_EA=true` is Easy Apply; `f_VJ=true` is verified jobs.
  - `keywords` supports Boolean AND, OR, NOT, quotes and parentheses.
  - `geoId` is a numeric location ID, taken from a LinkedIn search URL.
  - Comma lists are encoded as `%2C`.

  — [Kondo blog on LinkedIn URL hacks](https://www.trykondo.com/blog/linkedin-job-search-hacks)
- A no-login "public job postings" scraping category exists for LinkedIn. Multiple Apify actors advertise "No Cookie / No Login" LinkedIn job scraping, which is consistent with a public guest endpoint. — [Apify leadharbor](https://apify.com/leadharbor/linkedin-jobs-scraper.md); [Apify rexreus](https://apify.com/rexreus/linkedin-jobs-scraper)
- Example guest URL, built from the assignment's pattern plus the parameters above:
  `https://www.linkedin.com/jobs-guest/jobs/api/seeMoreJobPostings/search?keywords=%22founder%27s%20office%22%20OR%20strategy%20OR%20operations%20OR%20%22business%20analyst%22&location=India&f_TPR=r86400&f_JT=I&sortBy=DD&start=0`
  The parameter semantics come from the [Kondo blog](https://www.trykondo.com/blog/linkedin-job-search-hacks). The endpoint path is from the assignment brief and was not independently verified.

**Internshala**
- Path patterns:
  - category or keyword: `https://internshala.com/internships/work-from-home-python-internships/`
  - city jobs: `https://internshala.com/jobs/data-analytics-jobs-in-bangalore/`
  - listing detail: `/internship/detail/...`

  Internshala applies its city, WFH, part-time, duration, start date, PPO and stipend filters in the URL, so a pasted filtered search URL reproduces the search. — [Apify s_actors Internshala](https://apify.com/s_actors/internshala-scraper.md)
- Internshala's own filters include profile, location, work mode and experience, and listings show stipend and certificate details. — [Internshala blog](https://internshala.com/blog/?p=27393)

**Unstop** (paths only; no query-param filters are documented)
- Internships:
  - `/internship`
  - `/internship/{type}`, e.g. `work-from-home-internship`, `in-office-internship`, `hybrid-internship`, `summer`
  - `/internship/internship-in-{city}`
  - `/internship/{skill}-internship`
- Jobs:
  - `/jobs`
  - `/job/jobs-in-{city}`
  - `/job/{skill}-jobs`

— [Unstop llms.txt](https://unstop.com/llms.txt)

**YC jobs / WaaS**
- Paths:
  - `/jobs/location/india`
  - `/jobs/role/{software-engineer|designer|product-manager|recruiting-hr|sales-manager|marketing|support|operations|science}`
  - combined role and location: `/jobs/role/<role>/<location>`, e.g. `/jobs/role/operations/india`
  - remote: `/jobs/role/<role>/remote`

  Viewing the first listings needs no login, but the page says "Create a profile to see more jobs." — [YC jobs India](https://www.ycombinator.com/jobs/location/india)
- WaaS listing URLs follow `https://www.workatastartup.com/jobs/<id>`. — [WaaS example](https://www.workatastartup.com/jobs/86023)

**Wellfound**
- The location listing is `https://wellfound.com/location/india?page=N`. Startup directory: `https://wellfound.com/startups/location/india?page=N`. — [Wellfound India](https://wellfound.com/location/india); [Wellfound startups India](https://wellfound.com/startups/location/india?page=16)

**Instahyre**
- Job pages follow `https://www.instahyre.com/job-{id}-{title-slug}-at-{company}-{city}/`. There is a function list endpoint at `https://www.instahyre.com/api/v1/job_function/`. Search returns 35 results per page and is capped at 10,000 per filter combination. Full job descriptions reportedly need an account. The source is a vendor page and these claims are unverified. — [Apify Instahyre](https://apify.com/themineworks/instahyre-jobs-scraper)

### Inferences
- The India `geoId` is commonly cited as 102713980. I did not verify this here; the `location=India` text parameter is a safer default.
- Pagination on the LinkedIn guest endpoint is usually `start=0,25,50…` (assumed: community convention, not confirmed in a fetched source).
- For Internshala stipend filtering, the assignment's pattern `/internships/<category>-internship/stipend-20000/` is consistent with Internshala's path-based filters. The exact slug syntax should be checked by opening it in the browser once.
- For X/Twitter, a live search such as `https://x.com/search?q=("founder's office" OR "founders office") intern (india OR bangalore OR gurgaon OR mumbai)&f=live` needs login. The LinkedIn post equivalent is `https://www.linkedin.com/search/results/content/?keywords=hiring%20intern%20founder's%20office&sortBy=%22date_posted%22`, which also needs login. Both are unverified patterns.

### Gaps
- I did not confirm the exact URL filter syntax for Naukri / Naukri Campus, Foundit, Hirist, Hirect, Apna, Glassdoor India, Cutshort, Wellfound role/internship filters, or TopStartups.io. These should be captured by opening each site once and copying the URL after setting the filters.
- I did not verify Internshala's "posted in last 24h" equivalent. Listings sort by recency, but I found no URL parameter for posting date.

## Known blockers and safe workarounds; spotting aggregator or training-company spam

### Takeaway
- **Wellfound** uses DataDome bot protection.
- **Internshala** rate-limits bursts from a single IP.
- **YC, Instahyre and X** gate full content behind login. LinkedIn post search also requires login.

The compliant approach is to open each URL in the user's signed-in browser at human pace and read the page text, without solving CAPTCHAs, rotating proxies or using stealth tools. If a challenge page appears, skip the site and report it.

Spam filtering should combine Internshala's own red flags with a funded-company allow-list (YC, Cutshort funded-startups, Wellfound stage).

### Cited Findings
- **Wellfound and DataDome:** Wellfound is a published DataDome customer, and the case study reports 33% less bot traffic. Scraper vendors report their Wellfound crawlers being blocked. — [DataDome case study](https://datadome.co/customers-stories/33-less-bot-traffic-lower-costs-how-wellfound-gains-time-tranquility-with-datadome/); [Apify issue "crawler was blocked"](https://apify.com/radeance/wellfound-job-listings-scraper/issues/crawler-was-blocked-XqAsYnhQgH7kHeJmb)
- **Internshala rate limits:** Internshala limits bursts of requests from one IP. Public pages need no login. — [Apify s_actors Internshala](https://apify.com/s_actors/internshala-scraper.md)
- **YC jobs:** the page limits anonymous viewers ("Create a profile to see more jobs"), and applying goes through account.ycombinator.com. — [YC jobs India](https://www.ycombinator.com/jobs/location/india)
- **Instahyre:** full job descriptions reportedly require an account. — [Apify Instahyre](https://apify.com/themineworks/instahyre-jobs-scraper)
- **Internshala red flags (as computed by a scraper vendor):**
  - incentive-only pay, or token fixed pay of ₹100 or less
  - less than half of the shown pay guaranteed
  - unpaid, or a guaranteed stipend under ₹2,000/month
  - employer with 30+ postings and no hires shown
  - 10x more hires than postings
  - fee, deposit or investment mentioned
  - no company website combined with 20+ postings and no hires

  The vendor says a red flag is a reason to look closer, not proof of a scam. — [Apify s_actors Internshala](https://apify.com/s_actors/internshala-scraper.md)
- **Internshala's own fake-company guide:**
  - unrealistic pay
  - generic Gmail or Yahoo domains
  - missing or inconsistent company details
  - any request for training, registration or deposit fees
  - poor website or no LinkedIn presence
  - moving early to WhatsApp or Telegram
  - asking for Aadhaar, PAN or bank details before an offer

  Internshala says it reviews listings before publishing, and that its company profile pages show past postings and reviews. — [Internshala blog](https://internshala.com/blog/how-to-spot-fake-companies-at-internshala/)
- **Fake internship scams are a recognized problem in India**, including fee-based "internships". — [CyberPeace](https://cyberpeace.org/resources/blogs/internship-scams-exposing-financial-frauds-targeting-students); [Vikaspedia](https://en.vikaspedia.in/viewcontent/education/digital-litercy/information-security/being-safe-online-1/cyber-safety-scam-awareness-for-students/fake-internship-scams-a-growing-threat-for-students?lgn=en)

### Inferences
- **Practical spam heuristics for the agent:** exclude a posting if any of these hold.
  - The company has 20+ open internships across unrelated functions, typical of College KakshA, ThinkNovaa, Xander Continental, Dexterz, JobSPhere, TalentConnect and MediNex style posters.
  - The title includes "training", "certificate program", "virtual internship" or "learn & earn".
  - The listing mentions a fee or "registration".
  - The stipend is "performance-based" only.
  - The company's LinkedIn page has fewer than 50 employees and no funding mentions.
  - The company has no website domain.

  Include a posting if the company appears in the YC directory, the Cutshort funded-startups list or a Wellfound profile with a stage, or has a Tracxn/Crunchbase/Inc42 funding mention. The named spam companies come from the user's assignment and were not independently researched here.
- **Workaround pattern that bypasses nothing:**
  1. Navigate the signed-in browser to the filtered URL.
  2. Use get_page_text or read_page.
  3. Keep at least 5–10 seconds between pages and cap each site at a few pages per run.
  4. If a CAPTCHA or "verify you are human" page appears, stop for that site and log "blocked – check manually".
  5. Never call a CAPTCHA solver, rotate IPs or spoof headers.

- Plain fetch from a cloud agent will often fail because of robots or bot rules, as happened in this research with some sites. The cross-origin issue (CORS) only matters for in-page JavaScript calls. The guest endpoint should be opened as a page in the browser tab, not called through page JavaScript from another origin.
- Naukri is widely reported to use Akamai-style bot protection, but I found no primary source in this session.

### Gaps
- I have no primary documentation of rate limits for the LinkedIn guest endpoint. Anecdotally it is throttled (HTTP 429) after rapid paging, but no source was found here.
- I did not confirm the anti-bot vendors for Naukri, Foundit, Glassdoor India, Cutshort, Unstop or Apna.
- I found no source on how Google Forms hiring links are distributed. They mostly appear inside LinkedIn or X posts and WhatsApp or Telegram groups, so they can only be found by following links from posts.
