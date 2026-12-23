# Atlas

## Review before `master`

Every change is reviewed before it reaches `master`, by pull request or by straight commit. Only typo
fixes that change no meaning skip it.

- **Instructions an agent reads** (`CLAUDE.md`, `DESIGN.md` and its companions): have a second agent
  read the diff for contradictions, rules now stated twice and statements the change made false.
  This is a deliberate exception to checking your own work inline.
- **Everything else:** run `/code-review medium`, or `/code-review high` when it touches the database, permissions or deploys.
  Always name the level: with none, the command reuses the last one typed.

Fix the findings that hold up, and tell the user in plain words what was found and what was left. A
push or merge waits for the user's yes.
