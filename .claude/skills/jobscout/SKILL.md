---
name: jobscout
description: >
  NanoClaw sub-agent that scouts job openings at specified companies. Trigger this skill
  whenever the user wants to search for jobs, find open roles, scout positions, check
  career pages, or look for job openings at one or more companies. JobScout browses
  company career websites using agent-browser, deduplicates against a SQLite log of
  previously seen requisitions, presents new findings to the user, and hands selected
  openings off to the ResumeWriter sub-agent via a shared file. Always use this skill
  for any job search, career scouting, or role-finding task — even if the user phrases
  it casually like "check if Stripe has any PM roles" or "any new jobs at Shopify?".
compatibility: "Requires: agent-browser, sqlite3. Files: context.md, seen_reqs.db, handoff.json."
---

# JobScout

Scout job openings across company career pages, deduplicate against a local seen-log, and hand selected listings to ResumeWriter.

## Prerequisites

- `agent-browser` container skill is active
- Python 3.11+ available in the container
- `skills/jobscout/` package present in the workspace

## Inputs

Collect these from the user before running. Ask for any that are missing.

| Field      | Description                        | Example                          |
|------------|------------------------------------|----------------------------------|
| companies  | One or more company names          | ["Stripe", "Shopify"]            |
| keywords   | Role keywords to match             | ["product manager", "growth"]    |
| seniority  | Target seniority levels            | ["senior", "staff", "lead"]      |
| locations  | Preferred locations (or "remote")  | ["London", "remote"]             |

Accepted seniority values: `senior`, `staff`, `lead`, `principal`, `director`, `manager`, `junior`, `mid`.

## Running the skill

```python
import sys
sys.path.insert(0, "/workspace")   # or wherever the skills/ package lives
from skills.jobscout import run

run({
    "browser":   browser,          # AgentBrowser instance
    "workspace": "/workspace",     # absolute path for persistent files
    "companies":  ["Stripe"],
    "keywords":   ["product manager"],
    "seniority":  ["senior", "staff"],
    "locations":  ["remote"],
})
```

## Six-step workflow

### Step 1 — Resolve career page URLs
- Check `context.md` for `CompanyName: https://...`
- If absent: search `"<company> careers jobs"`, identify the careers URL, append to `context.md`

### Step 2 — Browse and extract listings
- Navigate to the career page; apply keyword / seniority / location filters via site UI (pass 1)
- Collect `req_id`, `job_title`, `location`, `date_posted`, `job_description` (full text), `url`, `company`
- Paginate up to 50 listings per company

### Step 3 — Deduplicate
- Age-out rows older than 90 days from `seen_reqs.db`
- Drop any listing where `(req_id, company)` already exists

### Step 4 — Log new findings
- INSERT new listings into `seen_reqs.db`

### Step 5 — Present results
- Numbered list grouped by company: title, location, date_posted, url
- Prompt: `"Which would you like to apply for? Enter numbers, 'all', or 'none'."`

### Step 6 — Write handoff
- Write `handoff.json` with `source_agent`, `target_agent`, `timestamp`, `selections[]`

## Persistent files (all under workspace)

| File           | Purpose                                    |
|----------------|--------------------------------------------|
| `context.md`   | `CompanyName: https://career-url` cache    |
| `seen_reqs.db` | SQLite dedup log (90-day rolling window)   |
| `handoff.json` | Selected listings for ResumeWriter         |

## Error handling

| Situation                        | Behaviour                                           |
|----------------------------------|-----------------------------------------------------|
| Career page 404 / browser error  | Remove from `context.md`, re-discover URL           |
| No matching jobs at a company    | Print "No matches at \<company\>", continue         |
| `req_id` absent                  | Derive slug `<company>-<title-kebab>-<location-kebab>` |
| Browser timeout                  | Retry once; warn and skip if still failing          |
| `handoff.json` already exists    | Overwrite silently                                  |
| Invalid user selection input     | Re-prompt once with guidance                        |
