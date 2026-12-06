---
description: Undo the last local commit, keeping its changes staged
allowed-tools: Bash(git log:*), Bash(git status:*), Bash(git reset:*), Bash(git rev-parse:*), Bash(git branch:*)
---
## Context
- Last commit: !`git log -1 --oneline`
- Pushed already?: !`git branch -r --contains HEAD 2>&1`

## Task
Undo the last commit with `git reset --soft HEAD~1` so the changes stay staged.
If the commit is already on a remote branch (the list above is non-empty), do NOT reset: explain that it is pushed and offer `git revert HEAD` instead, and wait for my answer.
Reply with what was undone.
