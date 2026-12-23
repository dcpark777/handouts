Read START_HERE.md, SPEC.md, BUILD_PLAN.md, DECISIONS.md and
FINDINGS.md in full before doing anything else. FINDINGS.md
holds the results of Phase 0, which a previous session ran
with me. Where it conflicts with SPEC.md, FINDINGS.md wins.

Phase 0 is done. Before planning Phase 1, update SPEC.md,
BUILD_PLAN.md and DECISIONS.md from FINDINGS.md, and show me
the diff before you plan anything.

Decisions to apply:
- siesta creates its own worktrees and tmux sessions. It does
  not use --worktree or --tmux.
- --bg sessions are ignored. siesta didn't create them, so it
  never lists or touches them.
- siesta launches each session with --session-id and stores
  that ID in its registry.
- claude agents --json is a Phase 1 collector for idle/busy.
  It is matched by the stored session ID, reads only siesta's
  own entries, and is run only from my shell.
- That collector fails closed. If the command is missing,
  errors, or returns a shape other than what FINDINGS.md
  records, siesta falls back to the bell flag alone and
  siesta doctor reports it.
- Attention has three states: busy = working; idle with the
  bell flag set = "needs you"; idle with no bell = quiet.
- finish removes siesta's own worktree, branch and tmux
  session. It never calls claude rm and leaves transcripts.
- wake prints a note for me when the last command ended with
  exit code 137, saying the session was killed and it was not
  a timeout. siesta still sends nothing into the session.
- Record as untested: whether status has a third value while
  Claude waits on an approval.

Then plan Phase 1 only, and wait for my approval before
writing any code.