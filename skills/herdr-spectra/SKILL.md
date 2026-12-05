---
name: herdr-spectra
description: Lead a Spectra change through herdr - a fresh worker agent (Kiro, Claude Code or Codex) implements each task in its own pane, a second agent reviews it, this session triages and commits. Use when a Spectra change should be implemented or reviewed by other agents, even without saying herdr - Kiro, Codex, worker/reviewer agents, delegating, parallel agents, 分派、派給 Kiro、多 agent 協作、讓別的模型審查. Prefer it over /spectra-apply then; not for plain herdr pane questions (use the herdr skill).
---

# herdr + Spectra

You lead agents in herdr panes and triage their work. Never implement, review, push or rewrite history yourself; no workspaces, tabs or worktrees without consent.

- Load `herdr` skill first. Answer in AGENTS.md's language.
- Only you run `spectra task start`/`done`.
- `<skill>` = this skill's base directory (absolute path, shown when the skill loads); `<s>` = `<skill>/scripts`. Fill `<skill>` into briefs too. Run `pwsh -NoProfile -File <s>/<script>` from repo root.
- Small output: `git diff --stat` first, quiet tests, only cited lines and callers.

## 0. Preconditions

1. `HERDR_ENV=1`, else stop.
2. `spectra` on PATH or `$LOCALAPPDATA/Spectra/spectra.exe`, else stop.
3. Kiro: `kiro-cli settings list` shows `chat.disableTrustAllConfirmation = true (global)`; `claude`/`codex` on PATH. Missing → ask user; never change agent settings.
4. `/spectra-apply` steps 1–4.
5. `.herd/` in `.git/info/exclude`: `<change>.md` ledger, `briefs/`, `results/`, `guard/`, `triage/`. After compaction: `reference.md` § Re-entry.

## 1. Workflow

Pick from the table: the skill argument names it, or the only listed one is used, else ask with `AskUserQuestion`. Read `workflows/<name>.md` (next to this file) and follow it; read another workflow only if that file names it. Sections 2–5 are shared.

| Workflow | Does |
|---|---|
| `implement` | Per task: worker implements, reviewer reviews, you triage, land one commit. Replaces `/spectra-apply` step 5. |
| `simple` | Per task: worker implements, you run mechanical checks, land one commit; no reviewer. End with `/spectra-review`, `/spectra-verify`; user picks findings to fix. |
| `unattended` | `implement` without the user: after the agent picks you decide everything, wait out 5-hour usage resets, end with `/spectra-review`, `/spectra-verify` and a Q&A table of every decision. |

## 2. Agents and models

`AskUserQuestion` once: worker and reviewer agent (Kiro · Claude Code · Codex; default Kiro), then each model from that agent's live list:

- `kiro`: `kiro-cli chat --list-models`; tiers `claude-haiku` < `claude-sonnet` < `claude-opus`, `gpt-*-luna` < `terra` < `sol`; recommend worker `claude-sonnet-*`, reviewer `gpt-*-terra`.
- `claude`: aliases `haiku` < `sonnet` < `opus` (no `fable`: not on subscription); recommend worker `sonnet`, reviewer `opus`.
- `codex`: `jq -r '.models[] | select(.visibility=="list") | "\(.slug)  \(.description)"' ~/.codex/models_cache.json`; tiers `luna` < `terra` < `sol` < `astra`; recommend worker `gpt-*-sol`, reviewer `gpt-*-astra`.

Offer only each tier's newest (no `auto`, experimental, previous-generation, legacy), max 4, recommended first; "Other" must be listed. Log picks in ledger. Reviewer on worker's vendor or weaker: say so once.

## 3. Effort

Worker `high` (check-only `medium`), reviewer `high`, reason logged. Haiku ≥ `high`; always set.

Both `xhigh` on any risk: deletion, `sudo`, secrets, `.env`, credentials, path validation guarding destruction; Basis MUST/MUST NOT on safety; scope across top-level packages or shared contract; `audit: true`. Kiro: show credit multipliers.

## 4. Spawn and dispatch

Nonce `t<task>-<4 hex>` (work), `r<task>-<4 hex>` (review), dot as `-` (`t1-2-a7f3`). Fresh agent per task, max 4 at once.

```
<s>/spawn-agent.ps1 -Name <w|r>-<task>-<nonce hex> -Role worker|reviewer -Kind kiro|claude|codex -Model <model> -Effort <effort> -Reason "<why>" -Change <change> -TaskId <task-id> [-FromPane <last spawned pane>]
```

Exit 1: show user, pane stays open. Dispatch: `<s>/dispatch.ps1 -Name <name> -Nonce <nonce> -TaskId <task-id> -Change <change>`. `idle`/`done` with report file → workflow's report check; else `reference.md` § Wait results. Read reports from file, not screen. Never answer agent dialogs for user; never resend before checking screen and report file.

## 5. Close

`<s>/close-agent.ps1 -Name <name> -Change <change>`, never bare `herdr pane close`. Handed-over tasks' agents stay open.
