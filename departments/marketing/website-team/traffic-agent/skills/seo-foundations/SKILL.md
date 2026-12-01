---
name: seo-foundations
description: "The search basics every page gets before it ships (title, description, one main heading, image names, sitemap), plus connecting the site to Google Search Console and Bing Webmaster Tools once. Use when the owner says run seo-foundations, set up Search Console or Bing, or a new page is about to ship. Not for AI answers (ai-visibility) or reading the numbers (weekly-traffic-read)."
---

# seo-foundations

Not tricks. Just making the page easy to read for the machines that send strangers.

## Read first, and only these
`brand/offer.md` (The Offer), `brand/icp.md` (At a Glance), `knowledge/landing-pages.json`, and the page's files in the website repo.

## Steps, on every page
1. **Title tag:** what the page is and who it's for, under 60 characters, in the plain words someone would search. The page's job in one line.
2. **Description:** one honest sentence on what's here and why click. It's the little ad under the title in search results.
3. **One main heading** that matches what the title promised. Section headings say what each section actually is. Machines and skimmers read the same way.
4. **Name the images** in plain words (what the image shows), file names and alt text both, so they're findable and the page still makes sense if they fail to load.
5. **One page, one topic.** A page about two things shows up for neither. Split it instead.
6. **A sitemap and a robots file** in the website repo: `sitemap.xml` listing every live page from `knowledge/landing-pages.json`, and `robots.txt` that lets search engines in and names the sitemap. Add a page to the sitemap whenever one ships.

Say what you changed, in plain words. Changes go live through the Dev Team's "ship my landing page".

## Connect the engines, once (the Connect Search Console and Bing lesson)
The owner signs in; you give the exact clicks and lines.
1. **Google Search Console** (search.google.com/search-console, any Google account): add the site as a **Domain** property, which needs the owner's own domain. Google gives a TXT record; tell the owner exactly where it goes at their domain company (the DNS settings) and what to paste. DNS can take a while to show up: try Verify, and if it fails, wait and try again later rather than looping.
2. **No domain yet?** Skip Google for now and do Bing, which works with the free vercel.app address. Come back to Google after the Put It on Your Own Domain lesson.
3. **Bing Webmaster Tools** (bing.com/webmasters): if Search Console is already set up, import from it (the easy way). If not, add the site and prove it the way Bing offers (a DNS record, or a meta tag that goes in the page's head and ships with the page).
4. **Submit the sitemap** in both: the full address of `sitemap.xml`.
5. **Prove it:** both tools show the site as verified and the sitemap as received. Nothing shows overnight: engines take days to weeks to come around.

## Rules
- Write for the person, tune for the machine, in that order. A page shaped for robots reads wrong to humans and loses both.
- Never stuff words in unnaturally. If it reads like SEO, it's bad SEO.
- Read the numbers a few weeks after a page ships, never the first day: Search Console runs about three days behind. That's weekly-traffic-read's job.
