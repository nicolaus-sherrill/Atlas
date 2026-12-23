# Atlas

## Code review before merge

Before merging a pull request that changes code, run `/code-review medium` on it, or `/code-review high` when it touches the database, permissions or deploys. Always name the level: with none, the command reuses the last one typed. Fix the findings that hold up, and tell the user in plain words what was found and what was left. Wording-only changes skip the review. The merge waits for the user's yes.
