---
name: weekly-traffic-read
description: "Read last week's search traffic for the owner's site (Google Search Console and Bing) and say it in three plain lines with one thing to do. Use when the owner says how's my traffic, read my traffic or run my weekly traffic read. The Monday report that runs on its own is the traffic-report job in the headquarters repo. Not for setting up Search Console (seo-foundations) or competitors (the Researcher)."
---

# weekly-traffic-read

How many people found the site last week, where from, and the one thing worth doing about it.

## Read first, and only these
`routines/traffic-report/README.md` (where the weekly report runs and what it needs) and `knowledge/landing-pages.json` (which pages are live).

## Where the numbers come from (in this order; never guess a number)
1. **The weekly report, if it's running.** The traffic-report job in the owner's headquarters repo (`<company>-marketing-headquarters`, a folder next to this vault) runs every Monday as a GitHub Action and writes the report: what moved, what didn't, and one thing worth trying. Read the latest run: in the headquarters folder, if the GitHub command line tool is logged in, `gh run list --workflow traffic-report.yml --limit 1`, then `gh run download <run id> --name traffic-report` into a temporary folder outside this vault. Or ask the owner to open the Actions tab on GitHub, open the newest "traffic report" run and paste the report.
2. **Not set up yet:** say so in one line. Setting it up is the Weekly Traffic Report and Your Receipt lesson, and the how-to is `automations/traffic-report/README.md` in the headquarters repo. Its keys (`GSC_SERVICE_ACCOUNT_JSON`, `BING_WEBMASTER_API_KEY`) go in through the Dev Team's Keys Agent, into the headquarters repo's `.env`, plus a GitHub secret there. Never build a second scheduler for this: no cron job, no scheduled task on the computer, no new GitHub Action. The headquarters job is the one.
3. **For a read right now without it:** ask the owner to open Search Console, Performance, last 7 days compared with the 7 days before, and paste or screenshot the totals and the top searches and pages (and the same from Bing if they have it).

Leads from the form count most: ask the owner how many came in last week (they land in their inbox). Never read their email to count.

## Steps
1. Three lines, plain words: how many came (clicks and times shown), the biggest source or search, and the one thing worth doing about it.
2. Compare to the week before in one line: better, worse or flat, and the honest guess why.
3. Save it as `knowledge/reports/traffic-<YYYY-MM-DD>.md` only if the owner wants it kept. Keep a few, not a pile: when they stack up, delete the oldest (git keeps them).

## What to offer next
One offer, when the numbers point at it. A page getting seen but not clicked: seo-foundations on its title and description. A page getting clicks but no leads: review-a-page and speed-check on it.

## Rules
- Report small numbers plainly, like "eleven clicks, four from one search", and never dress them up. A new site's first weeks are almost empty, and that's normal.
- Give one recommended action, not five, because the read exists to cause one decision.
- It only reads. It never changes anything in Search Console, Bing or the site.
