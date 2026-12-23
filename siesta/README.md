Docs approved with these changes, then commit them:
- Libraries: Phase 1 uses argparse and rich, packaged with uv.
  The web library choice moves to Phase 3 and no longer blocks.
- Finish: the plan lists uncommitted files and unpushed
  commits, takes the snapshot, and asks one confirmation that
  names both counts. Move this from Open to Decided.
- Session matching: by stored session ID first, then by cwd
  equal to the task's worktree. When the fallback matches,
  update the stored ID. Record that /clear changing the ID is
  untested and add it to the Phase 1 manual checklist.
- Environment setup stays out of Phase 1.
- Fix START_HERE.md so it no longer calls FINDINGS.md an
  empty template, and update the VERIFICATION.md attention
  test to the three states and the fail-closed case.
Then plan Phase 1 only and wait for my approval.