---
name: codex-companion-stale-broker
description: "Codex review fails `model_not_in_accessible_catalog` for a model the TUI reaches, after a plan upgrade or a Codex CLI update: the companion's broker (`app-server-broker.mjs`) still serves the old binary; kill it and rerun"
metadata:
  node_type: memory
  type: reference
  originSessionId: b17d1388-9122-4581-8553-1ebcb1a7068d
  modified: 2026-12-17T16:53:02.508Z
---

`codex-companion.mjs` routes through a long-lived `app-server-broker.mjs`
(one per Claude session, started at its first Codex call) whose child is
`codex app-server`. The broker keeps the binary and login it started with.

Symptom (seen 2026-12-17): `adversarial-review --model gpt-6.3-astra` fails
`The '<slug>' model is not supported when using Codex with a ChatGPT account`
(`model_not_in_accessible_catalog`) although `~/.codex/models_cache.json`
lists the slug and the user's TUI runs it. The cause was a broker started
before a plan upgrade and a CLI update (0.163.0 to 0.178.0); its child's
`/proc/<pid>/exe` read `/opt/codex/bin/codex (deleted)`.

- **Not an API limit.** The TUI and the plugin share one backend. The
  catalog file lists models the account may not use, so a listed slug proves
  nothing; the plan is in the `id_token` claim `chatgpt_plan_type` of
  `~/.codex/auth.json` (read that one claim, never print tokens).
- **Fix:** `pgrep -af app-server-broker`, find the broker started before the
  change (`ps -o lstart= -p <pid>`), check its child's exe, and kill the
  broker and that child, with the user's go-ahead (the plugin started them,
  not the agent). The next companion call respawns both on the current binary.
- A re-login alone did not help: the stale child holds the old session.

See [[codex-plugin-bugs]].
