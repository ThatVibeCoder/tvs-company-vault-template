---
name: speed-check
description: "Check that a page loads fast enough on a phone that strangers stay, and name what's slow and the fix in plain words. Use when the owner says run speed-check or is my page slow, before a page ships, and whenever a page gains images. Not for what the page says (review-a-page)."
---

# speed-check

Slow pages lose the people the traffic work earned.

## Read first, and only these
`knowledge/landing-pages.json` for the page's address, and the page's files in the website repo.

## Steps
1. **Measure it.** For a live page, run it through Google's free PageSpeed Insights (pagespeed.web.dev) on the Mobile tab: no account or key needed. Give the owner the score and how long the main content takes to show. More than about three seconds on a phone is losing people. For a page that isn't live yet, check the files instead (steps 2 and 3).
2. **Images are the usual thief.** Sized to how big they show, compressed, in a modern format (WebP), and below-the-fold images set to load lazily. No five-megabyte hero photos.
3. **Fonts:** the two brand fonts only, loaded once. Every extra font is a pause. Nothing else loading that the page doesn't use.
4. **Report:** FAST, or what's slow and the fix, in plain words. Make the fixes in the website repo when the owner says yes; they go live through "ship my landing page".

## Rules
- Speed is part of every fix, not a project of its own. Catch it per page and it never becomes one.
- Never trade away something the page needs (the proof, the form) for a faster score.
