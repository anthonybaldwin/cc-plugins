# statusline-dashboard

A **mod** (a plugin of function hooks, Claude Code 2.1.299+) that draws an opinionated dashboard
in the band above the prompt: one collapsible row per section. 2.x replaced the 1.x Bun
`statusLine` scripts (and absorbed the old context-bar mod as the Model row's open view) because a
mod needs no settings.json edit — uninstall leaves nothing behind but the user's config file.
Load the `plugin-authoring` skill before editing it: the API is the build's `claude-code.d.ts`,
and the static validator has rules of its own — helpers that take `$` must be top-level function
declarations (they may live in imported files), `$` is always spelled `$.noun.method(...)`,
`$.env.get` takes string literals, `atom()` refs need literal `plugin`/`key`, and every `$.state`
key must be declared in `types/index.d.ts`.

## Files

- `hooks/register.tsx` — event wiring, the `/dash` command, and the `AbovePrompt` render hook.
  Data flows one way: event hooks collect into `$.state`; the render hook only reads (a write
  redraws exactly the band). Slow work (git, config scans, the usage API) runs from
  `$.clock.after(0, …)` timers, never on an event's dispatch, so it can't delay a prompt.
  Observing hooks on gating events (`tool.call`, `prompt.submit`, `classic.SessionStart`) carry
  `.catch(($, e, next) => next(e))`. `recordTool`/`editLines` are pure and exported for tests.
- `hooks/collect.ts` — every engine/fs/git/network read: usage, the context breakdown (instruction
  files, agents, skills, MCP servers come from it — engine truth, not file guesses), git + `gh pr
  view` (5-min TTL per branch), host/fleet, config counts (disk + `$.settings.read({ source })`,
  trust-gated), the OAuth usage API via `$.session.authorize()` (the credential never reaches the
  mod), and the 1.x legacy cleanup. Each collector swallows its own failures.
- `hooks/sections.ts` — pure row builders (state in, `Section[]` out), user-config parsing, Nerd
  Font glyph table, and the Config drill-downs (`DRILLS`, `drillEntries`/`drillLines`/`drillText`). Widget ids (`on("row.widget")`) must stay in sync with the README table and
  the configure skill's id list.
- `hooks/layout.ts` — pure layout: `Run`/`Item`/`Section`, `packSection` (the status line's
  packer, carried over), `plan` (height budget), `windowDetail` (the scrolling detail window), `contextDetail`/`stack` (the breakdown bar),
  `stripLabels`, formatting. Tests check its arithmetic directly.
- `types/index.d.ts` — the `$.state` contract.
- `tests/dashboard.test.tsx` — `claude plugin test plugins/statusline-dashboard`.
- `skills/configure/SKILL.md` — edits the user config, `~/.claude/statusline-dashboard.json`
  (`CLAUDE_STATUSLINE_CONFIG` overrides the path); outside the plugin so updates and uninstalls
  never touch it.

## Layout invariants

- **Lines never exceed `bodyColumns - 1`.** `packSection` measures with `cells` (Nerd Font PUA
  glyphs count as 2, since fonts draw them 1 or 2 wide and the layout engine counts 1) and
  degrades per item: widest alt → narrowest → wrap → truncate with `…`. The overflow strip is
  fitted too (`stripLabels`). A hard-wrapped row desyncs the repaint.
- **Height stays within budget**: fullscreen → `props.maxRows`; main screen → a third of the
  viewport rows (`maxRows` there is the whole terminal); config `maxRows` can only lower it. `plan`
  gives every section with data one line; over budget, sections leave to a one-line overflow strip
  of toggles in `DROP_ORDER`; the oldest open row folds before the newest; other rows yield seats
  to the newest open row before it is cut. The band's tree never scrolls; nothing is unreachable.
- **Detail scrolls inside its row.** Builders hand over a row's whole detail (`Section.detail`,
  plus `detailAt`: where the window stands unscrolled, `'end'` for a history); `windowDetail`
  cuts it to `listRows` lines and, when there is more, adds the controls line (`page:<row>:±1`
  buttons). Offsets live per row in the `scroll` atom, only while they differ from `detailAt`.
  The `ui.scroll` hook (wheel, scroll keys) moves the newest open row that has more than fits.
  Scroll only what the state already holds; don't log more history to have more to scroll.
- **Config drill-downs.** A Config item with entries behind its count is a Button (`Run.press`,
  `drill:<id>`); pressing it draws that item's list as the row's detail. The list
  is the row's detail like any other (`drillDetail`), so it scrolls the same way, its title
  carrying the controls. Entries (`Entry`: name, scope, tokens, note) are collected with the
  counts into `Counts.lists`; counts are tallied from those lists, so the two can't disagree.
  **Adding an item** = an entry list in `collectCounts`, a `DRILLS` entry, its `Counts` field, the
  README's item table and the configure skill. Exts. was a row until 2.1 and is the `exts` item
  now; its `exts.*` hide ids and a bare `exts` still work.
- **Model row controls.** The name, the effort and the lamp are Buttons. `open:model` and
  `open:effort` run `/model` and `/effort` (`$.command.run`), opening Claude Code's own pickers:
  no API lists the versioned models `/model` offers (the `/config` `model` row's options are only
  the aliases) or the levels a model takes, so don't draw lists of them — both were tried and
  taken out. `toggle:thinking` flips the `/config` row `thinking` with `$.config.set` (state in the
  `controls` atom); that row is locked on models that can't turn thinking off (Fable), so the lamp
  stays a button and a locked press says why. The lamp follows the row, not the setting: an
  observing `config.set` hook on `thinking` hears a change made in `/config` itself as it is
  written, and `refreshBreakdown` (after every turn) reads the row first, so it can't put the
  setting's older answer back. A session-only switch (meta+t, `chat:thinkingToggle`) writes no
  setting and raises no event, so the row is also re-read every 2 s (`CONTROLS_MS`), writing only
  on a change. A change the engine refuses is never swallowed:
  `say()` shows it as a line above the band's first row for a few seconds (the `notice` atom, one
  line of the budget), not as a toast, which lands in the far corner of the screen.
- **The effort shown.** `Model.effortNow` is the engine's own word only: `turn.step`'s `e.effort`,
  or the level `/effort`'s answer names (`effortSaid`). That answer is read from the row it
  leaves in the conversation (`session.append`, doors `command`/`notice`), which arrives however
  the command was run; the command's own result does not carry it for the picker, and polling the
  saved setting was tried and did not work. `Model.effortSaved` is the level a session starts at
  (env, else the `effortLevel` setting), drawn dim, only while `effortNow` is unknown. Never
  write a setting into `effortNow`: the two part after an in-session `/effort`, and the row then
  contradicts the picker (it happened).
- **Other clickables.** The last commit's short id is a `Run.href` to its page on the host
  (`commitUrl`: GitHub, GitLab, Bitbucket), only when `git branch -r --contains HEAD` finds a
  remote branch holding it — unpushed, the page is a 404. The Info. row's folder is a Button
  (`reveal:cwd`) that runs the platform's opener (`open` / `explorer` / `xdg-open`) with the path
  as one argv entry.
- **Adding a row** = a builder in `sections.ts`, an id in `ROW_IDS` and `DROP_ORDER`, the README
  row list and table, and the configure skill.
- Glyphs only on the `terminal` surface (desktop has no Nerd Font); semantic colors are theme
  keys (`success`/`warning`/`error`), decorative hues `c256(n)` → hex. Before adding a hue, grep
  `c256(` to confirm it's unused.

## Pace balance

Each Limits gauge appends a signed pace balance vs the even-consumption budget line
(`(elapsed/window)·100`, window start = `resetsAt` − window length): `+N%` = quota in hand
(green), `-N%` = burning ahead (yellow), dim within ±2%. Kept to a few chars on purpose — the user
wants it terse; don't expand it into words or give it a dedicated row.

## Style

Comments explain *why* (engine quirks, font quirks, API gotchas); preserve and imitate that
register. Verify with `claude plugin validate --strict plugins/statusline-dashboard` and
`claude plugin test plugins/statusline-dashboard`; a real look in a terminal is still needed for
anything visual (the test kit checks the tree, not the paint).
