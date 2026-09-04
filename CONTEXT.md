# tmprocs

A TUI process manager that runs each process from an `mprocs.yml` in a
*real* terminal pane belonging to the surrounding multiplexer, rather
than in a PTY it renders itself — so interactive programs (emacs, psql,
a shell) behave exactly as they would in a normal terminal.

## Language

### Core

**Proc**:
One named entry in the config file, with the command it runs.
_Avoid_: process, job, service, task — "process" means the OS process,
which is a different thing (a Proc's process changes every restart).

**Config**:
The `mprocs.yml` / `mprocs.yaml` / `tmprocs.yml` / `tmprocs.yaml` found
in the current directory, listing the Procs.

**Wrapper**:
The `tmprocs wrap <status-file> <command>` process that occupies a Proc's
pane, runs the command as a child in its own process group, and keeps the
pane alive after the child exits so its exit code stays readable and `s`
can restart it.
_Avoid_: supervisor, runner — it supervises nothing; it never restarts on
its own and never exits.

**Status file**:
The single line the Wrapper writes for its Proc — `running:<pid>` or
`dead:<code>`. The pid it names is also the child's process group id,
because the Wrapper `setpgid`s the child into its own group.

**Arm**:
One of tmprocs' two whole implementations, chosen in `main` by
environment: the **tmux arm** (`TMUX_PANE`) or the **herdr arm**
(`HERDR_ENV=1`). They share the Config, the Wrapper and the binary, and
nothing else.
_Avoid_: backend, driver, adapter — those imply one interface with two
implementations behind it, which was considered and rejected; the arms
have genuinely different architectures and different UX.

### tmux arm

**Background window**:
A detached tmux window, named `_tp{pid}_{proc}`, holding one Proc's
Wrapper while that Proc is not on screen. Its
`window-status-format` is blanked so it stays out of the status line.
_Avoid_: hidden window — nothing in tmux is hidden; it is merely
unlisted.

**Shown pane**:
The single Proc pane joined into tmprocs' own window, to the right of the
list. Exactly one Proc is shown at a time.

**Swap**:
Moving the Shown pane back to its Background window and joining another
in, as one chained tmux invocation so the server repaints once.

### herdr arm

**Launcher**:
What tmprocs *is* on herdr — it creates a tab per Proc, records them, and
exits. There is no list UI, no selection and no Swap; herdr's sidebar is
the selector.
_Avoid_: dashboard, daemon — nothing stays resident.

**State dir**:
`~/.local/state/tmprocs/<cwd-slug>/`, holding `state.json` (the workspace
plus each Proc's name, tab id and pane id — never pids) and the Status
files.

**Reconcile**:
What a second `tmprocs` in the same directory does: leave running Procs
alone, revive dead ones, spawn missing ones, prune vanished ones. Makes
`just run` idempotent.

**Stray**:
A Proc's child process still running after its pane is gone — the
accepted cost of the herdr arm keeping nothing resident. Closing a tab
kills the Wrapper but not the child's process group.

## Relationships

- A **Config** declares many **Procs**.
- Each **Proc** runs inside exactly one **Wrapper**, which owns one
  **Status file**.
- On the **tmux arm**, each **Proc** has a **Background window**; at most
  one is the **Shown pane** at a time.
- On the **herdr arm**, each **Proc** has its own herdr tab; the **State
  dir** records which, and **Reconcile** compares Config against it.
- A **Wrapper** killed without its child leaves a **Stray**.

## Example dialogue

> **Dev:** "When I quit tmprocs, does it kill the Procs?"
>
> **Early:** "On the tmux arm, yes — `q` tears down the whole thing. On
> the herdr arm there's nothing to quit; it exited seconds after you ran
> it. `tmprocs stop` is the teardown."
>
> **Dev:** "So if I close a tab, that Proc dies?"
>
> **Early:** "The Wrapper dies. The child is in its own process group, so
> it keeps running — that's a Stray. It's a known hole; `tmprocs stop`
> is the only thing that reaps them."
>
> **Dev:** "Then how does Reconcile know a Proc is running, if the
> Wrapper is alive either way?"
>
> **Early:** "It asks herdr for the pane's foreground process group. While
> the child runs, that's the child's group. Once it dies the Wrapper takes
> the foreground back, so the pane reports the Wrapper's own group — that's
> how you tell the difference."

## Flagged ambiguities

- "backend" was used for the tmux and herdr paths — resolved as **Arm**.
  The two are not implementations of a shared interface; a
  `trait Multiplexer` was considered and rejected because the interface
  would have inherited tmux vocabulary herdr cannot honour.
- "session" is overloaded: a tmux session, a herdr session (`herdr
  --session`), and a herdr *workspace* are three different things.
  tmprocs' herdr arm works within a **workspace**; it never touches herdr
  sessions.
- "hidden" has no herdr meaning. Every herdr pane lives in a tab that
  shows in the sidebar; the tmux arm's Background windows have no
  equivalent, which is why the herdr arm stops needing them.
