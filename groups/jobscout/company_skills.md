# Company Career Page Search Recipes

Before searching any company, check this file first. If a recipe exists, follow it. After any successful search, update or add an entry.

If the primary ATS URL fails (Cloudflare block, login wall, 404, JS timeout after retry), do **not** use any alternative URL. Report to Andy with the specific reason and any error message received, then skip that company.

---

## Commonwealth Bank

- **URL:** https://www.commbank.com.au/about-us/careers.html (portal entry point)
- **ATS URL:** https://cba.wd3.myworkdayjobs.com/CommBank_Careers (Workday-hosted, authoritative direct URL — confirmed working Jun 6)
- **Search URL:** https://cba.wd3.myworkdayjobs.com/CommBank_Careers?q=data+scientist
- **Search:** Keyword input + location filter. Append `?q=<keyword>` to the base URL for direct search.
- **Notes:** Workday portal accessible via direct URL with query params. JS-rendered. Job URLs follow pattern: `https://cba.wd3.myworkdayjobs.com/en-US/CommBank_Careers/job/<location>/<title>_<REQ-ID>`
- **Last verified:** 2026-06-06 ✓

---

## Westpac

- **URL:** https://www.westpac.com.au/about-westpac/careers/
- **ATS URL:** https://ebuu.fa.ap1.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX (Oracle HCM — confirmed Westpac portal Jun 6)
- **Search URL:** https://ebuu.fa.ap1.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX/jobs?keyword=data+scientist
- **Search:** Keyword search via `keyword=` URL param. ~5 data scientist results. Results load dynamically.
- **Job URL pattern:** https://ebuu.fa.ap1.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX/job/<jobId>/ (stable deep link — confirmed working)
- **Notes:** Shared Oracle HCM infrastructure — may occasionally serve a different company's listings depending on session/routing. If the portal shows a non-Westpac logo, reload. Individual job deep links use the `/job/<ID>/` pattern and are stable.
- **Last verified:** 2026-06-06 ✓

---

## Google

- **URL:** https://www.google.com/about/careers/applications/jobs/results/?q=data+scientist&location=Australia
- **Search:** URL params: `q=<keyword>&location=<city or Australia>`. Can also filter by seniority in UI.
- **Notes:** JS-rendered SPA. Direct URL with query params works well. Use `q=senior+data+scientist&location=Australia` for filtered results. May experience geolocation redirects in some environments — if redirected, try with explicit `&hl=en_US&jlo=en_US` params. Jun 6: only 1 Senior role found; Director searches (26 results) returned no data science director titles — likely no Director openings in AU at this time.
- **Last verified:** 2026-06-06

---

## Macquarie Bank / Macquarie Group

- **URL:** https://recruitment.macquarie.com/en_US/careers
- **Search URL:** https://recruitment.macquarie.com/en_US/careers/search?keywords=data+scientist&Country=Australia
- **Direct job URL pattern:** https://recruitment.macquarie.com/en_US/careers/JobDetail/<Title>/<jobId>
- **Search:** Keyword input + Country dropdown + Level filter.
- **Notes:** May trigger Cloudflare security check or sign-in modal on first load — dismiss and retry once. Portal URL macquarie.com/careers redirects to China office — always use recruitment.macquarie.com directly. As of Jun 6 evening search: 0 active Data Science roles in Australia — previous roles (jobIds 18854, 13030, 22096) all closed/filled.
- **Last verified:** 2026-06-06 (0 results)

---

## Visa

- **URL:** https://corporate.visa.com/en/careers.html
- **ATS URL:** https://visa.wd5.myworkdayjobs.com/Visa (Workday — confirmed correct Jun 6)
- **Search:** Keyword input + location filter in Workday portal
- **Notes:** 0 current open Senior/Director Data Science roles in Australia as of Jun 6. Several past roles found on SmartRecruiters (expired): Director Data Science – VCA Australia, VP Head of VCA AuNZPI. Check back periodically — roles do exist but are infrequent.
- **Last verified:** 2026-06-06 (0 current results)

---

## Mastercard

- **URL:** https://careers.mastercard.com/us/en/search-results
- **Search:** Keyword + location filter. Portal uses Phenom People platform.
- **Notes:** Portal shows ~23 Australia roles total but none are Senior/Director Data Science as of Jun 6. Location filter can be unreliable — may show count without surfacing listings. Search via URL params: `?keywords=data+scientist&location=Australia`
- **Last verified:** 2026-06-06 (0 matching results)
