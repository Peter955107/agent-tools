# Workflow: implement

Per task: a fresh worker implements, a fresh reviewer reviews, you triage, land one commit, close both. `SKILL.md §n` = shared rules.

## 1. Plan

Dispatch all pending tasks. First show: task → worker/reviewer (agent, model, effort; `SKILL.md §2–3`) → reasons → parallel groups (`reference.md` § Parallel tasks). User choices override.

- Task edits Spectra artifacts: do it yourself, tell user.
- Unwritten design decision or changed requirements: stop; user runs `/spectra-ingest`.
- Undispatchable task: ask before doing it yourself.

### 1.1 Escalation

Round 1: same worker. Round 2: close it, spawn new same-kind worker, effort +1 (at `xhigh`: next tier), brief carrying every round's feedback. Then ask user. Log each escalation with reason.

## 2. Brief

Fill `templates/worker-brief.md` into `.herd/briefs/<nonce>.md`, self-contained. Copy spec/design via `grep -n '^###\|^####'` + `sed -n`, never retype (archived: `docs/spectra/changes/archive/<date>-<name>/`). `tdd: true` → paste TDD rules.

## 3. Dispatch

Spawn per `SKILL.md §4`. Worker: `spectra task start --change "<name>" <1-based index>`, then `dispatch.ps1`. Report check: 4.1.

## 4. Review

### 4.1 Worker report

`<s>/check-report.ps1 -Path .herd/results/<nonce>.json -Kind worker -Files <scope>`. Not ok → send errors to same worker, same nonce (not a round). `blocked` → ask user `blocked_question`, or add design's answer to brief, new nonce.

### 4.2 Mechanical checks

Failure → 4.5, no review.

- `<s>/guard-check.ps1 -Nonce <nonce> -Change <change> -Scope <scope>`. Not ok → stop task, show user, restore nothing (your own artifact edits meanwhile: sort out ownership first).
- Touched scope files ⊆ report `files`.
- Rerun `verification` and `break_checks` yourself (`git checkout -- <file>` restores); type check/lint per AGENTS.md.

### 4.2a Snapshot

`<s>/snapshot-round.ps1 -Files <scope> -TaskId <task-id> -Round <n> -Change <change>` → `{commit, parent, ref}` at `refs/herd/<change>/<task-id>/r<n>`. Round 1 `parent` = **base**. Rollback: `git checkout <ref> -- <files>`.

### 4.3 Review

1. Fill `templates/reviewer-brief.md`: Basis, Scope from worker brief; `deviations` verbatim; `<base>`, `<commit>`.
2. Spawn reviewer; `dispatch.ps1` with `r…` nonce (no `task start`).
3. `<s>/guard-check.ps1 -Nonce <r-nonce> -Change <change>`. Not ok → stop, show `git status`, `git diff`; snapshot ref keeps worker's version.
4. `<s>/check-report.ps1 … -Kind review -Files <scope> [-PriorIds …]`. Not ok → send errors once; again → log `review failed`, new reviewer or ask. Failed review never passes.

### 4.4 Triage

Record everything in `.herd/triage/<task-id>.md`.

1. Each finding → `R`, source `reviewer`.
2. Verify at location, with callers and guards.
3. Grade by one occurrence's impact (ignore `confidence`), one-sentence evidence:
   - `high`: data loss, security, silently wrong result, broken path without workaround, violated MUST.
   - `medium`: wrong but workable, limited reach, missing spec scenario. Unsure → `medium`.
   - `low`: cosmetic; `violates: none` unless worse.
   - `false` with disproof; `maybe-false`: investigate, else ask user.
4. Coverage failed `verified`, `partial`, `missing` → `R`, source `coverage`, `medium`.
5. Re-review: confirm each `resolved`, else open.
6. Defects you notice → `R`, source `lead`; don't hunt.
7. Group by root cause into `F` (numbering continues across rounds): highest verdict, locations, ids, fix. Rejected `R` keep reason.

```markdown
## Round <n>: review <nonce> (<model>), scope_sha <sha>
| R | source | location | claim | verdict | evidence |
| F | verdict | members | locations | detail | fix | status |
```

**Pass**: no open `high`/`medium` `F` or `maybe-false`, valid review. Open `low` → next rework or final report.

### 4.5 Rework

New nonce; brief = original + `## Round <n> feedback`, open `F` as `[{id, verdict, location, detail, fix}]`; worker per 1.1. After 4.1–4.2a same reviewer re-reviews `git diff <base> <new snapshot>` with `-PriorIds`. Max 2 rounds, then ask.

### 4.6 Pass

1. `spectra task done --change "<name>" <index> --file <each confirmed file>`.
2. `<s>/land-task.ps1 -Files <scope> -TaskId <task-id> -Change <change> -Subject "<type>(<scope>): <title>" -Body "<what + why>"`: one commit, scope files + checkbox, equal to last snapshot. Message per `.gitmessage`, AGENTS.md's language: behavior and why, never bookkeeping (`勾選 task 2.5`, `task 3.1 round 2`).
3. Ledger `<time> <task-id> done` + triage summary; then close agents (`SKILL.md §5`), clean up (5).

Own artifact commits: same message rule, ledger `<time> lead land <sha>`.

## 5. Clean up

- Passed task: delete its briefs, reports, guard, triage files.
- Run end: `/spectra-apply` step 6; `git for-each-ref --format="delete %(refname)" refs/herd/<change>/ | git update-ref --stdin`; delete ledger, empty `.herd/`.
- Keep blocked/handed-over tasks' files, say so. Delete only what you created.

## 6. Final report

Table (task, worker, reviewer, escalations, triage, rounds, result); rejected findings with reasons; open `low`; `spectra instructions apply --change "<name>" --json --summary`, recommending `/spectra-verify`, `/spectra-review`, `/spectra-archive` when done; `git log --oneline <first base>..HEAD`, not pushed; what was cleaned or left.
