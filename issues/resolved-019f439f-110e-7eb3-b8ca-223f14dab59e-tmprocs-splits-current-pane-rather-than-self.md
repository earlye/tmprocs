# tmprocs splits the wrong pane if the active tmux pane changes before startup finishes

## Symptom

If you start tmprocs and then switch to another tmux pane before tmprocs
performs its first split, tmprocs splits the *newly active* pane instead of
the pane it was actually launched from.

## Root cause

`current_pane()` in `src/tmux.rs` determined the launch pane by running an
**untargeted** `tmux display-message -p '#S\t#W\t#D'`. Without an explicit
`-t`, tmux resolves the query to whichever pane is currently active on the
attached client *at the moment the command runs* — not the pane whose tty
invoked tmprocs. This value (`left_pane_id`) is captured once at startup and
reused for the life of the session as the split/join target, so if the user
switches panes during the brief window between process launch and this
call, tmprocs permanently targets the wrong pane.

Verified empirically: launched a background command in pane `%805`, switched
the client's active pane to `%804`, and confirmed an untargeted
`display-message -p '#{pane_id}'` returned `%804` even though the invoking
shell was still `%805`.

## Fix

Target the query explicitly at `$TMUX_PANE` — the environment variable tmux
sets once for the pane's shell and which never changes for the life of that
process — via `tmux display-message -t "$TMUX_PANE" -p ...`, instead of
relying on the client's dynamically-resolved "current" pane.
