---
description: Commit, push, and open (or show) a GitHub pull request
argument-hint: "[title or notes] [draft] [base:<branch>]"
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git add:*), Bash(git commit:*), Bash(git log:*), Bash(git branch:*), Bash(git switch:*), Bash(git checkout:*), Bash(git rev-parse:*), Bash(git push:*), Bash(git remote:*), Bash(git fetch:*), Bash(gh pr:*), Bash(gh repo view:*), Bash(gh auth status:*)
---
## Context
- Branch: !`git branch --show-current`
- Default branch: !`gh repo view --json defaultBranchRef -q .defaultBranchRef.name 2>&1`
- Status: !`git status --short`
- Existing PR for this branch: !`gh pr view --json url,state -q '.state + " " + .url' 2>&1`

## Task
Arguments: `$ARGUMENTS`

1. If `gh` is not installed or not authenticated, tell me to run `gh auth login` and stop.
2. If I'm on the default branch, create a new descriptive branch (`feat/…`, `fix/…`) from here and switch to it, carrying my changes along.
3. Commit pending changes the way `/quickgit:commit` does, then push with upstream (`-u origin <branch>`).
4. If a PR already exists for the branch, just print its URL (the push updated it).
5. Otherwise run `gh pr create` against the base from `base:<branch>` in the arguments, else the default branch. Title: from the arguments, or a clear summary of all commits since the base. Body: a short "## Summary" with bullets and a "## Test plan" checklist, built from `git log <base>..HEAD` and the diff. Add `--draft` if the arguments include `draft`.
6. Reply with the PR URL.
