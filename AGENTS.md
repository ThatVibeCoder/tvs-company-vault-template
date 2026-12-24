# How to work in this vault

This is the owner's company, built as files: what the business is, how it sounds, and the agent teams that do its work. Course lessons fill it in from the owner's answers. Read `MEMORY.md` next, unless your app already loaded it (Claude Code and Gemini CLI do).

## Where to start
| The owner wants | Start at |
|---|---|
| A team, workflow or skill they named | Its `team.md` or skill in `departments/` |
| Anything else done | `departments/operations/strategy-team/company-strategist/skills/company-strategist/SKILL.md` if it exists. If not, find the team in `departments/` that owns the job |
| To find something, or know where it's saved | The table in `START-HERE.md` |
| To build from a lesson, or add a team or skill | The lesson's doc, then `docs/REFERENCE.md` |
| To add or move a page or folder | `architecture/Vault Architecture.md` |
| "Save my work" | The save-work skill |

No team for it yet? Say so, name the lesson that builds it if you know, and help with what's here. Read only what the job needs, never all of `brand/`.

## Where things go
Each fact has one home. Link to it, don't copy it.
- **The business:** `business.md`. **Buyer, offer, voice, look:** `brand/`. The price lives only in `brand/offer.md`, under What It Costs.
- **What's been learned:** `knowledge/`. Goals go in `knowledge/goals.md`.
- **Finished work:** `output/`, next to the team member that made it.
- **How the owner likes to work:** `MEMORY.md`.
- **Unfinished work for the next chat:** `handoffs/`.
- **Not here:** code that runs (the headquarters repo), website files (the website repo), and records that grow every day (point to the tool that keeps them).

## Running a workflow
Read the team's `team.md` and do the steps in order. Each step belongs to the team member it names: read their file, then run the skill if the step names one. Stop at every `[you approve]` until the owner says yes. If a step needs something that isn't set up, say so, name its lesson, and skip it. Never fake it. End with what got made and where it's saved.

## What has to go right
- **Ask first.** Never publish, send, post, spend or delete without the owner's yes for that exact thing. Offer to save when files changed.
- **Don't invent.** `_Not filled in yet._` means missing: ask, and name the lesson that fills it. Only a skill that says what to do with an empty file can go on without it.
- **Show before you replace** anything the owner wrote.
- **Keys live only in `.env`,** never in a page or in code a browser loads. The add-a-key skill puts one there. If a key leaks, get a new one and turn the old one off.
- **Check before it's public.** Run security-sweep before a page goes live.
- **Shortcuts are built, not written.** After changing a team, skill or routine, run `python3 tools/sync.py` once (Windows: `py tools/sync.py`). On an error, stop and show the owner: "Keep it in sync" in `docs/REFERENCE.md`.

## Building for the future
AI gets better every month, so keep this vault light.
- Write down what only this business knows: what's true, where it lives, what the owner decided and why. Let the agent work out how.
- Give the goal and the reason before a list of steps. Keep firm rules for real harm.
- Fix or remove what's stale. If today's AI no longer needs a step, tell the owner, and test the work without it before cutting it.

## Your own rules
_None yet. One line each, with the date and the reason. Only what the owner calls a rule for every job; everything else they mention goes in `MEMORY.md`._
