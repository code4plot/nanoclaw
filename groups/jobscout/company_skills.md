# Company Career Page Search Recipes

Before searching any company, check this file first. If a recipe exists, follow it. After any successful search, update or add an entry.

---

## Commonwealth Bank

- **URL:** https://www.commbank.com.au/about-us/careers.html (portal entry point)
- **ATS URL:** https://cba.wd3.myworkdayjobs.com/CBAcareers (Workday-hosted, direct search)
- **Search:** Keyword input + location filter in Workday portal
- **Notes:** Full JS render required — use Playwright. Current/former employees apply via internal "Sidekick" system. LinkedIn shows 64+ Data Scientist listings and is a reliable fallback.
- **Fallback:** https://www.linkedin.com/company/commonwealth-bank-of-australia/jobs/ | https://www.seek.com.au (search "Commonwealth Bank data scientist")
- **Last verified:** 2026-06-04

---

## Westpac

- **URL:** https://www.westpac.com.au/about-westpac/careers/
- **ATS URL:** https://ebuu.fa.ap1.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX (Oracle HCM)
- **Search:** Keyword search + location filter available on Oracle portal; "Data" category has ~15 positions
- **Notes:** JS-rendered via Oracle HCM. Search "data scientist" in keyword box, filter by Australia. Results load dynamically — Playwright required for reliable scraping.
- **Fallback:** https://www.linkedin.com/company/westpac/jobs/ | https://www.seek.com.au (search "Westpac data scientist")
- **Last verified:** 2026-06-04

---

## Google

- **URL:** https://www.google.com/about/careers/applications/jobs/results/?q=data+scientist&location=Australia
- **Search:** URL params: `q=<keyword>&location=<city or Australia>`. Can also filter by seniority in UI.
- **Notes:** JS-rendered SPA. Direct URL with query params works well. Use `q=senior+data+scientist&location=Australia` for filtered results. May experience geolocation redirects in some environments — if redirected, try with explicit `&hl=en_US&jlo=en_US` params.
- **Fallback:** https://au.linkedin.com/jobs/google-data-science-jobs-sydney-australia
- **Last verified:** 2026-06-04

---

## Macquarie Bank / Macquarie Group

- **URL:** https://recruitment.macquarie.com/en_US/careers
- **Search URL:** https://recruitment.macquarie.com/en_US/careers/search?keywords=data+scientist&Country=Australia
- **Search:** Keyword input + Country dropdown + Level filter. Supports filtering by Category and Employment Type.
- **Notes:** May trigger Cloudflare security block and show sign-in modal on first load — Playwright with stealth/wait required. Only 1 Senior Data Scientist role found in Jun 2026 search. Portal URL macquarie.com/careers redirects to China office — use recruitment.macquarie.com directly.
- **Fallback:** https://www.linkedin.com/company/macquarie-group/jobs/ | https://www.seek.com.au (search "Macquarie data scientist")
- **Last verified:** 2026-06-04
