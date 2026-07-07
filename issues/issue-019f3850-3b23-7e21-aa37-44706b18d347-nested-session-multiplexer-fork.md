# Explore a multiplexer fork with first-class nested sessions

## Context

Started as a feature request for tmprocs: a "session browser" mode
(`tmprocs session-manager`) where the current window lists tmux sessions
and, as you scroll, the right pane shows the full content of the
highlighted session — for personal use as a session manager, not a
multiuser tool.

The design didn't survive contact with tmux's actual pane/window model:

- A tmux pane can only ever render one window. A session can have
  multiple windows (or a split window), so `join-pane`/`link-window`
  can only pull over a single pane, not an entire session's layout.
- Moving/linking panes out of the source session risks tmux
  auto-killing that session if its last window gets moved away.
- The alternative — running `tmux attach -t <session>` as the pane's
  command to get a fully live nested client — was floated but rejected
  by the user: "I think that kills the whole concept." Reason given:
  it doesn't feel like true encapsulation, just a workaround.

This led to a broader realization: tmprocs' current architecture
(hiding its own background windows inside the user's current session,
per recent commits — hiding tmprocs windows from the tmux status line,
killing process groups on quit, fixing hangs in interactive wrapper
panes) feels fragile as a foundation. Patching the hide/show-pane model
further doesn't feel like the right direction.

The user's current thinking is more fundamental than a tmprocs feature:
a multiplexer (fork of tmux, or a from-scratch clone) with new
first-class concepts:

- **Nested sessions** — a session can contain another session, not
  just windows/panes.
- **Pane split into itself + a nested session** — splitting a pane
  can produce one side that *is* another session, not just a shell.
- **Ownership tracking** — the multiplexer needs to track which
  parent session "owns" a given nested session (for lifecycle/cleanup
  purposes, presumably — not yet detailed).

When asked whether this meant patching tmux's C source or building an
orchestration layer on stock tmux, the user chose neither middle
ground: fork tmux's C source, or build a clone from scratch with these
concepts built in from the ground up.

Zellij (Rust, more modular pane/layout model, existing plugin system)
was floated as a possibly more tractable base to fork than tmux's
~40k-line C codebase. The user is hesitant to adopt a new daily-driver
multiplexer (tmux muscle memory), but that's a separate concern from
using Zellij's source as a fork base — the user would control
keybindings in their own fork. This distinction was raised but not
resolved.

## Relevant files (current tmprocs, for context on where this started)

- `src/ui.rs:29-62` — `draw_proc_list`, the existing ratatui `List`
  pattern that a session list would have mirrored.
- `src/app.rs:18-24,39-49` — `App` selection state (`selected: usize`,
  `move_up`/`move_down`) that a session browser would have reused.
- `src/tmux.rs:155-176` — `current_pane()`, the only existing
  session-aware tmux call (reads current session/window/pane only; no
  `list-sessions`, no cross-session pane operations).
- `src/tmux.rs:180-353` — `join_pane_right` / `swap_proc_pane` /
  `restart_shown_proc_pane`, the live pane-relocation mechanism
  (`join-pane`/`break-pane`) that generalizing to cross-session preview
  would have needed to extend.
- `src/main.rs:147-250` — `tui_loop`, central key-handling loop with a
  250ms swap-throttle (`nav_pending`) that any live-preview-on-scroll
  feature would need to respect.

## Next steps

Not yet started — the immediate open question, offered but not yet
answered/actioned by the user: a research pass comparing feasibility of
retrofitting "nested, owned sessions" into (a) tmux's C internals vs.
(b) Zellij's Rust/plugin internals, to decide which is a more tractable
fork base before any code gets written.

No code has been written for this yet in any repo.
