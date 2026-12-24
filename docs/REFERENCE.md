# Reference

The exact details behind `AGENTS.md`. Read only the section a job needs. If the two ever disagree, `AGENTS.md` wins.

## Where everything goes

`START-HERE.md` says which folder. This table gives the exact file, where the name matters. If something has no home in either one, run the log test in `architecture/Vault Architecture.md`, ask the owner, then add a row here. A lesson can also set up files inside its own team's folder (leads, briefs, scores, ad tests); that lesson's doc says where.

| What it is | Its one home |
|---|---|
| What you sell, the money, the week, the tools | `business.md` |
| Your main buyer | `brand/icp.md`; another kind of buyer gets `brand/icps/<name>.md`, used only when a job names it |
| Your main offer, its price (What It Costs) and its headline | `brand/offer.md`; anything else you sell gets `brand/offers/<name>.md` |
| What stops a buyer | `brand/friction-points.md` |
| What you believe that your industry gets wrong | `brand/contrarian-take.md` |
| How you sound: a map of where your real words live, plus short samples | `brand/voice.md` |
| Your content mix and where you post | `brand/channels.md` |
| Banned words, formatting, never-do calls | `brand/guidelines.md` |
| Colors, fonts, logos | `brand/colors.md`, `brand/typography.md`, `brand/assets/` |
| Your business audit | `knowledge/business-audit.md` |
| Your goals | `knowledge/goals.md` |
| Your content topics | `knowledge/topics.md` |
| Openers that work, and ones to try | `marketing/social/hooks/<platform>.md` |
| Competitors, one file each | `knowledge/competitors/<name>.md` |
| Other people's marketing worth learning from | `knowledge/swipes/`, `knowledge/outliers.md` |
| Reports: site audits, checkups, traffic, content, ads | `knowledge/reports/` (names are in its README) |
| Every landing page and the offer it sells | `knowledge/landing-pages.json` (its shape is in `knowledge/README.md`) |
| Your databases in Notion or a CRM | `knowledge/notion-map.md` |
| A client's facts, their log, and anything made for them | `clients/<client>/setup.md`, `clients/<client>/log.md`, `clients/<client>/` |
| A job that runs on its own | `routines/<name>/README.md` (the code lives in the headquarters repo) |
| Finished work | `output/` next to the team member that made it |
| Unfinished work for the next chat | `handoffs/<YYYY-MM-DD>-<job>.md` |
| Posts waiting to go out | the headquarters repo's `posts/` folder |
| Your website's files | the website repo |
| Website numbers, payments, raw recordings | never saved here; read them where they live |

## The shape: departments, teams, team members, skills

```
departments/<department>/                 a department (marketing, sales, it-systems, operations), with a README.md
  <team>/team.md                          an agent team: its header, members, workflows and memory
  <team>/<member>/<member>.md             a team member: Status, Team, its job, Output, Memory
  <team>/<member>/skills/<skill>/SKILL.md a skill: one job that team member knows how to do
  <team>/<member>/output/                 that team member's finished work
```

- **A team** = a workflow and the skills of its members. Its `team.md` starts with a header (`name`, `command: /<team-folder>`, `department`, `status: seeded|live`, `purpose`), lists its members, and writes each workflow like this:
  ```
  ## Workflow: build my landing page
  Say: "build my landing page"
  Also say: build my website, make my landing page
  When: one line on when to run it.
  ### Plan
  1. **Page Builder** · build-a-page · what happens in this step.
  2. **You** read it and say yes or what to fix. [you approve]
  ### Ship
  3. **Vercel Agent** · ship-a-page · what happens.
  4. **Page Builder** hands it to the next team, with no skill named.
  ```
  Phases are `###` headings. A step is numbered `1. **Team member** · skill-name · what happens` when it runs a skill, or `1. **Team member** what happens` when that member does it without a skill. `[you approve]` marks a stop where the owner has to say yes. `Also say:` lists other ways the owner might ask for it.
- **A team member's file** starts with `**Status:** seeded` (its folder is waiting; a lesson sets it up) or `**Status:** live` (set up and working), then `**Team:**`, then this exact line: "Each skill names the files it reads. Read those, then this file, and stay inside this file's edges." When asked to act as a team member, read its file first and stay inside its edges.
- **A skill** is a folder inside the team member that owns it, with one `SKILL.md` that starts with `name:` (the same as its folder) and `description:` (what it does and the words that should trigger it). Skill names are unique across the whole repo.

## Commands: every team and every skill can be summoned

Sync builds a shortcut for every team, workflow and skill, in `.claude/skills/`, `.agents/skills/`, `.gemini/commands/` and `.cursor/commands/`. Never write or edit anything in those folders: the real skill lives inside its team member.

- **Claude Code, Gemini CLI, Cursor, Grok Build:** type `/dev-team`, `/ship-my-landing-page` or `/save-work`. (Grok Build needs you to trust the folder first.)
- **Codex:** type `$dev-team`, or pick from the `/skills` menu.
- **Any other AI:** say it in plain words, like "run my dev team".

## Keep it in sync

Run it once after a team, team member, skill, workflow or routine is added, renamed or removed. It checks the structure and rebuilds every shortcut. Adding `--check` changes nothing and only reports; save-work runs that before every save.

- **Mac or Linux:** `python3 tools/sync.py`
- **Windows:** `py tools/sync.py` (if that isn't found, `python tools/sync.py`)

**A line starting with FIX:** show the owner that exact line and stop. Don't fix and rerun on your own.

**BLOCKED:** your AI's safety settings stopped the write. Ask the owner to approve the command, or to run it in their own terminal, then run it once more.

**If none of those work, Python isn't installed.** Give the owner the one command for their computer and wait. Never install it yourself, and never build the shortcuts by hand.
- **Windows:** `winget install Python.Python.3.12`, then close and reopen the terminal
- **Mac:** `xcode-select --install`, then accept
- **Linux:** `sudo apt install python3` (or their system's own installer)

## Adding something new

First check that it isn't already here under another name. Two members or two skills doing one job is a bug: build onto the one that's there.

- **From a lesson:** the lesson's doc says which team, team member or skill it builds. Follow it exactly, write what it gathers into its one home, then run sync. If a file is already there, show the owner what would change and get a yes before replacing it. Change `business.md` or `brand/` only where the doc says to. Installing a skill doesn't need either one read.
- **A team:** comes from its lesson. Never make a team folder by hand to hold a stray file.
- **A team member:** a folder inside its team with `<member>.md` in the shape above and a `skills/` folder. Add it to the team's Members list, then run sync.
- **Setting up a seeded team member:** fill in its job, change `**Status:** seeded` to `**Status:** live`, then run sync.

## Memory: where corrections live

Write it down when the owner says "always" or "remember", or makes the same correction twice.

| The correction is about | It goes in |
|---|---|
| The business, the buyer, the brand | that fact's own file, with a dated line under `## Updates` |
| How the owner sounds | `brand/voice.md`, only once the owner confirms, marked (owner confirmed) |
| How one team member works | `## Memory` in that member's file |
| How a whole team works | `## Memory` in its `team.md` |
| A rule for every job | "Your own rules" in `AGENTS.md`, when the owner says it's a rule |
| How the owner likes to work | `MEMORY.md` |
| Anything else the next chat would get wrong | `MEMORY.md` |

Skills don't hold memory, so they still work when they're shared.
