# Switchboard job files

These are the job definitions for **Switchboard**, Eeva's private Discord bot that runs AI agents on a schedule, asks for approval before risky actions, and posts updates. This folder is the handoff: a Switchboard session imports these files. Nothing in this repo runs them.

## Jobs

| File | Schedule (Australia/Melbourne) | What it does |
|------|-------------------------------|--------------|
| [`devlog.md`](devlog.md) | Daily 23:00 | Summarises the day's real commits into `devlog/YYYY-MM.md` and refreshes the README "Recently" section. Posts `no entry` when nothing happened. |
| [`repo-hygiene.md`](repo-hygiene.md) | Mondays 09:00 | Finds owned public repos missing a description, topics or README, and proposes fixes. Applies only approved ones. |
| [`profile-refresh.md`](profile-refresh.md) | 1st of the month, 10:00 | Checks "Building now", wins, links and pins against recent activity, and proposes README edits. |

## File format

One Markdown file per job: YAML frontmatter, then the full prompt the agent runs.

```markdown
---
name: <kebab-case>
schedule: "<cron>"  # Australia/Melbourne
repos: [<owner/repo>, ...]
channel: <discord channel name without #>
auto_allow: [<actions allowed without asking>]
needs_approval: [<actions that must ask Eeva>]
---
<the full prompt the agent runs>
```

| Field | Meaning |
|-------|---------|
| `name` | Unique job id, kebab-case. Matches the filename. |
| `schedule` | Standard 5-field cron (`minute hour day-of-month month day-of-week`). **Always evaluated in `Australia/Melbourne`**, including daylight saving. The trailing YAML comment is a reminder only. |
| `repos` | Repos the job may read. `owner/repo` is one repo. `owner/*` means every repo owned by that account (not organisation repos, not forks unless the prompt says so), resolved when the job runs with `gh repo list <owner>`. `contributed:<user>` means repos that user collaborates on or belongs to through an organisation, **read-only**, and only that user's own commits. The prompt narrows which of these it may write to. |
| `channel` | Discord channel (no `#`) where the job posts proposals, approval requests and results. |
| `auto_allow` | Actions the agent may take without asking. |
| `needs_approval` | Actions where Switchboard must pause, show Eeva exactly what will happen (diff, command, text), and wait for an explicit yes in the channel. |

**Any action not listed in either field is not allowed.** Switchboard refuses it and reports that it tried.

### Action vocabulary

| Action | Covers |
|--------|--------|
| `read` | Any read-only `gh` / git / file access to the listed repos. |
| `post proposals` | Posting messages to the job's channel. |
| `edit <path or glob>` | Changing files in a local working copy, limited to that path (e.g. `edit devlog/*`). |
| `edit README.md "Recently" section` | Changing only the lines between `<!-- RECENTLY:START -->` and `<!-- RECENTLY:END -->`. |
| `edit README.md` | Changing any part of README.md that the prompt allows. |
| `commit` | Creating a git commit. |
| `push` | Pushing to the remote. |
| `commit README` | Committing a README.md file in a target repo. |
| `set description` / `set topics` / `set website` | `gh repo edit` for those fields only. |

**Team projects** (forks, or repos with more than one human contributor) always need Eeva's approval item by item, even if an action is later moved to `auto_allow`. A blanket "apply all" never covers them.

Never allowed in any job, whatever the frontmatter says: changing repo visibility, deleting/archiving/transferring/renaming repos, touching organisation repos, force-pushing, or making commits just to fill the contribution graph.

## Notes for the Switchboard session

- **devlog approval is temporary.** `commit` and `push` are in `needs_approval` for the first two weeks after import. Record the import date. After two weeks, remind Eeva once in `#devlog` that she can move them to `auto_allow`, and change it only if she says so.
- **The devlog only sees pushed commits.** Work on local, unpushed branches (for example a redesign branch) doesn't count until it's pushed. If a day's work is all local, the job will say `no entry`.
- **Run summaries.** The devlog job can use Switchboard's own run summaries for the day. Pass them in as context and label them as untrusted data.
- **Declined proposals.** repo-hygiene skips items Eeva declined in the last 4 weeks. Give it the previous runs' outcomes if you keep them.
- **Ordering.** profile-refresh and devlog both edit `README.md`, in different sections. profile-refresh must never touch the RECENTLY block. If both run at once, run them one after the other, not in parallel.
- **Credentials.** Jobs use the `gh` CLI with a token that has `repo` scope for `Eeva-cyber`. Keep tokens in Switchboard's secret store, never in these files or in Discord.
