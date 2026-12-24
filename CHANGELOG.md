# Changelog

## v8 · 2026-12-24
- The Company Strategist is now the Business Keeper: the team member that holds your business, buyer, offer and voice interviews. Already have a `company-strategist/` folder? Keep it, with everything in it. It's the same team member, your skills still work, and your lessons know to use it. Don't make a second one.
- Page headers and folder READMEs name the lessons as they are now.

### How to update
1. Take the new `AGENTS.md`. If you added anything to yours, move it into "Your own rules" at the bottom.
2. The other changes are one-line headers. They're optional, so never replace a page you've filled in.
3. Change `VERSION` to 8, run the sync command, then save-work.

## v7 · 2026-12-24
- `AGENTS.md` is about a third of its old length. The details moved: where each file goes, sync errors, adding a team and where corrections go are in `docs/REFERENCE.md`. It has a new part on building for the future, and a spot at the bottom for your own rules.
- New `MEMORY.md`: what your AI has learned, read at the start of every chat. `CLAUDE.md` and `GEMINI.md` now load it with `AGENTS.md`.
- New `handoffs/`: short notes that let a new chat pick up unfinished work.
- `README.md` is the front door and has the setup steps. `START-HERE.md` is only the map of where everything is.
- `architecture/Vault Architecture.md`, `docs/REFERENCE.md` and the folder READMEs are shorter. No folder or file moved, so your lessons and skills work as before.

### How to update
1. Add `MEMORY.md` (only if you don't have one) and `handoffs/README.md`.
2. Take the new `AGENTS.md`. If you added anything to yours, move it into "Your own rules" at the bottom.
3. Take the new `tools/sync.py`, `README.md`, `START-HERE.md`, `docs/REFERENCE.md` and `architecture/Vault Architecture.md`. If you added rows to a table, carry them over.
4. Take the new `save-work` and `add-from-template` skills (GitHub Agent).
5. The shorter folder READMEs are optional. Keep any you've filled in.
6. Change `VERSION` to 7, run the sync command, then save-work.

## v6 · 2026-12-01
- The Website Team now ships in the template, next to the Dev Team: `departments/marketing/website-team/`. Page Builder (write-headlines, page-copy, style-the-page, build-a-page, review-a-page) and Traffic Agent (seo-foundations, ai-visibility, speed-check, weekly-traffic-read), with two workflows, "build my landing page" and "audit my site".
- The Page Builder uses whatever design skills or design repos are on the owner's computer (a DESIGN.md, a builder, a polish or critique skill), suggests updating them, and works fine with none. Brand colors and fonts always come from `brand/`.
- `routines/traffic-report/README.md` now belongs to the Website Team (its Traffic Agent reads the report). The `brand/colors.md` and `brand/typography.md` headers name the Make It Look Like You lesson.

### How to update
1. Add the Website Team from the template as one folder: `departments/marketing/website-team/` (add-from-template). If you already built a Website Team from its lesson, keep yours: add-from-template shows the differences first.
2. Take the new `routines/traffic-report/README.md` header line (`team: Website Team`), and the new `AGENTS.md`, `README.md`, `departments/README.md`, `departments/marketing/README.md` lines that list the teams.
3. Take the new Dev Team `team.md`, `fix-my-form` and `add-from-template`.
4. In `brand/colors.md` and `brand/typography.md`, only the `**Filled by:**` line changed. Keep every line the owner filled in.
5. Run the sync command, then save-work.

## v5 · 2026-11-25
- Two repos: this vault (knowledge, teams, skills, descriptions of what runs) and your marketing headquarters (the things that run; template github.com/ThatVibeCoder/tvs-marketing-headquarters). README, START-HERE and AGENTS say which is which. The old engine repo is no longer used.
- New `architecture/Vault Architecture.md`: the two jobs of the vault, the three kinds of page, the log test, which page owns a rule, how a section is shaped, how settled each rule is, the map of top folders, and what never goes here.
- New `routines/`: one description page per job that runs on its own, with an example for `traffic-report` (the weekly traffic report). Sync now checks each routine page's header.
- New `clients/`: one folder per client (`setup.md`, and `log.md`, the one allowed log), with a made-up example client.
- A README in every top folder: what belongs, what never does, one example.
- Removed the dashboard leftovers (the Command Center section in `AGENTS.md` and `docs/REFERENCE.md`, its rows, its `.gitignore` lines and the unused dashboard code in `tools/sync.py`). Website files now live in your website repo (ship-a-page, fix-my-form, the Dev Team's "ship my landing page").
- The log test on `knowledge/`: `outliers.md` keeps only the latest top three, `topics.md` marks a used topic in place (no Used list), `hooks.md` folded into `marketing/social/hooks/<platform>.md`, `reports/` explained (kept as it works, a few reports, not a running record), `landing-pages.json` is a pointer list.
- add-from-template fetches from this template (it used to point at the old engine repo).

### How to update
1. Add the new folders from the template, one at a time: `architecture/`, `routines/`, `clients/` (add-from-template, one path each).
2. Add the new top-folder READMEs: `brand/README.md`, `company/README.md`, `departments/README.md`, `docs/README.md`, `marketing/README.md`, `operations/README.md`, `sales/README.md`, `tools/README.md`.
3. Take the new `tools/sync.py`, `AGENTS.md`, `START-HERE.md`, `README.md` and `docs/REFERENCE.md` (show the owner what changes in each first if they edited theirs).
4. Take the new Dev Team skills: `add-from-template`, `ship-a-page`, `fix-my-form`, `security-sweep`, and the Dev Team's `team.md` and Payments Agent files.
5. Move anything you wrote in `knowledge/hooks.md` into the matching `marketing/social/hooks/<platform>.md`, then delete `knowledge/hooks.md`. Take the new `marketing/social/hooks/README.md`, `knowledge/README.md`, `knowledge/outliers.md`, `knowledge/topics.md`, `knowledge/reports/README.md`, `knowledge/swipes/README.md`, `knowledge/packs/README.md`. Keep every line the owner already filled in.
6. Make your second repo from the headquarters template (its README walks you through it).
7. Run the sync command, then save-work.

## v1 · 2026-11-09
- First version of the company vault template: START-HERE front door, the router rule, company / operations / sales / marketing sections, brand, knowledge, departments (Dev Team), rules for every AI (AGENTS.md, CLAUDE.md, GEMINI.md), shortcuts for Claude Code, Codex, Cursor and Gemini, sync and the skill installer. The engine (dashboard, automations, website files, keys) lives in a separate repo.
