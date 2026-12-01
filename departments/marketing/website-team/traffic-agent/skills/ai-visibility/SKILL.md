---
name: ai-visibility
description: "Make a page easy for AI answer engines (ChatGPT, Perplexity, Google's AI answers) to find, understand and quote: answer first, the same plain names everywhere, a short real FAQ, the hidden labels that name the business, and crawlers let in. Use when the owner says run ai-visibility or wants to show up in AI answers, right after seo-foundations. Not for the search basics (seo-foundations)."
---

# ai-visibility

People ask ChatGPT and Perplexity instead of searching now. Those engines pick pages differently, and most small sites haven't caught up yet, which is the opening.

## Read first, and only these
`brand/offer.md` (The Offer, What It Costs), `brand/icp.md` (Their Words, Objections & The Catch), `brand/friction-points.md`, `business.md` (At a Glance), and the page's files in the website repo.

## Steps
1. **Answer first.** Open sections with the direct answer, then explain. AI engines quote the paragraph that answers cleanly; they skip the wind-up.
2. **Name things plainly, the same way everywhere.** "We build X for Y" beats clever positioning: an engine can't recommend what it can't parse. Use the IDENTICAL words for the business name, what it sells and who it serves on every page. Three ways of saying it reads to an engine like three different companies.
3. **Keep facts the same everywhere.** Prices, names, places and claims must match across every page and match `brand/offer.md`. Contradictions make engines trust none of them.
4. **A short, honest FAQ** of three to six real questions, in the buyer's words (Their Words, and the worries in `brand/friction-points.md`), each answered in one or two sentences, answer first. Question-shaped headings are exactly what answer engines lift. Never invent a question nobody asks.
5. **The hidden labels** (structured data, a small JSON-LD block in the page's head): the business name, what it sells, the area it serves if it's local, the address the site lives at, and the FAQ. Use only facts that are already on the page. Never add reviews or ratings that aren't real.
6. **Let the AI crawlers in.** `robots.txt` in the website repo should allow the AI engines' readers, not just Google's: today that list includes GPTBot and OAI-SearchBot (ChatGPT), ClaudeBot, PerplexityBot and Google-Extended. The names change, so check the current ones.
7. **The buyer's question.** Ask the owner the one question a buyer would type into ChatGPT about their kind of business (or write it from Their Words and check it with them). The page should answer it in one sentence. If it doesn't, that's the first fix.

Say what you changed, in plain words. Changes go live through the Dev Team's "ship my landing page".

## Rules
- Everything here is also just good writing for humans. If a step makes the page worse for a person, it's being done wrong.
- Never write fake questions, fake reviews or claims the owner can't back today.
