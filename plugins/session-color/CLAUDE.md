# session-color

Status-driven terminal background tint. `hooks/hooks.json` maps eleven events to one of six state
words (`working` / `needs` / `done` / `failed` / `idle` / `reset`). `failed` (orange) is `StopFailure`: the turn
ended on an API error. `idle` (blue: done, gone cold) comes from
`Notification` matched to `idle_prompt`, and the dispatcher lets it through only when the lead's
remembered state is `done` or `seen`. On macOS a done pane gets a detached watcher
(`watch_seen` in `macos/session-color.sh`) that resets it to the default background, memo `seen`,
once the user is at it (pane focused in the frontmost window, input in the last 10 s, two checks running —
the same test as notifications' `PaneWatch`; keep the two in step); it lives only while the memo says `done` or `idle` (pid in `<memo>.watch`).
Per terminal it needs `own_pane` and `focused_pane` (Herdr, iTerm2, Terminal.app, WezTerm, Ghostty — the
table in the README; not tmux); the focused-pane answer is shared between watchers through a 2 s file. The dispatcher shows the LEAD's state: events
carrying `agent_id` (sub-agents, in-process teammates) paint only `needs`, and their next `working`
restores the lead's last state (remembered per session in `$TMPDIR/session-color-<session_id>`).
The macOS/Linux tty walk stops at the nearest `claude` process (no tty there → paint nothing), so a
background session never tints the pane of the session that launched it — keep it in sync with the tables in the README and
the `MAPPING` comment in `windows/src/main.rs`. `Notification`'s other types are deliberately unwired (they only
repaint states the specific events already cover). Implementations: `macos/session-color.sh`
(OSC 11 to the pane's pty, found by walking the process tree to `claude`), `linux/session-color.sh`
(same, but tmux-native `select-pane -P bg=` when inside tmux), `windows/` (Rust: `AttachConsole`
to Claude's ConPTY, write to `CONOUT$`). The Windows exe is built by `windows/setup.ps1` into the
data dir; the dispatcher no-ops until then. The binaries' own `install`/`uninstall` subcommands
(which edit settings.json) are legacy for non-plugin use and are not called by the plugin.
