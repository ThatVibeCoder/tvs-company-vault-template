---
name: style-the-page
description: "Put the brand's colors and fonts on file (three colors, two fonts) and then apply them to a page without drift. Use when the owner says fill in my brand colors and fonts, make it look like me, or a page looks off, and inside build my landing page. Not for the words (page-copy) or logos and graphics beyond the page."
---

# style-the-page

The brand files decide how every page looks. This skill fills them once, then applies them without drift.

## Read first, and only these
`brand/colors.md` and `brand/typography.md`. When styling a page, also that page's files in your website repo.

## Part 1: put the look on file (when either file still says `_Not filled in yet._`)
Say first: "Your Page Builder won't build a page without your colors and fonts, because a page without them is a guess. Three colors and two fonts is enough to start."

1. Ask: "Do you have a logo or a website I can read the colors and fonts from?" If they give a website link, read the page the way a visitor would and pull its real colors (hex codes) and fonts. If they drop a logo in `brand/assets/`, read its colors from the image. Say what you found and where.
2. If they're starting from nothing and like the look of a well-known brand's site, a `DESIGN.md` from Awesome DESIGN.md (if they have one in the website repo) is a good place to start picking from: show its colors and fonts as one of the choices. Otherwise pick with them, one at a time:
   - **Ink:** the color for text (usually near black).
   - **Paper:** the color for backgrounds (usually near white).
   - **Accent:** ONE color that says the brand. Offer three choices with hex codes and one line each on the feel.
   - **Headline font:** one with personality. **Body font:** plain and easy to read. Free Google Fonts only, unless they already own one.
3. Show the five picks back and wait for a yes.
4. Fill `brand/colors.md`: the At a Glance lines (Ink, Paper, Accent) and The Palette (each color, its hex code, what it's for). Fill `brand/typography.md`: the At a Glance lines and The Fonts (each font, where it's used, the Google Fonts name or the file in `brand/assets/`). Replace only the `_Not filled in yet._` markers. If a line already has an answer, show the old and the new and change it only on a yes.
5. Add one dated line under `## Updates` in each file, newest on top, like `- 2026-12-01: palette and fonts set (style-the-page)`.

## Part 2: style a page
0. First, look for design tools on this computer, the way the Page Builder's file says (Design tools on this computer), and use what's there. Your brand files still decide the colors and fonts.
1. Colors from `brand/colors.md` only: ink on paper, ONE accent moment per page, usually the action button, never the button plus extras.
2. Fonts from `brand/typography.md`: headline font for the hero and section titles, body font for everything else. Two fonts, never three.
3. Space is the cheapest polish there is. Generous room around the headline and the button beats any decoration.
4. Images only if they show the real thing: the product, the result, the owner. A stock photo of strangers shaking hands makes every page worse.
5. Check phone width last, always: does the headline fit, is the button reachable, does anything run off the side.

## Rules
- When in doubt, remove something. Pages die of addition.
- Dark sections are a choice, not a default.
- If the owner says it looks off and the files were followed, the FILES get the update (a brand call, with a dated line in `brand/guidelines.md` Updates), not a one-page exception.

## The ending
Tell the owner what's on file (in Obsidian: brand, then colors and typography) or what changed on the page. Offer once to save the work ("save my work").
