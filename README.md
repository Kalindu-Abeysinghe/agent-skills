# agent-skills

A set of agent skills I use in my day-to-day development workflow.

## Installation

Add the skills to your agent with the [skills](https://github.com/vercel-labs/skills) installer:

```bash
npx skills add Kalindu-Abeysinghe/agent-skills
```

The installer lists the skills in this repo and asks which ones to install and for which agent.

## Skills

| Skill | What it does |
| --- | --- |
| [raise-pr](skills/raise-pr/SKILL.md) | Opens a GitHub pull request from the current branch. Fills in the repo's own PR template, or a bundled one chosen by change type, and writes a terse title and summary. |

### raise-pr

```
/raise-pr [target-branch] [type] [draft]
```

- `target-branch`: the branch to merge into. Defaults to `main`.
- `type`: `feat`, `fix`, `docs`, `chore`, `perf` and so on. Inferred from the commits when not given.
- `draft`: opens the pull request as a draft.

Requires `git` and an authenticated [GitHub CLI](https://cli.github.com/) (`gh`).
