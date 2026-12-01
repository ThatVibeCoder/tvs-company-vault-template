---
name: Website Team
command: /website-team
department: Marketing
status: live
purpose: "Your pages on the live internet, and the traffic that finds them."
---
# Website Team

What this team owns: your landing page and every page after it (the headline, the words, the look and the build), and getting those pages found on Google, Bing and the AI answers people ask instead. The page files live in your website repo (`<company>-website`, its own repo in a folder next to this vault, never inside it). This vault keeps the list of your pages (`knowledge/landing-pages.json`), the drafts and the reports.

Two team members. The Page Builder makes the page, including every headline and every word on it. The Traffic Agent gets it found and reads the numbers. Your Dev Team does the plumbing for both: the Keys Agent stores any key, the API Manager wires where a form's answers go, and the Vercel Agent puts pages live.

## Members
- **Page Builder** (`page-builder/`): writes the headline and the words, makes the page look like you, and builds it.
- **Traffic Agent** (`traffic-agent/`): gets pages found by search engines and AI answers, and reads the traffic.

## Workflow: build my landing page
Say: "build my landing page"
Also say: build my website, make my landing page, I need a page
When: Your offer is locked and you want your first page (the Build and Launch Your Landing Page lesson). It stops first if `brand/offer.md`, `brand/colors.md` or `brand/typography.md` is still empty, because a page without them is a guess.
### Plan
1. **Page Builder** · build-a-page · checks the brand files and your website repo, then lays out one page with one job. [you approve]
### Write
2. **Page Builder** · write-headlines · writes five headlines from your offer and grades them; the winner goes in `brand/offer.md`. Skipped when `brand/offer.md` already has a headline, unless you ask for new ones. [you approve]
3. **Page Builder** · page-copy · writes the rest of the words, like you talk. [you approve]
### Look
4. **Page Builder** · style-the-page · makes it look like your brand, on purpose.
### Build
5. **Page Builder** · build-a-page · builds the page in your website repo, with the two-field form, and adds it to your page list.
### Get found
6. **Traffic Agent** · seo-foundations · the search basics, before the page ships.
7. **Traffic Agent** · ai-visibility · makes the page easy for AI answers to find and quote.
8. **Traffic Agent** · speed-check · checks it loads fast on a phone.
### Hand off
9. **Page Builder** shows you the finished page, then hands it to the Dev Team's "ship my landing page" workflow, which saves it and puts it live. [you approve]

## Workflow: audit my site
Say: "audit my site"
Also say: review my website, check my site, site health check
When: Once your landing page is live, then every three months.
### Review
1. **Page Builder** · review-a-page · walks every live page like a stranger would.
### Check
2. **Traffic Agent** · seo-foundations · checks what's live against the search basics.
3. **Traffic Agent** · ai-visibility · checks what AI answers can find and quote.
4. **Traffic Agent** · speed-check · checks every page loads fast on a phone.
5. **Security Checker** · security-sweep · sweeps the form path and the site for anything leaking.
### Report
6. **Page Builder** writes `knowledge/reports/site-audit-<YYYY-MM>.md` from the steps above: each finding sorted Quick win, Strategic or Long-term, with the team member who owns it, ending with the ONE fix to do first.

## Memory
Habits every team member on this team should share land here. A correction about one team member goes in that member's own file instead.
