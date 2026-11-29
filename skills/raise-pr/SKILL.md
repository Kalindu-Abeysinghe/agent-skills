---
name: raise-pr
argument-hint: '[target-branch] [type: feat|fix|docs|chore|perf|...] [draft]'
description: Opens a GitHub pull request from the current branch to a target branch (main unless another is given), filling in the repo's PULL_REQUEST.md template, or a bundled template chosen by change type when the repo has none, and writing a terse, plain-language title and summary. Takes optional arguments for the target branch and the change type (feat, fix, docs, chore, perf, ...); the type is inferred from the commits when not given. Use this whenever the user asks to open, create, raise, or cut a PR — including phrasings like "PR this into develop", "make a pull request to staging", or "open a PR for this branch" — and even if they don't mention the template by name. Requires git and an authenticated gh CLI.
---

# Raise PR

Open a pull request from the branch the user is on into a target branch (`main` unless they name
another), with the repo's own PULL_REQUEST.md template filled in properly, or one of this skill's
bundled templates when the repo has none, and a terse, plain-language title and summary.

The value here is that the boring, error-prone part (finding the template, reading the diff, filling
every section honestly, pushing the branch) happens reliably.
template is the repo's contract with its reviewers — treat it as load-bearing, not as a suggestion.

## Arguments

Both are optional and can come in any order, as skill arguments (`/raise-pr develop fix`) or in the
user's own words ("raise a docs PR into staging").

| Argument      | Meaning                                                                                                                                                                                                   | When missing       |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| target branch | The base the PR merges into: `main`, `develop`, `release/24.3`                                                                                                                                            | `main`             |
| change type   | A conventional-commit type: `feat`, `fix`, `docs`, `chore`, `perf`, `refactor`, `test`, `ci`, `build`, `style`, `revert`, plus any type the repo's own commit rules add (for example `enhc`) and `hotfix` | Inferred in step 3 |

Telling them apart: a word that is a known change type is the type; anything else is the target
branch. `draft` anywhere means open the PR as a draft. An explicit argument always wins over
anything inferred.

## Workflow

### 1. Establish the target branch

Use the target from the arguments or the prompt ("PR to develop", "into staging", "against
release/24.3"). If none was given, the target is `main`. Do not ask.

Then confirm it exists:

```bash
git fetch origin
git rev-parse --verify "origin/<target>"
```

If it doesn't resolve (a mistyped name, or a repo whose default branch is not `main`), list the
plausible candidates (`git branch -r | grep -i <fragment>`, `git remote show origin | grep 'HEAD
branch'`) and ask rather than inventing a base. Say which target you are using in the step 9
preview, so a wrong default is caught before anything is created.

### 2. Sanity-check the working state

```bash
git branch --show-current          # empty output means detached HEAD — stop and say so
git status --short                 # uncommitted work?
git log --oneline "origin/<target>..HEAD"
```

Two things to surface before going further:

- **Uncommitted changes.** Mention them and ask whether to commit or leave them behind. Never
  commit on the user's behalf without asking — you don't know if that work is half-finished.
- **No commits ahead of the target.** There's nothing to open a PR for. Say that plainly instead of
  creating an empty PR.

Also check whether a PR already exists for this branch:

```bash
gh pr list --head "$(git branch --show-current)" --state open
```

If one does, don't open a second. Show the user the existing PR and offer to update its title and
body instead (`gh pr edit`), which is almost always what they actually wanted.

### 3. Establish the change type

If a type was given in the arguments, use it. Otherwise infer it, in this order:

1. **The commits on the branch.** Read their subjects:

   ```bash
   git log --format='%s' "origin/<target>..HEAD"
   ```

   Take the conventional-commit prefix of each (`feat(ENG-12): ...` is `feat`). If they all agree,
   that is the type. If they differ, the PR is the most significant one present: `feat` (or the
   repo's equivalent, such as `enhc`), then `fix`, `perf`, `refactor`, `docs`, `test`, `build`,
   `ci`, `chore`, `style`.

2. **The diff**, when the commits carry no usable prefix: only documentation files changed is
   `docs`; only tests is `test`; only CI or build configuration is `ci` or `build`; new behavior is
   `feat`; corrected behavior is `fix`; anything else is `chore`.

Use only types the repo accepts. Check its commit rules (`commitlint.config.*`, `AGENTS.md`,
`CONTRIBUTING.md`) and the recent history (`git log --oneline -20 origin/<target>`); a repo's own
list wins over the general one above.

`hotfix` is never inferred from commits: use it only when the user asks for it, or the branch is
named `hotfix/...`. Its title still takes the repo's fix type.

The type drives two things: the title prefix in step 8 and, when the repo has no template of its
own, which bundled template is used in step 5. State the type you settled on, and whether it was
given or inferred, in the step 9 preview.

### 4. Push the branch

The user has opted into automatic pushing, so just do it — no need to ask each time:

```bash
git push -u origin HEAD
```

If the push is rejected because the remote has moved on, stop and report it. Do not reach for
`--force` or `--force-with-lease` on your own initiative; rewriting a shared branch is the user's
call, not yours.

### 5. Find the template

The repo's own template always comes first:

```bash
git ls-files | grep -iE '(pull_request|PULL_REQUEST)'
```

This usually returns more than one hit, so prefer in this order:

1. A file literally named `PULL_REQUEST.md` (repo root, then anywhere else)
2. `PULL_REQUEST_TEMPLATE.md` at the repo root, in `.github/` or in `docs/`
3. A `.github/PULL_REQUEST_TEMPLATE/` directory of variants. Pick the one that matches the change
   type from step 3 (`bugfix.md` for `fix`, `feature.md` for `feat`); ask only if none matches

If the top of that order is unambiguous, use it and say which file you used. If it's genuinely a
toss-up, show the list and ask.

**If the repo has no template**, use one bundled with this skill, in the `templates/` folder next
to this file, chosen by change type:

| Change type                                                                                    | Bundled template                    |
| ---------------------------------------------------------------------------------------------- | ----------------------------------- |
| `feat`, and repo equivalents such as `enhc`                                                    | `templates/pr-template-feature.md`  |
| `fix`                                                                                          | `templates/pr-template-bugfix.md`   |
| `hotfix`                                                                                       | `templates/pr-template-hotfix.md`   |
| everything else: `docs`, `chore`, `perf`, `refactor`, `test`, `ci`, `build`, `style`, `revert` | `templates/pr-template-standard.md` |

Say in the preview that the repo had no template and which bundled one was used.

Read the chosen template verbatim. Its structure is the deliverable — reviewers and sometimes CI
checks depend on those exact headings.

### 6. Read the actual change

Don't summarize from commit messages alone; they're often stale or terse. Look at the diff:

```bash
git diff --stat "origin/<target>...HEAD"
git diff "origin/<target>...HEAD"
git log --format='%s%n%n%b' "origin/<target>..HEAD"
```

Note the three-dot form — it diffs against the merge base, so you see what this branch changed
rather than everything that landed on the target since you branched off.

For a large diff, read the stat first, then the files that carry the real change (source over
lockfiles, generated code, or vendored directories).

### 7. Fill the template

Keep every heading, in order, exactly as written. Then:

- **Delete HTML comments** (`<!-- describe your change -->`). They're instructions to the author,
  and leaving them in makes the PR look unfinished.
- **Checkboxes: only tick what the diff proves.** If the box says "I added tests" and the diff
  contains new test files, tick it. If it says "I updated the changelog" and there's no changelog
  change, leave it unticked — an inaccurate checklist is worse than an empty one, because reviewers
  stop trusting it. Where a box needs human knowledge you don't have ("I tested this manually",
  "Design has signed off"), leave it unticked and flag it to the user in step 9 so they can decide.
- **"Type of change" lists:** tick or keep only the entry that matches the type from step 3.
- **Write the changes in point form.** The description / summary section and any "changes" section
  are a bullet list: one change per point, one short line each, the most important first. No
  paragraphs. A reviewer should be able to scan what changed without reading prose.
- **Sections you genuinely can't fill** (ticket numbers, rollout plans, screenshots): put a short
  placeholder like `TODO: link ticket` rather than fabricating a plausible-looking value. Invented
  ticket IDs are actively harmful.
- Fill the substantive sections in **normal, clear English** — testing notes, migration steps, risk,
  breaking changes, reviewer instructions. These are the parts people rely on to do their job.

### 8. Keep the title and summary terse — and only those

This applies to exactly two pieces of text:

1. The PR **title**
2. The **summary / description** section — the part near the top that says what this change is.
   Match it by heading (`## Summary`, `## Description`, `## What`, `### Overview`, or whatever this
   repo calls it; in the bundled templates it is `## Description`, `## Feature Description`,
   `## Bug Description` or `## Hotfix Summary`). Keep it in point form (step 7): each bullet is
   tightened on its own, never merged back into a paragraph.

Everything else in the template stays in normal English.

How to write those two:

- Start with what changed. Add the reason only when it is not obvious.
- No lead-ins ("This PR", "In this change we"), no hedging, no filler words (just, really,
  basically, actually, simply).
- Short plain words: "fix", not "implement a solution for". Common acronyms are fine; do not invent
  abbreviations. No arrows, no emoji, no upper-case emphasis.
- Articles may go when the line still reads in one pass. Never drop not, never, no, only or except.
  Keep numbers and units exact.
- One change per bullet, active voice, one name per thing.
- Code, paths, API names, flags, ticket ids and error text stay exactly as written.
- If a line could be read two ways, write it as a full sentence. Breaking changes, migrations and
  rollback steps are always full sentences.
- Terse is not broken grammar or a put-on voice. If the terse form is not shorter than plain
  English, use plain English.

Not: "This PR introduces a new mechanism that allows the client to refresh its token."
Yes: "Client refreshes token 5 minutes before expiry."

The title starts with the change type from step 3, in the form the repo uses — conventional
commits (`feat(auth): ...`, `fix(ABC-123): ...`), a ticket prefix (`[ABC-4821] ...`) — and only the
descriptive part after that prefix is tightened. When the repo requires a ticket key as the scope
and none is known from the branch name or commits, ask for it rather than inventing one. Check with
`git log --oneline -20 origin/<target>` to see the house style. Automation frequently parses those
prefixes, so they must stay intact.

### 9. Show it, then wait

Print the full thing to the user before touching `gh pr create`:

- Base branch → head branch, and whether the base was given or defaulted to `main`
- Change type, and whether it was given or inferred
- Which template was used: the repo's file, or the bundled one
- Title
- The complete body as it will appear
- Any checkbox or section you left for them, called out explicitly

Then stop and wait for approval. If they ask for changes, revise and show it again. This gate exists
because a PR is public and notifies people the moment it opens; getting it right beforehand is much
cheaper than an edit-after-the-fact.

### 10. Create it

Write the body to a temp file so nothing gets mangled by shell quoting — multi-line bodies with
backticks and `#` characters do not survive `--body "..."`.

```bash
gh pr create \
  --base "<target>" \
  --head "$(git branch --show-current)" \
  --title "<title>" \
  --body-file /tmp/pr-body.md
```

Add `--draft` if the user asks for a draft. Report the returned URL — that's the thing they want.

If `gh` isn't installed or isn't authenticated, don't discard the work: tell them, and leave the
body at `/tmp/pr-body.md` so they can paste it into the web UI or run the command themselves after
`gh auth login`.
