---
name: codex-plugin-portability
description: "porting a Claude Code plugin to Codex CLI 0.163.0: a root Agent Plugins plugin.json wins detection and drops all plugin hooks; .agents/plugins/marketplace.json is read before .claude-plugin/marketplace.json; skills are `plugin-name:skill` with the hyphen kept; plugin bin/ not on PATH; every non-managed hook needs /hooks approval"
metadata:
  type: reference
---

Verified 2026-12-01 against codex `rust-v0.163.0` source and isolated live
probes (`CODEX_HOME` under `$TMPDIR`). Full evidence:
handoff `plans/reports/2026-12-01-codex-platform-findings.md`.

- **Manifest detection**: root `plugin.json` first; any `$schema` under
  `https://agent-plugins.org/schemas/` makes it an Agent Plugins plugin, and
  then `.codex-plugin/`/`.claude-plugin/` are overlays at most
  (`utils/plugins/src/plugin_namespace.rs:43-77`). **An Agent Plugins plugin
  loads no hooks at all** (`core-plugins/src/loader.rs:966-976`), silently.
  Hooks ship only from a `.codex-plugin`/`.claude-plugin` plugin, default
  `hooks/hooks.json`; a Claude `hooks.json` with a `"modules"` key fails to
  load as a whole.
- **Marketplace**: first found of `.agents/plugins/marketplace.json`,
  `.agents/plugins/api_marketplace.json`, `.claude-plugin/marketplace.json`,
  `.cursor-plugin/marketplace.json` (`core-plugins/src/marketplace.rs:20-24`);
  sources `local`, `url`, `git-subdir`, `npm`. Install:
  `codex plugin marketplace add <path|owner/repo|url>`, then
  `codex plugin add P@M`; cached at
  `$CODEX_HOME/plugins/cache/<mkt>/<plugin>/<version>/`.
- **Hooks**: SessionStart (source `startup|resume|clear|compact|fork`, fires
  at the next turn's start), UserPromptSubmit, Stop, Pre/PostCompact,
  Pre/PostToolUse, SessionEnd. `hookSpecificOutput.additionalContext` reaches
  the model, capped at 2500 tokens by default. Shell is `Bash`, edits
  `apply_patch`. Plugin hooks get `PLUGIN_ROOT`/`CLAUDE_PLUGIN_ROOT`;
  user (`$CODEX_HOME/hooks.json`) and project (`.codex/hooks.json`, needs
  trust) hooks get none. Every non-managed hook stays inactive until approved
  in `/hooks`, again after an edit.
- **Skills**: `plugin-name:skill` (hyphen kept; Vibe turns it to `_`),
  invoked `$name` or by description; the model sees the skill root path;
  plugin `bin/` is not on PATH. gitlore 0.15.0's skills surface, but its
  bare `gitlore-*` helpers do not resolve.
- **Driving**: no in-process mod. The app-server (`thread/compact/start`,
  `thread/name/set`, `thread/queue/add`, CLI `codex queue`) worked over
  `app-server --stdio`. A running TUI on the shared daemon reflects them
  (live, 0.163.0): a Stop hook's `codex queue --thread <session_id>` runs as
  the next turn, and a second client's rename or compact through `codex
  app-server proxy` (WebSocket framing) shows.
  `/clear` cannot be driven from outside.
- **Context**: AGENTS.md spliced verbatim, no `@` import, skipped in an
  untrusted project; CLAUDE.md not read.
