# herdr-spectra reference

## Parallel tasks

- Only tasks whose `[after: …]` are done, with disjoint files and tests.
- Workers share the checkout. Run one `dispatch.ps1` (without `-NoWait`) per agent as its own background command; a bare `herdr agent wait` after `-NoWait` returns at once on an already-idle agent.
- `idle`/`done` without a report file may be an agent idling on its own background shell: read the screen (Wait results).
- Don't edit a running worker's files. On each `guard-check.ps1`, pass other running tasks' scope files as `-Ignore`.
- Worktrees only when asked: `herdr worktree create` branches from HEAD (carry uncommitted and untracked changes first), opens a workspace (root pane via `herdr pane list --workspace <id>` → `-FromPane`), commits land on another branch; `worktree remove` keeps it.

## Wait results

| Result | Action |
|---|---|
| `idle` / `done` | Report file → workflow's report check. Else `herdr agent read <name> --source recent-unwrapped --lines 120`, then nudge or tell the user |
| `blocked` / `agent_blocked` | `herdr agent read <name> --source visible`, `herdr notification show "<name> needs input" --body "<summary>" --sound request`; user decides. `herdr agent send-keys` only as they say, then `herdr agent wait <name> --timeout …` |
| `agent_prompt_stalled` / `timeout` | Read the screen and check the report file before resending |

## Re-entry

After compaction or restart, read `.herd/<change>.md`. Never re-dispatch a task whose last line is `dispatched`, `snapshot` or a review step; resume it (rounds under `refs/herd/<change>/<task-id>/`). `land` + `done` = finished; `done` without `land` still needs `land-task.ps1`.
