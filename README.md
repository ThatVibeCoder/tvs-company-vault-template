# Your Company Vault

Your company, written down as files: who you are, who you serve, how you sound, and the agent teams that do the work. Your AI reads it, so you don't have to explain your business in every new chat. You look through it in Obsidian.

It starts nearly empty on purpose. Your course lessons fill it in from your own answers.

## Your two repos
| Repo | What it's for | Made from |
|---|---|---|
| **Company vault** (this one), `<company>-company-vault` | What your business knows, and your agent teams | [tvs-company-vault-template](https://github.com/ThatVibeCoder/tvs-company-vault-template) |
| **Marketing headquarters**, `<company>-marketing-headquarters` | What runs without you: scheduled jobs, posts waiting to go out | [tvs-marketing-headquarters](https://github.com/ThatVibeCoder/tvs-marketing-headquarters) |

They stay separate. The one link is the headquarters dashboard, which reads your team files to draw its picture. Your website gets its own repo later in the course.

## Set it up
1. On GitHub, press **Use this template** and name your copy `<company>-company-vault`. Keep it **private**.
2. Give your AI the link to your copy and ask it to clone it onto your computer.
3. Ask your AI to finish the setup below.
4. In Obsidian, click **Open folder as vault** and pick this folder.

**For the AI finishing the setup:**
1. Check that this is the owner's own private copy, not the public template. If it isn't, stop and tell them.
2. Run `python3 tools/sync.py` once (Windows: `py tools/sync.py`). If it fails, follow "Keep it in sync" in `docs/REFERENCE.md`.
3. Tell the owner it's ready, and remind them of step 4 above. Leave `business.md` and `brand/` empty: the lessons fill them.

## Use it
- **Talk to it.** Open your AI in this folder and say what you want.
- **Call a team.** Type `/dev-team` or `/website-team` (in Codex, `$dev-team`). Those two come with the vault. Lessons build the rest.
- **Save.** Say "save my work" and it goes to GitHub.
- **Stop halfway.** Say "write a handoff" and the next chat picks up from there.
- **Update.** Say "update my vault to the newest version". What's new is in `CHANGELOG.md`.

## Find your way around
`START-HERE.md` lists where everything is. `AGENTS.md` has the rules your AI follows, with a spot at the bottom for your own. `MEMORY.md` is what it has learned. Every main folder has a `README.md` that says what goes in it.

You can ignore the folders that start with a dot, `CLAUDE.md` and `GEMINI.md`. The sync command keeps them up to date.

## Sharing it with a teammate
Give them **read access** to this repo. They clone it, open it in Obsidian and start with `company/onboarding/`. They send changes as a pull request for you to approve. They don't need the headquarters repo unless they run your automations.

## Never put in here
Keys or passwords, private client details the work doesn't need, code that runs on its own, or your website's files.
