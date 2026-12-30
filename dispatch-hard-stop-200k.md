---
name: dispatch-hard-stop-200k
description: "writing a dispatch brief, or an agent running over budget: the context limit for a mid-task stop and handoff is 200k tokens, not 120k; the 150k in `drill:dispatch` is for reusing a returned agent"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 1bada362-3b3d-4638-852d-2f2339276d3c
  modified: 2026-12-30T11:39:16.326Z
---

A dispatch brief that sets a context limit for a hard task break (stop and hand
off mid-task) sets it at 200k tokens. 120k is too low.

**Why:** my human partner, on a brief carrying a 120k stop: "120k is too low for
hard task break, 200 is better." The first agent on that task had run to 311k
with no limit in its brief.

**How to apply:** write the 200k stop into the brief of any dispatch that could
run long, with what the handoff must contain: done, remaining, failing tests.
It is separate from the 150k in `drill:dispatch`, which decides whether an agent
that has already returned gets another slice or is replaced.

**The stop is advisory** (my human partner, 2026-12-30). A subagent is shown no
token count, and `~/.claude/bin/context-usage` run inside one reports the parent
session's size (CC 2.1.358), so an agent can run past the stop without knowing.
Do not rely on it to bound a dispatch; scope the task to fit.

Related: [[fix-execution-sonnet-cap]].
