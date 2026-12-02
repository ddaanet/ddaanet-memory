---
name: agy-plugin-portability
description: "porting a Claude Code plugin to the agy (Antigravity) CLI 1.5.18: native root `plugin.json` loads; SessionStart has no source and does not fire on `/compact`; an `@[label]` file include in AGENTS.md inlines a file every turn and survives `/compact`; plugin `bin/` not on PATH; nothing drives `/clear` in-session"
metadata:
  type: reference
---

Verified 2026-12-01 against agy 1.5.18 (help, changelog, binary strings,
docs, live `agy -p` probes, which need the Bash sandbox off). Full evidence:
handoff `plans/reports/2026-12-01-agy-platform-findings.md`.

- **Plugins**: manifest `plugin.json` at the root or in
  `.antigravity-plugin/`; fixed component paths `skills/`, root
  `hooks.json`, `mcp_config.json`, `agents/`, `rules/AGENTS.md`, `bin/`.
  Installed to `~/.gemini/config/plugins/<name>/`; a folder in a workspace's
  `.agents/plugins/` loads with no install. An Agent Plugins tree (Vibe's)
  installs natively and passes `agy plugin validate`. `agy plugin install`
  converts a Claude tree badly: drops the mod silently, skips
  UserPromptSubmit and compact SessionStart, runs `startup|clear`
  unconditionally. `agy plugin uninstall --help` treats `--help` as a name.
- **Skills**: `plugin-name:skill`, hyphen kept; the body is read by absolute
  `SKILL.md` path, so scripts resolve beside it; no root env var, no printed
  base directory; plugin `bin/` not on PATH. A skill script ran python3 and
  wrote in the project root with no prompt.
- **Hooks**: SessionStart (no source field; did not fire on resume or
  `/compact`), Stop, Pre/PostToolUse, Pre/PostInvocation; no
  UserPromptSubmit/PreCompact. Output reaching the model is `injectSteps`
  (system or user messages), not Claude's `additionalContext`. A `/compact`
  injected as a user message arrives as text.
- **Context**: AGENTS.md, not CLAUDE.md. `@[label](path)` inlines the file
  into the system prompt every turn, survived `/compact`, and inlined a
  5.7 KB file whole; a missing file leaves the line as literal text, no error.
- **Driving**: `/clear`, `/compact [msg]`, `/rename` exist in the TUI only;
  `-p "/compact …"` on `--conversation` works headless; `-p` refuses
  `/clear` and `/rename`.
