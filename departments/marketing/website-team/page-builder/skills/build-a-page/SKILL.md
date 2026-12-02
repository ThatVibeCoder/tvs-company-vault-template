---
name: build-a-page
description: "Build one page that does one job in the owner's website repo: plan its sections, put in the words and the look, add the two-field form, and add it to knowledge/landing-pages.json. Use when the owner says build my landing page or build me a page. Not for the headline (write-headlines), checking a live page (review-a-page) or putting it live (the Dev Team's ship my landing page)."
---

# build-a-page

One page, one job, one reader, one action. Everything else is decoration.

## Read first, and only these
- `brand/offer.md`: The Offer, The Promise, What They Get, The Headline. (A page that sells another offer reads that offer's file in `brand/offers/` instead.)
- `brand/icp.md`: At a Glance and Their Words.
- `brand/colors.md` and `brand/typography.md`.
- `brand/voice.md`, for how it sounds.
- `knowledge/landing-pages.json`: the pages that already exist.
- `marketing/websites/`: the page there for the owner's current site, if one exists.
- The page-copy draft in the Page Builder's `output/`, if one exists.

**Stop if a file is empty.** If The Offer in `brand/offer.md` still says `_Not filled in yet._`, stop and name the Build Your Offer lesson. If `brand/icp.md` does, the Lock In Your ICP lesson. If `brand/colors.md` or `brand/typography.md` does, the Make It Look Like You lesson (or say "fill in my brand colors and fonts" and style-the-page fills them now). If The Headline is empty, write-headlines runs first. A page built before the offer is a redesign waiting to happen.

## Find the website repo
The page's files live in the owner's website repo, `<company>-website`: its own folder next to this vault (never inside it) and its own private GitHub repo, because every save there can put the site live. Look for that folder next to this vault.
- **Not there yet:** say so in one line (the Put a Test Page Live lesson's skill doc makes it, with a test page) and ask the owner's yes to have the GitHub Agent make it: a new private GitHub repo named `<company>-website`, cloned into a folder next to this vault. Never build the page inside this vault or inside the headquarters repo.
- **The site lives in a site builder** (the page in `marketing/websites/` names Wix, Squarespace, Webflow, Shopify or another one): the page gets built there, by the owner. Write the plan and the words as a build sheet in the Page Builder's `output/` (`build-sheet-<page-id>.md`) and walk them through it.

## Plan the page (show this before building)
The shape of a page that works:
1. **The top screen earns everything.** The headline from `brand/offer.md`, one line saying who this is for (the right stranger should think "that's me" in five seconds), and the one action button. Most visitors never scroll. The top screen has to work alone.
2. **One proof, big.** The single most impressive true thing: a result, a number, a real quote. If it isn't specific, credible and impossible to wave away, ship with NONE and say so. Never stack three weak ones.
3. **What they get,** in plain words, three to five items, no jargon left.
4. **The biggest worry,** answered in one calm sentence near the form.
5. **The form asks for as little as possible.** Name and email. Every extra field costs real people.
6. **The action again** at the bottom, for the ones who scrolled.

Show the owner the sections in order and the one action, in a few lines, and wait for a yes.

## Build it
0. Look for design tools on this computer, the way the Page Builder's file says (Design tools on this computer), and use what's there for the build and the polish. With none, build it as below.
1. Plain HTML and CSS in the website repo, unless that repo already uses something else: `index.html` for the main landing page, `<page-id>/index.html` for any other page. Nothing to install.
2. The words come from the page-copy draft; the look comes from style-the-page. Don't write new copy here.
3. **A page they love:** if the owner gives a link to a page they like, read it (with the Firecrawl key in `.env` if they set one up in the Proper API Key Setup lesson, or a plain page read if not). Take its layout and polish, never its words or images.
4. **The form:** exactly two fields, name and email, and a button that says what happens. Where the answers go is the API Manager's job (its pick-the-door picks the connection). A free form service that emails the owner needs no key. If the owner picks an email service like Resend, its key goes in only through the Keys Agent's add-a-key (into `.env`, never into the page), and the code that uses it runs on the server, never in code a browser downloads. Ask where leads should land (an email the owner reads every day). Never add a field.
5. Build mobile-first: check the phone-width view before calling anything done. That's where most strangers meet you.

## Register the page
Every page goes on the list in `knowledge/landing-pages.json` (the shape is in `knowledge/README.md`) the moment its files exist:
- **A new main landing page:** an entry with `kind: "landing"`, `parent: null`, its `route`, its `file` (the path inside the website repo, like `index.html`), the `offer` file it sells, a one-line `purpose`, `status: "draft"` and today's date as `built`. `url` stays empty until it ships.
- **A page that belongs to another page** (its form, thank-you page, upsell, or a product version, on the same domain or another one): `parent` is that page's `id`, and `kind` says which it is (`form`, `thank-you`, `upsell`, `product`). A page for a different offer names that offer's file (`brand/offers/<name>.md`). On another domain, set `domain`.
- **Rebuilding a page that's already listed:** update its entry. Never add a second one. Check the `id` and the `route` first.
- Keep the file valid JSON. The page list is a pointer list: never put visits or leads in it.

## Deliver
If a polish or critique design tool is installed, run it on the built page first and fix what it finds (never the words). Then show the built page (open it on the owner's computer) and one plain paragraph: what each section does and why it's in that order. Then hand to the Traffic Agent (seo-foundations, ai-visibility, speed-check) BEFORE it ships, then to the Dev Team's "ship my landing page". Nothing goes live from this skill.

## Rules
- One action per page. Two buttons doing different jobs is two pages pretending to be one.
- Everything claimed on the page must be true today, not true soon.
- The website repo is saved with history like everything else, so any edit can be stepped back to an earlier save (the Dev Team's undo rule).
