# notifications

Native desktop notifications. Four events in `hooks/hooks.json` → `hooks/notifications.sh` →
the staged binary's subcommand (`on-submit`, `notify notification`, `notify stop`, `on-end`).
`Notification`/`Stop` are `async` (macOS blocks until the notification is clicked/dismissed);
`UserPromptSubmit` is `async` (Windows stays alive as the focus watcher, inside Windows
Terminal's process tree so UI Automation works). Sources: `windows/src/main.rs` (Rust, WinRT
toasts, `claude-focus://` / `claude-editor://` protocol handlers), `macos/Sources/main.swift`
(Swift, UserNotifications, needs the `.app` bundle `macos/setup.sh` assembles and ad-hoc signs).
User-owned files (config.json, icons/, webhook templates) live in `~/.claude/notifications/`
(`$CLAUDE_CONFIG_DIR/notifications/` when set), NOT the data dir — `claude plugin uninstall`
deletes `${CLAUDE_PLUGIN_DATA}`, which therefore holds only rebuildable artifacts (exe / .app,
build/). Both binaries look there first, then fall back to walking up from their own location
(checkout / pre-1.1 layouts); relative config paths resolve against wherever config.json was
found. Setup scripts seed that dir and migrate anything else they find in the data dir into it.
Setup scripts never touch `settings.json`; the Windows one owns the registry (protocol handlers
HKCU, AUMID HKLM with UAC). No hook runs at plugin uninstall, so `--uninstall` must remove
everything setup created outside `~/.claude/notifications/` (registry, LaunchServices, ~/Library
state) and leave that dir alone; docs tell users to run it before `/plugin uninstall`.
Linux is not implemented (plan: relay to the macOS/Windows notifier over SSH/WSL).
