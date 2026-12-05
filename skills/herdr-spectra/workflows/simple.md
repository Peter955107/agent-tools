# Workflow: simple

`implement` without reviewers: workers implement, you check mechanically and land; one review at the end. Read `workflows/implement.md` and follow it; the rules here override it and `SKILL.md`.

## 1. Per task

- `SKILL.md §2`: pick the worker only.
- Run 4.1, 4.2, 4.2a, then 4.6. Skip 4.3–4.5 and the triage file.
- 4.2 fails → send the failing output to the worker as `## Round <n> feedback`, new nonce, worker per 1.1. Max 2 rounds, then ask.

## 2. End of run

1. All tasks landed → `/spectra-review`, then `/spectra-verify`.
2. Grade each finding per `implement.md` 4.4 step 3; show them; the user picks which to fix.
3. Fixes: one worker, task id `fix-<n>`, brief lists the picked findings as `[{id, verdict, location, detail, fix}]`, scope = their files; no `spectra task start`/`done`; 4.1, 4.2, 4.2a, then `land-task.ps1`.
4. `implement.md §5`, §6 without reviewer and triage columns, plus review and verify results and unfixed findings.
