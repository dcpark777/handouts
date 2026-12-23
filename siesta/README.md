Review stop 2 approved. Rulings:
- finish: after killing the session, compare the worktree to
  the snapshot. If it changed, take a second snapshot before
  removing anything. If that fails, stop and leave the
  worktree in place. Add a test for a write that lands
  between the snapshot and the kill.
- finish --keep also removes the tmux session, and prints the
  worktree path and the exact commands to remove the worktree
  and branch by hand.
Commit as one commit, then continue with the attention
collectors, ls and next. Stop when Phase 1 acceptance is
ready for me to check.