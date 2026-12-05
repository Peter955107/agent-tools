# Workflow: unattended

`implement` without the user: after the agent picks (`SKILL.md §2`) you decide everything. Read `workflows/implement.md` and follow it; the rules here override it and `SKILL.md`.

## 1. Before going unattended

Interactive, in order:

1. `SKILL.md §0`, §2; show the plan (`implement.md §1`).
2. Call `mcp__auto-continue__auto_continue` with `action: "on"` (load it via ToolSearch); the result must say `on: true`. Tool missing → tell the user usage stops will not resume (needs the auto-continue mod ≥ 0.4.0), continue.
3. Say: "Unattended from here; next message from me is the final report." Then ask nothing more.

## 2. Decision log

Every question you would have asked and every judgment call → one row in `.herd/<change>-qa.md` at the time it happens:

```markdown
| # | time | task | question | decision | basis |
```

`basis`: the spec line, file, command output or rule the decision rests on. Never delete this file.

## 3. Decisions instead of asking

| Situation | Decision |
|---|---|
| Unwritten design decision | Decide it, don't park: choose what fits spec, design and existing code best; write it into `design.md` (artifact commit per `implement.md` 4.6). |
| Worker `blocked_question` | Answer from spec, design, code; add to brief, new nonce. |
| Agent dialog (`blocked`) | Read it, decide, `herdr agent send-keys` your answer. |
| `spawn-agent.ps1` exit 1 | Read the pane; fix (including accepting a full-permission confirmation) and retry once; else park. |
| Agent out of quota or crashed | Respawn the same role with the next model of that kind; else park. |
| `maybe-false` still unresolved | Treat as real `medium`. |
| Worker or reviewer `guard-check.ps1` fails | Park. |
| Second invalid review report | New reviewer once; then park. |
| After rework round 2 | Park. |
| Undispatchable task | Park. |

**Park**: ledger `<time> <task-id> parked — <reason>`; leave its files, snapshot refs and agents untouched; continue with tasks that do not depend on it (`[after: …]`), skip those that do. Never pass a parked task.

Unchanged: never implement, push or rewrite history yourself; pass only per `implement.md` 4.4.

## 4. Usage limits

- usage-sentinel wind-down: no `wip(usage-sentinel):` commit, no `RESUME.md` (the ledger is the resume record); keep working. Never end the turn yourself: auto-continue resumes only a turn the usage stop ended.
- Resumed by `繼續`: before anything else, read the last line of `.herd/<change>-qa.md`. `RUN COMPLETE` → reply only "run already finished, see `.herd/<change>-report.md`", call no tool. Otherwise: `auto_continue` `on` (the record is used up), `reference.md` § Re-entry, reread `.herd/<change>-qa.md`.
- 7-day window at stop: start nothing new, let running agents finish and check them, then go to §5 and skip `/spectra-review` and `/spectra-verify`.

## 5. End of run

1. All tasks passed or parked → run `/spectra-review`, then `/spectra-verify`; answer their questions yourself, log each finding with your verdict (`implement.md` 4.4 grades). Landed tasks are not reopened.
2. Clean up per `implement.md §5`, but keep `.herd/<change>-qa.md` and parked tasks' files.
3. Write the final report to `.herd/<change>-report.md`: `implement.md §6` plus
   - parked tasks with reasons, and what the user must do for each;
   - `/spectra-review` and `/spectra-verify` results;
   - the full Q&A table from `.herd/<change>-qa.md`, explained: one row per question with its decision and basis.
4. Call `auto_continue` `off`, append `RUN COMPLETE <time>` as the last line of `.herd/<change>-qa.md`, then post the report as your final message.
