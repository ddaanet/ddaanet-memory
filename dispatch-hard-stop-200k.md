---
name: dispatch-hard-stop-200k
description: "writing a dispatch brief, or an agent running over budget: the context limit for a mid-task stop and handoff is 200k tokens, not 120k; the 150k in `drill:dispatch` is for reusing a returned agent"
metadata:
  type: feedback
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

Related: [[fix-execution-sonnet-cap]].
