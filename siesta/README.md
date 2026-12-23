Tasks 1 to 4 approved. Commit them in one commit with uv.lock.
Rulings:
- All six design calls stand.
- start writes the registry entry as its first step, so a
  partly created task is recognized as ours and doctor can
  offer cleanup. Add a test for a start that fails midway.
- Use the self-ignoring .siesta/.gitignore.
- Keep the caps at 8 and 6.
Continue with doctor, then start, then finish, and stop for
my review once start and finish both pass.