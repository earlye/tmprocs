# Support herdr alongside tmux

## Context

Request: tmprocs should support [herdr](https://herdr.dev) in addition
to tmux.

Today tmprocs is hard-wired to tmux. Every window/pane operation is a
`Command::new("tmux")` shell-out in `src/tmux.rs`, and the entry point
refuses to start outside tmux: `current_pane()` reads `$TMUX_PANE` and
bails with "not running inside tmux" if it is unset.

Immediate motivation: the user's shell runs inside herdr, not tmux —
`TMUX`/`TMUX_PANE` are empty and the environment instead carries
`HERDR_ENV=1`, `HERDR_PANE_ID=w1:p2`, `HERDR_TAB_ID=w1:t2`,
`HERDR_WORKSPACE_ID=w1`, `HERDR_SOCKET_PATH=~/.config/herdr/herdr.sock`,
`HERDR_BIN_PATH=~/.local/bin/herdr`. In that environment tmprocs cannot
run at all.

This also connects to `issue-019f3850-...-nested-session-multiplexer-fork.md`,
which concluded that tmprocs' "hidden windows inside the user's own
session" model on tmux is a fragile foundation. herdr is an
already-built alternative substrate, so backend support is a cheaper
path than forking a multiplexer. The design below abandons the
hidden-window model entirely on the herdr side rather than porting it.

## Design summary

On herdr, `tmprocs` is a **launcher, not a dashboard**. It creates one
herdr tab per proc in the current workspace, records what it started,
and exits — herdr's own sidebar is the process selector. `tmprocs stop`
tears it all down. None of the ratatui UI, the selection state, the
250ms swap throttle or the join/break-pane machinery is used on that
path.

```
$ just run                          $ just stop
  → tab 'hub'        w1:p9            killed 41822 41823 41824
  → tab 'projectors' w1:p10           closed 3 tabs
  → tab 'watchdog'   w1:p11
  wrote state.json                  sidebar
$                <- prompt returns   ├ c3   <- your shell
                                     ├ hub
                                     ├ projectors
                                     └ watchdog
```

## Decisions

### 1. An env-dispatched arm inside the existing binary

`tmprocs` stays **one executable with one CLI surface**. `main` gains an
arm: if `HERDR_ENV == 1`, run the herdr path; otherwise run today's tmux
path.

Rejected: a `trait Multiplexer` with two implementations — the trait
would inherit tmux vocabulary (`session:window` targets, hidden windows)
that herdr cannot honour, forcing the herdr side to fake primitives.
Also rejected: dropping the multiplexer for in-process PTYs, which would
give up the reason tmprocs exists — real panes where interactive apps
behave natively (PR #5).

**Hard constraint driving this:** external callers invoke bare `tmprocs`
as an executable from justfile recipes with a config file in cwd —
`~/c3/justfile:222-223` (`run: _kill-strays build dpcp-allocate` →
`tmprocs`) and `~/event-sorcerer/justfile:1-5` (`cd dev-cluster &&
tmprocs`). No arguments, no environment setup. The herdr arm must be
reached by env detection alone.

*Note:* this was originally conceived as a herdr plugin; decision 3
removed the plugin, but the env dispatch in `main` stands.

### 2. Lifecycle on herdr: spawn and exit, with `tmprocs stop`

On herdr, `tmprocs` creates one tab per proc in the current workspace,
records what it started, and **exits**. A new `tmprocs stop` subcommand
tears everything down.

Consequences:

- `just run` changes from "blocking dashboard, `q` to quit and stop all"
  to "launch and return". Consuming repos need a `just stop` recipe;
  neither has one today. `~/c3/justfile:178-190` has `_kill-strays`,
  which `pgrep -f`s a hardcoded pipe-list of binary names and matches on
  `lsof` cwd — a real teardown path retires that hack.
- Nothing of tmprocs stays resident, so nothing reaps children when a
  tab or workspace is closed. See the accepted trade-off in decision 3.

### 3. No herdr plugin — plain socket calls

The herdr arm registers nothing with herdr: no manifest, no
`herdr plugin link`, no plugin panes, no actions, no event hooks.

Rejected: a manifest declaring `actions[]` (`tmprocs: start` /
`tmprocs: stop` in workspace context) and `events[]` hooks on
`workspace.closed` / `tab.closed` to reap children automatically. That
would have closed the stray hole below, at the cost of tmprocs
self-linking as a plugin on first run.

**Accepted trade-off — strays.** Closing a tab, closing the workspace,
or quitting herdr leaves the child processes running. This is not
theoretical: `run_wrapper`'s `pre_exec` calls `setpgid(0, 0)` so the
child gets its own process group, and `kill_child_in_wrapper`
(`src/tmux.rs:136-152`) kills the *negative* pgid. Killing the wrapper —
which is what closing a herdr tab does — does not kill the child's
group. `tmprocs stop` is the only cleanup path on the herdr arm.

### 4. State: tab/pane IDs on disk, pids resolved live from herdr

The state file records the herdr workspace, and per proc its name, tab
ID and pane ID. **It never records pids.** At stop time,
`pane.process_info` returns the current `foreground_process_group_id`
for each pane, so `tmprocs stop` only ever signals a process group herdr
has just confirmed is running inside a pane tmprocs owns.

```
~/.local/state/tmprocs/-home-ec2-user-c3/
  state.json
  hub.status         "running:41822"
  projectors.status  "running:41823"
  watchdog.status    "dead:101"
```

```json
{ "workspace": "w1",
  "procs": [
    {"name": "hub",  "tab": "w1:t7", "pane": "w1:p9"},
    {"name": "proj", "tab": "w1:t8", "pane": "w1:p10"}
  ] }
```

- Pane gone → skip, nothing to kill. After a reboot every pane is gone,
  so `tmprocs stop` is a safe no-op.
- No PID-reuse hazard: a recorded pid could, post-reboot, belong to an
  unrelated process, and `kill -TERM -<pgid>` would hit a stranger.
- `~/.local/state/tmprocs/<cwd-slug>/` (honouring `XDG_STATE_HOME`)
  mirrors herdr's own `~/.local/state/herdr`, and keeps consuming repos
  free of `.gitignore` entries.

**This composes with the wrapper.** The wrapper `tcsetpgrp`s the child
into the terminal foreground group, then reclaims foreground itself when
the child exits (`src/main.rs:266-280`, `312-318`). So
`foreground_process_group_id` names the *child's* group while it runs and
the *wrapper's* group once it has died — both the right thing to kill and
a free liveness signal.

Rejected: tagging panes with `pane.report_metadata` tokens and no file at
all (the CLI calls this "display-only" metadata and `ttl_ms` caps at 24h;
durability across a herdr server restart is unverified), and writing pids
to a file in either the project dir or XDG state.

### 5. Transport: the socket, not the CLI

Connect to `$HERDR_SOCKET_PATH`, write one JSON line per request, read
one back. Verified working:

```
→ {"id":"probe-1","method":"ping","params":{}}
← {"id":"probe-1","result":{"type":"pong","version":"0.8.2",
   "protocol":20,"capabilities":{...}}}
```

**The deciding factor:** `layout.apply` is the only method that execs a
command as the pane's own process, and it is **socket-only** — `herdr
layout` is not a CLI group, and neither `tab.create` nor `pane.split`
accepts a `command`. Via the CLI, spawning would mean `herdr tab create`
followed by `herdr pane run <pane> "<cmd>"`, which types the command into
the pane's interactive shell: rc files run first, quoting passes through
a shell twice, the text echoes as typed input, and there is a
wait-for-prompt race.

Costs: adds `serde_json` (serde is already a dependency) and ~50 lines of
client; pins tmprocs to protocol 20. The `ping` response reports both
`version` and `protocol`, so a version check is cheap.

### 6. Procs still run through `tmprocs wrap`

`layout.apply` execs `tmprocs wrap <status> <cmd>` as the pane's process,
exactly as tmux does today. A crashed proc leaves the tab alive showing
`[process exited: code N]` with `s` to restart, instead of the tab
vanishing and taking the error output with it.

Status files move from `/tmp/tmprocs__tp{pid}_{name}` to
`~/.local/state/tmprocs/<cwd-slug>/<name>.status` — keyed by cwd, not by
tmprocs' pid, which matters now that tmprocs exits.

### 7. Re-running reconciles

A second `tmprocs` in the same cwd converges rather than refusing or
restarting: live procs are left alone, missing or dead ones are started,
entries whose panes are gone are pruned. `just run` becomes idempotent
and pairs with `tmprocs stop` as the only teardown.

Rejected: stop-then-start (touching one proc bounces all of them) and
refusing with a non-zero exit (awkward when herdr restarted and only some
panes survived).

### 8. Reconcile liveness: the child must be running

"Alive" means the *child* is running, checked via
`foreground_process_group_id` (the child's pgid while running, the
wrapper's own once it has died) and corroborated by the `.status` file.

- Pane alive, child running → leave it.
- Pane alive, child dead → revive with `pane.send_text "s"`, the restart
  path the wrapper already implements. Same pane, same tab, scrollback
  preserved, crash output still visible above it.
- Pane gone → fresh `layout.apply`.

Rejected: treating pane existence alone as liveness, which would make a
proc that crashed on startup read as "running" forever.

### 9. Scope: tmprocs only, hand-offs for the callers

This issue is tmprocs-only. The justfile changes land as tracked hand-off
issues in each consuming repo:

- `~/c3/issues/issue-01a06ada-63de-78f8-aa2f-1923789f52cd-add-just-stop-for-tmprocs-herdr.md`
- `~/event-sorcerer/issues/issue-01a06ada-63e8-7943-ab86-0e66f24c3646-add-just-stop-for-tmprocs-herdr.md`

## Assumptions (decided without a round trip; say the word to change any)

- **Both envs set** (herdr inside tmux, or tmux inside herdr): `HERDR_ENV`
  wins. The pane tmprocs is actually running in belongs to herdr.
- **Neither env set**: exit non-zero naming both, e.g. "tmprocs must run
  inside tmux or herdr (no $TMUX_PANE, no $HERDR_ENV)".
- **Tab labels** are the bare proc name. The tmux arm's `_tp{pid}_`
  prefix has no analog — herdr labels are user-visible in the sidebar, so
  a prefix would be UI noise.
- **`tmprocs stop`** kills the process groups first, then closes the tabs,
  then removes the state directory.
- **`ProcConfig` gains no new fields.** `layout.apply` accepts per-pane
  `cwd`/`env`, but exposing them in `mprocs.yml` is out of scope; cwd
  defaults to tmprocs' cwd.

## What tmprocs currently needs from a multiplexer (tmux arm, unchanged)

- Start a process in a **detached/background window** not visible in the
  status line (`new-window -d` + blanking `window-status-format`) —
  `TmuxSession::start_proc`.
- Keep a pane alive after its command exits (`remain-on-exit on`).
- Identify tmprocs' own pane (`current_pane()` via `$TMUX_PANE`).
- Pull a background window's pane in beside it (`join-pane -h -d`) and
  resize, in one round-trip — `join_pane_right`.
- Swap the shown pane out and another in atomically (`break-pane -d` +
  `join-pane` chained) — `swap_proc_pane`.
- Restart a dead pane — `restart_shown_proc_pane`.
- Liveness (`#{pane_dead}`), focus, kill pane/window, enumerate windows by
  name prefix for cleanup.

## herdr reference (verified against herdr 0.8.2, protocol 20)

Read from `herdr --help`, `herdr --skill`, and the bundled socket API
schema (`herdr api schema --output <path>` — 150 request methods).

**Used by this design:**

- `layout.apply` — `{workspace_id, tab_id, tab_label, focus, root}` where
  `root` is a `LayoutNode`: either `{type:"split", direction, ratio,
  first, second}` or `{type:"pane", command, cwd, env, label, pane_id}`.
  The per-pane `command` is the whole reason for decision 5.
- `pane.process_info` → `{pane_id, tty, shell_pid,
  foreground_process_group_id, foreground_processes[{pid, name, argv,
  argv0, cmdline, cwd}]}`.
- `pane.send_text`, `pane.list`, `tab.close`, `workspace.list`.
- IDs are opaque and stable: workspace `w1`, tab `w1:t1`, pane `w1:p1`,
  injected into every managed pane as `HERDR_*` env vars. **A pane moved
  to another workspace gets a new pane ID** (`pane.move` returns
  `.result.move_result.pane.pane_id`, old as `previous_pane_id`) — this
  design never moves panes, so it does not bite.

**Available but unused:** `events.subscribe`/`events.wait` (push
`pane.exited`, `tab.closed`, `workspace.closed`, ...), `pane.zoom`,
`pane.read` (`visible`/`recent`/`recent-unwrapped`/`detection`),
`pane.wait_for_output`, `pane.report_metadata` tokens, the agent API, and
the plugin system (manifest with `panes[]`/`actions[]`/`events[]`/
`startup[]`/`build[]`/`link_handlers[]`).

**Missing relative to tmux:**

- **No hidden pane or tab concept.** `tab.create` accepts only `cwd`,
  `env`, `focus`, `label`, `workspace_id`; `pane.move`'s destination is
  an existing tab, `new_tab`, or `new_workspace`. Every pane lives in a
  tab that appears in the sidebar. What tmprocs fought hardest for on
  tmux (commit c6956d1, hiding background windows from the status line)
  has no equivalent — hence decision 2, which stops needing it.
- **No `remain-on-exit`.** Not needed: the wrapper never exits, so the
  pane stays alive because its process does.

## To verify during implementation

- Does `layout.apply` with `tab_id: null` and a `tab_label` create a new
  tab, or does it require an existing one? (One tab per proc depends on
  this; fallback is `tab.create` then `layout.apply` against the returned
  `tab_id`.)
- Does `layout.apply` on an existing tab close panes absent from the
  tree? Not needed by this design, but worth knowing before reusing it.
- Protocol-version handling: what tmprocs does when `ping` reports a
  protocol other than 20.

## Relevant files

- `src/main.rs:17-99` — `main`, the `wrap` subcommand dispatch, the hard
  `tmux::current_pane()` gate, startup and teardown. Where the arm goes.
- `src/main.rs:257-336` — `run_wrapper`: `setpgid`/`tcsetpgrp`, the status
  file protocol (`running:<pid>` / `dead:<code>`), and the `s`-to-restart
  loop. Reused unchanged by the herdr arm.
- `src/tmux.rs:136-152` — `kill_child_in_wrapper`, the negative-pgid kill
  the herdr arm reimplements against `foreground_process_group_id`.
- `src/tmux.rs:1-126` — `TmuxSession`: hidden background windows, the
  `_tp{pid}_` prefix, wrapper command construction, cleanup.
- `src/tmux.rs:160-186` — `current_pane()`, the `$TMUX_PANE` dependency
  that blocks startup outside tmux.
- `src/tmux.rs:189-353` — `join_pane_right`, `restart_shown_proc_pane`,
  `swap_proc_pane`: chained-command pane relocation. Not used on herdr.
- `src/config.rs` — `Config`/`ProcConfig` (`{shell, cmd}`) and
  `find_config()` (`mprocs.yml|yaml`, `tmprocs.yml|yaml`). Shared by both
  arms, unchanged.
- `src/app.rs`, `src/ui.rs` — selection state and the ratatui list. tmux
  arm only.
- `~/c3/justfile:222-223`, `~/c3/justfile:178-190`,
  `~/event-sorcerer/justfile:1-5` — the callers.
- `issue-019f3850-3b23-7e21-aa37-44706b18d347-nested-session-multiplexer-fork.md`
  — prior exploration of replacing the tmux substrate outright.

## Notes

- `mkid` is not installed on this machine (`command not found`), so the
  ids in this issue and the two hand-offs were generated as RFC 9562
  UUIDv7 by script instead.

## Grill Log

### 2026-09-03

- Q: What shape should herdr support take — a `trait Multiplexer` with
  two impls, a thin backend-native port abstraction, a herdr plugin, or
  dropping the multiplexer for in-process PTYs? — A: The plugin, but as
  an arm in tmprocs' `main`: if `HERDR_ENV == 1`, invoke that arm. One
  binary, because justfiles in other repos call bare `tmprocs`.
  (Decision 1.)
- Q: If herdr's tabs are the selector, does the herdr arm still block
  with a TUI, or spawn and exit? — A: Spawn and exit; `tmprocs stop`
  tears down. (Decision 2.)
- Q: Given nothing of tmprocs stays resident, what does the plugin
  manifest need to declare — actions + event hooks, a full plugin with a
  dashboard pane, or no plugin at all? — A: No plugin at all, just socket
  calls; stray risk accepted. (Decision 3, amends decision 1.)
- Q: What does `tmprocs stop` read to find the children, and what is
  authoritative — a file of pids, or herdr? — A: A file of tab/pane IDs
  in XDG state; pids resolved live from herdr at stop time. (Decision 4.)
- Q: Socket, CLI shell-out, or hybrid? — A: Socket. `layout.apply` is
  socket-only and is the only way to exec a proc as the pane's own
  process. (Decision 5.)
- Q: Does the herdr arm still run procs through `tmprocs wrap`, and where
  do status files go? — A: Keep the wrapper; status files move to the XDG
  state dir, keyed by cwd rather than tmprocs' pid. (Decision 6.)
- Q: What does a second `tmprocs` in the same cwd do when panes are still
  alive — reconcile, restart, or refuse? — A: Reconcile. (Decision 7.)
- Q: During reconcile, what counts as "already running", and what happens
  to a dead child in a live wrapper? — A: The child must be running;
  revive a dead one by sending `s` to its pane. (Decision 8.)
- Q: Is fixing the consuming justfiles part of this issue? — A: No —
  hand-off issues in `~/c3` and `~/event-sorcerer`. (Decision 9.)
