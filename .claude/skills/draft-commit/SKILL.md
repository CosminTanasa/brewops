---
name: draft-commit
description: Draft Conventional Commits messages for the code changes in the working tree, and propose how to split unrelated changes into separate commits. Draft only; never stages or commits. Use whenever the user asks to write a commit message, draft a commit, says "what should I commit", "split these changes into commits", "commit message for this", or wants help describing their changes before committing, even if they don't say "draft".
---

# Draft Commit

Turn the current code changes into commit messages the user can review and approve. This skill drafts; it never commits on its own. Commits are hard to undo once pushed, and this project's working tree often mixes several unrelated changes, so the user stays in control of what goes into each commit.

## Hard rules

- Do not run `git add`, `git commit`, `git reset`, `git stash`, or anything else that changes the index, the working tree or history. Read-only git commands only (`git status`, `git diff`, `git log`).
- Commit only after the user has seen the draft and explicitly approves it. Approval of one commit does not cover the others.

## Steps

1. **Read the changes.** Run `git status --short` and `git diff --staged`. If nothing is staged, use `git diff` for tracked files and read untracked files that look like source, docs or tests. Do not rely on file names alone; read enough of the diff to know what each change does and why.
2. **Flag files that should not be committed.** List them in the proposal and leave them out of every group, with a one-line reason each. The user decides whether any of them goes in. Flag:
   - SQLite databases (`*.db`, including `brewops.db`, which holds real entries)
   - `.env` and credential-style files (keys, tokens, secrets)
   - `.claude/settings.local.json`
   - caches and virtual environments (`__pycache__/`, `.venv/`, `.pytest_cache/`)
3. **Decide one commit or several.** If the remaining changes serve one purpose, draft a single message. If they are unrelated (for example a feature plus an unrelated docs file plus a new skill), propose a split. Group by purpose, not by directory: a feature's code, its tests and its docs belong together.
4. **Draft each message** in the format below.
5. **Present the proposal** and wait for the user's answer.
6. **On approval**, and only then, stage exactly the files in that group and commit with the approved message. Do this one group at a time.

## Message format (Conventional Commits)

```
type: imperative summary

Optional body explaining why the change was made.

Co-Authored-By: <the attribution line from the session>
```

- **Types:** `feat`, `fix`, `docs`, `test`, `refactor`, `chore`.
- **Subject:** lowercase after the colon, imperative mood ("add", not "added"), no trailing period, about 72 characters or fewer.
- **Body:** only when the change needs it. Explain why, or a non-obvious decision, not what the diff already shows.
- **Trailer:** add the Co-Authored-By line given in the session's attribution instructions at commit time. Show it in the draft so the user sees the final text.
- Follow the project's recent history for tone, which is why the format is fixed here: mixed styles make `git log` harder to scan.

## Proposal layout

When splitting, present it like this:

```
Proposed commits (2):

1. feat: add date-range filter to the dashboard
   files: src/brewops/api/main.py, src/brewops/db/queries.py, ...
   <draft message with body if needed>

2. docs: add commit drafting skill
   files: .claude/skills/draft-commit/SKILL.md

Not included (flagged):
- brewops.db: local database with real entries
```

For a single-purpose change, skip the numbering and show one message plus its file list. End by asking which commits the user approves.
