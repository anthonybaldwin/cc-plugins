# cc-plugins

A Claude Code plugin marketplace (`.claude-plugin/marketplace.json`, name `cc-plugins`) with one
plugin per `plugins/<name>/` folder. Each plugin is self-contained — its own manifest, hooks,
skills, sources and README — and the root holds only the marketplace file, CI and docs.

## Repo-wide rules

- **Plugin names can't start with `claude-`** (reserved; `claude plugin validate` errors), and a
  marketplace can't be named `claude-code-plugins` or any other official name — hence
  `statusline-dashboard` / `cc-plugins`.
- **A plugin can't set `statusLine`, can't run a build, and its install path moves on every
  update** (`${CLAUDE_PLUGIN_ROOT}` is `~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/`).
  Anything that has to be built, or referenced from outside the plugin (a settings.json command,
  a registry entry, an .app bundle), goes in `${CLAUDE_PLUGIN_DATA}` (stable), produced by the
  plugin's `/<plugin>:setup` skill. Hooks themselves live in `hooks/hooks.json` and may reference
  `${CLAUDE_PLUGIN_ROOT}` freely — Claude Code substitutes it per version.
- **One `hooks.json` serves every OS.** Platform branching happens in a POSIX `sh` dispatcher
  under `hooks/` (Git Bash provides `sh` on Windows), which `exec`s the implementation so the
  process tree the implementations walk stays intact. Dispatchers always exit 0 when there is
  nothing to run.
- **Shipping to plugin users = bumping `version` in that plugin's `.claude-plugin/plugin.json`.**
  The manifest version IS the plugin version; a push without a bump never reaches installed
  copies. A checkout added as a local marketplace loads in place and ignores the version.
- After touching anything under `plugins/` or `.claude-plugin/`: `claude plugin validate --strict .`
  and `claude plugin validate --strict plugins/<name>` (validating the marketplace also validates
  every plugin's manifest, so a warning anywhere fails the strict root run). The per-plugin strict
  run always warns that `plugins/<name>/CLAUDE.md` "is not loaded as project context": expected —
  those are maintainer notes, not shipped context — and CI lets exactly that warning through.
  CI does the same, plus `sh -n` on the dispatchers, `cargo build` of the Windows crates and
  `swift build` of the macOS package.
- Commit when a change is done and verified; **do not push without being asked.**
- Subprocess hygiene everywhere: secrets never on a command line (the statusline passes its OAuth
  token to `curl` via `-K -`), `windowsHide: true` on every `spawn`/`spawnSync`.

Each plugin's own notes (architecture, invariants, gotchas) live in `plugins/<name>/CLAUDE.md`,
which loads when working under that folder.

## What doesn't belong here

Forks of other people's plugins (the official discord channel plugin was briefly a subtree and
was taken out again): install those from their own marketplace. This repo holds only plugins
written here.
