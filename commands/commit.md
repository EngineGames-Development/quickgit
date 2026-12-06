---
description: Stage changes and commit with a generated message
argument-hint: "[message or hint] [--all]"
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git add:*), Bash(git commit:*), Bash(git log:*), Bash(git branch:*), Bash(git rev-parse:*)
---
## Context
- Branch: !`git branch --show-current`
- Status: !`git status --short`
- Staged diff stat: !`git diff --cached --stat`
- Unstaged diff stat: !`git diff --stat`
- Recent commits (match their style): !`git log --oneline -8`

## Task
Create ONE git commit. Arguments: `$ARGUMENTS`

1. If nothing is staged, stage all changed and untracked files (`git add -A`). If something is already staged and `--all` was not given, commit only what is staged.
2. Never stage files that look like secrets (`.env*`, `*.pem`, `*.key`, `credentials*`, `id_rsa*`, `.claude/settings.local.json`). If any are present, leave them out and tell me.
3. Read the actual diff (`git diff --cached`) and write the message:
   - If the arguments contain a message, use it as-is (or as a strong hint if it is a short phrase).
   - Otherwise follow the style of recent commits; default to Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:` …), imperative subject ≤ 72 chars, short body only when the change needs explaining.
4. Commit. If a pre-commit hook fails, fix the issue and make a NEW commit attempt — never use `--no-verify` or `--amend` unless I ask.
5. Reply with one line: short hash + subject. Do not push.
