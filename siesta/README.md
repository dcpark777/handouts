Plan approved with these changes:
- Use repos.toml with tomllib, no YAML dependency. Confirm
  Python is 3.11 or later first. Only rich and the uv build
  need checking against the internal index.
- siesta never edits ~/.tmux.conf. It keeps its own config
  under ~/.siesta/ and passes it when starting the tmux -L
  siesta server. Replace --install-tmux-config with that.
- Build finish immediately after start, before the attention
  collectors, ls and next.
- Stop for my review after task 4, and again once start and
  finish both pass their tests.
- Integration tests that need tmux, git in other repos, or
  claude agents: give me the exact command, I run it in my
  shell and paste the output. Do not ask to widen the sandbox.
Update BUILD_PLAN.md and DECISIONS.md to match, commit, then
begin task 1.