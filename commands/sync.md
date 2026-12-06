---
description: Pull with rebase and push, keeping the branch in sync with its remote
allowed-tools: Bash(git status:*), Bash(git stash:*), Bash(git pull:*), Bash(git push:*), Bash(git fetch:*), Bash(git branch:*), Bash(git rev-parse:*), Bash(git log:*), Bash(git rebase:*), Bash(git diff:*), Bash(git add:*)
---
## Context
- Branch: !`git branch --show-current`
- Status: !`git status -sb`

## Task
Sync the current branch with its upstream:

1. If the working tree is dirty, `git stash push -u -m "quickgit-sync"` first.
2. `git fetch --prune`, then `git pull --rebase`.
3. On a rebase conflict: resolve it if obvious, `git add` and `git rebase --continue`; otherwise `git rebase --abort`, restore the stash, and explain what conflicts.
4. Push if the branch is ahead of its upstream (set upstream with `-u origin <branch>` if missing).
5. `git stash pop` if you stashed. If the pop conflicts, tell me and leave the stash in place.
6. Reply in one or two lines: pulled N, pushed M, anything left to handle.
