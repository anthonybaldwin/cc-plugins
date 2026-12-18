# agent-panel

A **mod** that draws the agent rows under the prompt for sub-agents and agent-team teammates, split
out of statusline-dashboard 1.x. 1.x was a Bun script behind the plugin's `subagentStatusLine`
setting; Claude Code 2.1.323 removed that setting, and 2.x draws through the `ui.render` hook on
`{ component: 'AgentRow' }` instead, returning `next(e)` with `props.body` set (a string, SGR
allowed). `hooks/row.ts` is the pure row builder (`renderRow`: `AgentInfo` in, string out, clamped
to `columns - 1` cells with `vlen`, Nerd Font PUA glyphs counting 2); `hooks/register.ts` wires it
and reads the `subagent.*` ids from statusline-dashboard's config file's `hide` list into `$.state`
at session start. Terminal surface only (glyphs); `isHidden` stays the engine's. Load the
`plugin-authoring` skill before editing it; same validator rules as statusline-dashboard. Tests:
`claude plugin test plugins/agent-panel`.
