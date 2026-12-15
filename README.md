# rove-bots

Bot templates for [Rove](https://rove.run). A Rove bot is a standing agent on your own machine: it has a home folder with `SOUL.md` and `MEMORY.md`, answers in one pinned chat, starts coding sessions for real work, and can wake on a schedule. Everything here is listed on [rove.run/bots](https://rove.run/bots).

## Install one

```bash
rove bot install https://raw.githubusercontent.com/Sma1lboy/rove-bots/main/review-desk/rove-bot.json
```

Read the package first. A new bot runs with permission prompts bypassed, `soul` becomes its `SOUL.md` word for word, and each routine's `precheck` is a shell command that runs on your machine every time the routine fires.

| Bot | What it does |
| --- | --- |
| [Review Desk](review-desk) | Gets PRs that ask for your review ready to read, with test results and draft comments |
| [Issue Triage](issue-triage) | Reproduces each new issue on your repos and drafts the reply |
| [Dependency Keeper](dependency-keeper) | Tries upgrades in a separate checkout every Monday and brings back the ones that pass |
| [Release Scribe](release-scribe) | Writes release notes when you push a tag |
| [Tech Radar](tech-radar) | Morning note on changes in the libraries your repos use |
| [Researcher](researcher) | Researches a technical choice and tries it in a throwaway checkout |
| [Docs Keeper](docs-keeper) | Each Friday, fixes docs that no longer match the code |
| [Service Watch](service-watch) | Checks your services every five minutes and tells your phone when one goes down |
| [Rule Keeper](rule-keeper) | Turns your corrections to coding agents into rules |
| [Dispatcher](dispatcher) | Splits a big job into parallel sessions and puts the results together |
| [Repo Guide](repo-guide) | Answers colleagues' Lark questions from your checkout, after you approve each reply |
| [Daybook](daybook) | Morning plan, evening wrap-up, Friday report |

## Package format

One folder per bot, holding `rove-bot.json` and the avatar next to it:

```
review-desk/
  rove-bot.json
  avatar.png
```

```json
{
  "id": "review-desk",
  "name": "Review Desk",
  "description": "One sentence for the directory.",
  "by": "Your name",
  "avatar": "avatar.png",
  "soul": "# Who I am\n\n...\n\n## What I am for\n\n...",
  "routines": [
    { "name": "Weekly check", "schedule": "0 9 * * 1", "prompt": "What to do on each run.", "precheck": "test -s \"$HOME/some-file\"" }
  ],
  "requires": { "connectors": ["github"], "mods": ["issues"], "cli": ["gh"] }
}
```

| Field | Rule |
| --- | --- |
| `id` | Lowercase letters, digits, `-` and `_`, up to 32 characters. Must not clash with a bot already listed. |
| `name` | Up to 80 characters. |
| `description` | Required, up to 300 characters. Shown on rove.run/bots. |
| `soul` | The whole `SOUL.md`, up to 8,000 characters: a `# ` title, then `## ` sections. The usual sections are Who I am, What I am for, How I talk, Boundaries. Use `prompt` instead if you only want to fill in "What I am for". |
| `routines` | Up to 5. Each is `{ name, schedule, prompt, precheck? }` with a five-field cron `schedule`; Rove creates it as `<bot name>: <name>` and delivers `prompt` into the bot's chat. A `precheck` that exits non-zero skips the run without calling a model. |
| `requires` | `connectors` (`github`, `lark`, `weixin`), `mods` (mod ids) and `cli` (commands on `PATH`). Install stops and says what to set up if one is missing. |
| `avatar` | A path next to `rove-bot.json` (`.png`, `.svg`, `.jpg`, `.webp`) or an `https` URL. Square, transparent background. |
| `by` | Optional. Defaults to the repository owner. |

The full rules are in the [Bots docs](https://docs.rove.run/rove/bots) and in `readBot` in Rove's `scripts/scan-mods.mjs`.

### What a package cannot say yet

- **Event triggers.** Package routines are cron only. A bot that should wake on a GitHub event (`pr_review_requested`, `issue_opened`, a new tag) says in its `SOUL.md` to create that routine itself the first time it runs, with `rove api routine-create --event … --target-task "$ROVE_TASK_ID" --target-tab tab-1`. Review Desk, Issue Triage and Release Scribe do this.
- **`--precheck-fire-on`.** To fire only when something changed, compare with `$ROVE_PRECHECK_PREV_STDOUT` inside the precheck and print the new state. Service Watch does this.
- **The bot's home path.** A precheck runs in the routine's own folder, not the bot's. Bots here keep their settings in `~/.rove/bots/<id>/` and the precheck reads `"${ROVE_HOME_DIR:-$HOME}/.rove/bots/<id>/…"`, so install them without `--id`.

## Check a package

From a Rove checkout:

```bash
node --input-type=module -e 'import {readBot} from "./scripts/scan-mods.mjs"; import {readFileSync} from "node:fs"; for (const f of process.argv.slice(1)) { const {why}=readBot(readFileSync(f,"utf8"),"https://x/"); console.log(why ? `FAIL ${f}: ${why}` : `ok   ${f}`) }' ../rove-bots/*/rove-bot.json
```
## Add your bot

- **Here:** open a pull request that adds one folder. Write the `soul` yourself; if a bot is inspired by someone else's prompt or template, say so in the pull request, and do not paste their text.
- **In your own repository:** make it public, add the `rove-bot` topic, and put `rove-bot.json` at the root or one folder down (one bot per folder). rove.run/bots picks it up on its next daily scan.

In both cases the pull request or README should list every `precheck` command, since it runs on other people's machines.

## Where the first twelve came from

Each one was rewritten for Rove from a popular template or tool, with no prompt text copied:

| Bot | Inspired by |
| --- | --- |
| Review Desk | [PR-Agent](https://github.com/The-PR-Agent/pr-agent), Code Copilot (GPT Store), VoltAgent's code-reviewer subagent |
| Issue Triage | [OpenHands](https://github.com/OpenHands/OpenHands) issue resolver, n8n support triage templates |
| Dependency Keeper | [Renovate](https://github.com/renovatebot/renovate), [osv-scanner](https://github.com/google/osv-scanner) |
| Release Scribe | [git-cliff](https://github.com/orhun/git-cliff), [release-please](https://github.com/googleapis/release-please) |
| Tech Radar | n8n's personalized tech newsletter template |
| Researcher | [gpt-researcher](https://github.com/assafelovic/gpt-researcher), [open_deep_research](https://github.com/langchain-ai/open_deep_research) |
| Docs Keeper | VoltAgent's docs-drift-editor subagent |
| Service Watch | n8n's uptime monitoring template |
| Rule Keeper | ClawHub's self-improving-agent skill |
| Dispatcher | [AutoGen](https://github.com/microsoft/autogen), [CrewAI examples](https://github.com/crewAIInc/crewAI-examples) |
| Repo Guide | AskTheCode (GPT Store), n8n's chat-with-docs templates |
| Daybook | n8n's timesheet and standup templates |
