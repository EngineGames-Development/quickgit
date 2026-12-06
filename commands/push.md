---
description: Commit any pending changes, then push the current branch
argument-hint: "[commit message] [force]"
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git add:*), Bash(git commit:*), Bash(git log:*), Bash(git branch:*), Bash(git rev-parse:*), Bash(git push:*), Bash(git remote:*), Bash(git fetch:*)
---
## Context
- Branch: !`git branch --show-current`
- Upstream: !`git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>&1`
- Remotes: !`git remote -v`
- Status: !`git status --short`
- Ahead/behind: !`git status -sb | head -1`

## Task
Arguments: `$ARGUMENTS`

1. If there are uncommitted changes, commit them first exactly as `/quickgit:commit` would (stage all except secret-looking files, message from the arguments or generated from the diff in the repo's style).
2. Push the current branch. If it has no upstream, use `git push -u origin <branch>`.
3. If the push is rejected because the remote is ahead, run `git pull --rebase`, resolve trivial conflicts if any (stop and ask me on non-trivial ones), then push again.
4. Only force-push if the arguments include `force`, and then only with `--force-with-lease`. Never force-push `main` or `master`.
5. If there is no remote at all, say so and stop.
6. Reply with: commits pushed, branch → remote, and the last commit subject.
