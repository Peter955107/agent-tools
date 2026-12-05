---
name: herdr-spectra
description: Lead a Spectra change through herdr - a fresh worker agent (Kiro, Claude Code or Codex) implements each task in its own pane, a second agent reviews it, this session triages and commits. Use when a Spectra change should be implemented or reviewed by other agents, even without saying herdr - Kiro, Codex, worker/reviewer agents, delegating, parallel agents, 分派、派給 Kiro、多 agent 協作、讓別的模型審查. Prefer it over /spectra-apply then; not for plain herdr pane questions (use the herdr skill).
---

# herdr + Spectra

You lead: per task a fresh worker implements, a fresh reviewer reviews, you triage, land one commit, close both. Never implement, review, push or rewrite history yourself; no workspaces, tabs or worktrees without consent.

- Load `herdr` skill first. Answer in AGENTS.md's language.
- Replaces `/spectra-apply` step 5. Only you run `spectra task start`/`done`.
- `<s>` = `.claude/skills/herdr-spectra/scripts/`; run `pwsh -NoProfile -File <s>/<script>` from repo root.
- Small output: `git diff --stat` first, quiet tests, only cited lines and callers.

## 0. Preconditions

1. `HERDR_ENV=1`, else stop.
2. `spectra` on PATH or `$LOCALAPPDATA/Spectra/spectra.exe`, else stop.
3. Kiro: `kiro-cli settings list` shows `chat.disableTrustAllConfirmation = true (global)`; `claude`/`codex` on PATH. Missing → ask user; never change agent settings.
4. `/spectra-apply` steps 1–4.
5. `.herd/` in `.git/info/exclude`: `<change>.md` ledger, `briefs/`, `results/`, `guard/`, `triage/`. After compaction: `reference.md` § Re-entry.

## 1. Plan

Dispatch all pending tasks. First show: task → worker/reviewer (agent, model, effort) → reasons → parallel groups (`reference.md` § Parallel tasks). User choices override.

- Task edits Spectra artifacts: do it yourself, tell user.
- Unwritten design decision or changed requirements: stop; user runs `/spectra-ingest`.
- Undispatchable task: ask before doing it yourself.

### 1.0 Agents and models

`AskUserQuestion` once: worker and reviewer agent (Kiro · Claude Code · Codex; default Kiro), then each model from that agent's live list:

- `kiro`: `kiro-cli chat --list-models`; tiers `claude-haiku` < `claude-sonnet` < `claude-opus`, `gpt-*-luna` < `terra` < `sol`; recommend worker `claude-sonnet-*`, reviewer `gpt-*-terra`.
- `claude`: aliases `haiku` < `sonnet` < `opus` (no `fable`: not on subscription); recommend worker `sonnet`, reviewer `opus`.
- `codex`: `jq -r '.models[] | select(.visibility=="list") | "\(.slug)  \(.description)"' ~/.codex/models_cache.json`; tiers `luna` < `terra` < `sol` < `astra`; recommend worker `gpt-*-sol`, reviewer `gpt-*-astra`.

Offer only each tier's newest (no `auto`, experimental, previous-generation, legacy), max 4, recommended first; "Other" must be listed. Log picks in ledger. Reviewer on worker's vendor or weaker: say so once.

### 1.1 Effort

Worker `high` (check-only `medium`), reviewer `high`, reason logged. Haiku ≥ `high`; always set.

Both `xhigh` on any risk: deletion, `sudo`, secrets, `.env`, credentials, path validation guarding destruction; Basis MUST/MUST NOT on safety; scope across top-level packages or shared contract; `audit: true`. Kiro: show credit multipliers.

### 1.2 Escalation

Round 1: same worker. Round 2: close it, spawn new same-kind worker, effort +1 (at `xhigh`: next tier), brief carrying every round's feedback. Then ask user. Log each escalation with reason.

## 2. Brief

Nonce `t<task>-<4 hex>` (work), `r<task>-<4 hex>` (review), dot as `-` (`t1-2-a7f3`). Fill `templates/worker-brief.md` into `.herd/briefs/<nonce>.md`, self-contained. Copy spec/design via `grep -n '^###\|^####'` + `sed -n`, never retype (archived: `docs/spectra/changes/archive/<date>-<name>/`). `tdd: true` → paste TDD rules. Read reports from file, not screen.

## 3. Spawn and dispatch

Fresh agent per task, max 4 at once.

```
<s>/spawn-agent.ps1 -Name <w|r>-<task>-<nonce hex> -Role worker|reviewer -Kind kiro|claude|codex -Model <model> -Effort <effort> -Reason "<why>" -Change <change> -TaskId <task-id> [-FromPane <last spawned pane>]
```

Exit 1: show user, pane stays open. Worker: `spectra task start --change "<name>" <1-based index>`, then `<s>/dispatch.ps1 -Name <name> -Nonce <nonce> -TaskId <task-id> -Change <change>`. `idle`/`done` with report file → 4; else `reference.md` § Wait results. Never answer agent dialogs for user; never resend before checking screen and report file.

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

New nonce; brief = original + `## Round <n> feedback`, open `F` as `[{id, verdict, location, detail, fix}]`; worker per 1.2. After 4.1–4.2a same reviewer re-reviews `git diff <base> <new snapshot>` with `-PriorIds`. Max 2 rounds, then ask.

### 4.6 Pass

1. `spectra task done --change "<name>" <index> --file <each confirmed file>`.
2. `<s>/land-task.ps1 -Files <scope> -TaskId <task-id> -Change <change> -Subject "<type>(<scope>): <title>" -Body "<what + why>"`: one commit, scope files + checkbox, equal to last snapshot. Message per `.gitmessage`, AGENTS.md's language: behavior and why, never bookkeeping (`勾選 task 2.5`, `task 3.1 round 2`).
3. Ledger `<time> <task-id> done` + triage summary; then close agents (5), clean up (6).

Own artifact commits: same message rule, ledger `<time> lead land <sha>`.

## 5. Close

`<s>/close-agent.ps1 -Name <name> -Change <change>`, never bare `herdr pane close`. Handed-over tasks' agents stay open.

## 6. Clean up

- Passed task: delete its briefs, reports, guard, triage files.
- Run end: `/spectra-apply` step 6; `git for-each-ref --format="delete %(refname)" refs/herd/<change>/ | git update-ref --stdin`; delete ledger, empty `.herd/`.
- Keep blocked/handed-over tasks' files, say so. Delete only what you created.

## 7. Final report

Table (task, worker, reviewer, escalations, triage, rounds, result); rejected findings with reasons; open `low`; `spectra instructions apply --change "<name>" --json --summary`, recommending `/spectra-verify`, `/spectra-review`, `/spectra-archive` when done; `git log --oneline <first base>..HEAD`, not pushed; what was cleaned or left.

