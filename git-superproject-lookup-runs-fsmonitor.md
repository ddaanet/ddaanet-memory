---
name: git-superproject-lookup-runs-fsmonitor
description: "`git rev-parse --show-superproject-working-tree` executes the enclosing repository's `core.fsmonitor` command; a hook running git in a directory it did not choose passes `-c core.fsmonitor=false`"
metadata:
  type: reference
---

`git rev-parse --show-superproject-working-tree` reads like a pure lookup but
runs `git ls-files` in whatever repository encloses the current one, which
executes that repository's `core.fsmonitor` command (verified, git 2.47.3).

A hook or tool that runs git by itself, in a directory it did not choose, runs
`git -c core.fsmonitor=false ...`; the setting reaches the child process.
