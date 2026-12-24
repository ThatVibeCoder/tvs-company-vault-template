# Vault Architecture

How this vault is laid out and how to keep it clean. Read it before you add, move or remove a page or folder. The rules for all other work are in `AGENTS.md`.

**The idea:** the vault holds what only your business knows and points to everything that changes daily. Your AI should get from the front door to the answer in a few steps, by following links, never by guessing.

## The folders
| Folder | What goes in it |
|---|---|
| `brand/` | Who you serve, what you sell, how you look and sound |
| `company/` | Direction, people, money, a new teammate's first day |
| `operations/` | How-to pages, policies, compliance |
| `sales/` | Your sales process, scripts, why buyers say yes or no |
| `marketing/` | Your social platforms and notes on your websites |
| `knowledge/` | What you've learned: goals, competitors, topics, reports |
| `clients/` | One folder per client, if you do client work |
| `departments/` | Your agent teams, their members and their skills |
| `routines/` | One page for each job that runs on its own |
| `handoffs/` | Unfinished work for the next chat to pick up |
| `architecture/`, `docs/`, `tools/` | How the vault is built, the exact formats, the sync command |

**`marketing/`, `sales/` and `operations/` hold what you know. `departments/` holds who does the work.** A team reads the first to do its job in the second.

A new top folder needs your yes, a `README.md` inside it, and a row here and in `START-HERE.md`.

## The three kinds of page
| Kind | What it holds | Example |
|---|---|---|
| **Knowledge** | What you know, and why | `brand/icp.md` |
| **How-to** | How one job gets done | a skill, or a page in `operations/playbook/` |
| **Pointer** | Where something lives and how to read it | `knowledge/notion-map.md` |

## The log test
Before you add anything, ask: **will this get a new row or a new file every time something happens?** If yes, it's a log. Keep it in the tool that already has it, and point to that tool from here.

| The information | Where it lives |
|---|---|
| Posts and how they did | The platform (or the headquarters repo, before they go out) |
| Leads, customers, deals, tasks | Your CRM or Notion, listed in `knowledge/notion-map.md` |
| Website visitors and searches | Google Analytics and Search Console |
| What ran on its own, and when | The headquarters repo's Actions page on GitHub |
| What changed in a file | Git's history |

A pointer says where it lives, how to read it, and what to take from it. It never holds a copy.

## Already here, kept on purpose
These grow over time, and that's fine:
- **`clients/<client>/log.md`:** the one real log, so nothing about a client gets missed.
- **`knowledge/reports/`:** the latest few of each kind, because lessons read the newest by name.
- **`handoffs/`:** short-lived, cleared about once a month.
- **`## Updates` lines:** one dated line when a page changes.
- **Files a lesson keeps in its team's folder,** like leads, briefs or scores. Keep each one short and current.

## Which page owns a rule
A rule lives on one page, and other pages link to it. When two pages say the same thing, they drift apart and your AI has to guess which is right. The steps for a job live in that job's skill or how-to page.

When you write down a decision, add the date and the reason. If it's only a habit, or not settled yet, say that. Never write an AI's idea as if you decided it.

## Keeping it clean
- **Short pages, one topic each.** About ten pages in a folder is plenty. After that, merge some.
- **Remove pages that are replaced or untrue,** once you say yes. Move what's still useful and fix the links first. Git keeps the old version.
- **The front files load in every chat,** so keep `AGENTS.md` and `MEMORY.md` short. `CLAUDE.md` and `GEMINI.md` only point to them.
- **After a big change,** ask a fresh chat to do a real job here, and fix the page that misled it.
