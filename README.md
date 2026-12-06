# quickgit

Slash commands for everyday git:

| Command | Does |
| --- | --- |
| `/quickgit:commit [msg]` | Stage everything (or just what's staged) and commit with a generated message |
| `/quickgit:push [msg] [force]` | Commit pending work, then push (sets upstream, rebases if behind) |
| `/quickgit:sync` | Stash → pull --rebase → push → unstash |
| `/quickgit:pr [title] [draft] [base:x]` | Branch off main if needed, commit, push, open a GitHub PR |
| `/quickgit:undo` | Undo the last unpushed commit, keeping changes staged |

Safety: never stages secret-looking files, never skips hooks, force-pushes only with `force` and `--force-with-lease`, never to main/master.

## Install

At the prompt of a Claude Code terminal session:

```
/plugin install quickgit --marketplace EngineGames-Development/quickgit
```

Answer `y` to add the marketplace, then pick a scope.

From a shell:

```
claude plugin install quickgit --marketplace EngineGames-Development/quickgit
```

In the Claude desktop app: click **+** next to the prompt box → **Plugins** → **Add marketplace** with `EngineGames-Development/quickgit`, then **Add plugin**.
