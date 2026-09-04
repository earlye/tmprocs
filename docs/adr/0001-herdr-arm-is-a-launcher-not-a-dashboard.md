# The herdr arm is a launcher, not a dashboard

tmprocs on tmux is a resident TUI: it parks each proc in a hidden
background window and joins one pane at a time beside its list. herdr has
no hidden pane or tab concept — every pane lives in a tab that shows in
the sidebar — so rather than emulate the model, the herdr arm abandons it:
`tmprocs` creates one tab per proc in the current workspace, writes a
state file, and exits, leaving herdr's own sidebar as the process
selector. `tmprocs stop` is the teardown.

## Considered Options

- **A `trait Multiplexer` with tmux and herdr implementations.** Rejected:
  the interface would inherit tmux vocabulary (`session:window` targets,
  hidden windows, `remain-on-exit`) that herdr cannot honour, forcing the
  herdr side to fake primitives.
- **A herdr plugin** declaring `actions[]` and `events[]` hooks on
  `workspace.closed` / `tab.closed`. Rejected as unnecessary machinery for
  what turned out to be a launcher, at the cost of self-linking as a
  plugin on first run — knowingly leaving the stray hole below open.
- **Dropping the multiplexer for in-process PTYs**, as mprocs itself does.
  Rejected: real panes where interactive apps behave natively are the
  reason tmprocs exists (PR #5).

## Consequences

- `just run` changes from a blocking dashboard to launch-and-return, so
  every consuming repo needs a `just stop`. `~/c3`'s `_kill-strays`
  pgrep hack is retired by it.
- Nothing stays resident, so nothing reaps children when a tab or
  workspace is closed. The wrapper puts each child in its own process
  group, so killing the wrapper leaves the child running. `tmprocs stop`
  is the only cleanup path — accepted knowingly.
- The ratatui UI, selection state, swap throttle and join/break-pane
  machinery are dead code on the herdr path. The two arms share the
  config, the wrapper and the binary, and nothing else.
- Talking to herdr means the socket, not the CLI: `layout.apply` is the
  only method that execs a command as the pane's own process, and it is
  not exposed by `herdr layout` (no such CLI group). This pins tmprocs to
  herdr's protocol 20.
