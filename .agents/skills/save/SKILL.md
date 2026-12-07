---
name: save
description: Checkpoint the session — write a skim-native log entry, log PI feedback to feedback.jsonl, compact CONTEXT.md, and sync any linked project tracker
disable-model-invocation: true
argument-hint: "[topic]"
---

Paths like `references/...` and `scripts/...` are relative to this skill's folder, the one holding this `SKILL.md`. Resolve them to absolute paths in tool calls and when briefing subagents.

Save a checkpoint of the current session. Write for **both humans and LLMs**: short cohesive narrative at the top, anchored key-first records below, and zero walls of text.

## Skim-Native Formatting Rules

- **Cohesive `TL;DR`:** Open with 2–3 plain-English sentences summarizing what changed and why it matters. Keep narrative prose unbroken—never split a short story into sentence-per-bullet fragments.
- **Key-first atomic bullets:** Place the unique entity, decision, experiment, or topic immediately after `- ` (`- **<Key>:** <1-line value>`). Never start bullets with repeated boilerplate prefixes (`Confirmed:`, `Fixed:`, `Note:`, `Ran:`, `Do not use...`). Keep each bullet to 1–2 lines, one fact per line, with no inline multi-fact piles (`... while ...`) and no mid-record sentence resets (`.\nIt ...`).
- **Key-first compact tables:** For multi-number comparisons, use a Markdown table with the entity/experiment key in Column 0 (≤4 columns) and link to locked `results/*.json` instead of pasting raw metrics inline.
- **Skip what git and JSON already store:** Record decisions, rationale, dead ends, PI rulings, and open blockers—not full file diffs or repeated decimals. Put forensic details (SLURM IDs, exact checklists, long file lists) inside a collapsed `<details>` block at the bottom, or omit them.
- **Omit empty sections.**

## 1. Append a session log

Create `log/YYYY-MM-DD-HHmm-<topic>.md` (24h time, short slug; create `log/` if needed). If the user gave a topic, use it for the slug.

Log files are **append-only**. If continuing an existing file, add `## Update (YYYY-MM-DD HH:MM)` at the end and never edit earlier text.

```markdown
# YYYY-MM-DD HH:MM — Topic

## TL;DR
<2–3 cohesive sentences: what happened, what changed, what matters now.>

## Decisions
- **<Topic>:** <choice> — <1-line why>.

## Findings
| Item | Headline | Source |
| --- | --- | --- |
| <Experiment / check> | <1-line key result> | `<locked file>` |

## Dead Ends
- **<Approach>:** <why it failed or was dropped>.

## PI Feedback
- **<Signal>:** <tie-break, correction, quality signal, or persona calibration>.

## Open / Next
- **<Item>:** <blocker or next concrete action>.

<details>
<summary>Details (optional: job IDs, exact artifacts, raw checks)</summary>
...
</details>
```

## 2. Append PI feedback to `log/feedback.jsonl`

If the session included any PI tie-breaks, corrections, quality signals, or persona calibration, append one compact JSON object per item to `log/feedback.jsonl` (append-only; create if needed):

```json
{"date": "YYYY-MM-DD", "log": "log/YYYY-MM-DD-HHmm-topic.md", "kind": "tie_break | correction | quality_signal | persona_calibration", "topic": "short key", "signal": "concise rule or preference", "route": "AGENTS.md | STYLE.md | polish | figures | lab/norms | lab/personas | CONTEXT.md"}
```

Skip this step if the session had no PI feedback.

## 3. Rewrite `CONTEXT.md`

Compact `CONTEXT.md` (or existing `context.md` if lowercase) to stay scannable (~40–60 lines max) so a fresh agent can pick up immediately. Follow the same key-first formatting rules:

- **Header:** `**Stage:**`, `**Target venue:**` (if applicable), `**Last updated:** YYYY-MM-DD`.
- **`## Research Question`:** 1–2 sentences on current framing.
- **`## Decided Directions`:** `- **<Topic>:** <choice> — <1-line why>.`
- **`## Key Findings`:** Key-first bullets or compact table with status (`confirmed`, `tentative`, `rejected`) and locked source path.
- **`## Dead Ends`:** `- **<Approach>:** <why not to repeat it>.`
- **`## Open Questions`:** `- **<Topic>:** <unresolved tension or blocker>.`
- **`## Session Logs`:** Put the topic first so left-margin scanning isn't blocked by repeated paths/dates:
  `- **<Topic>** ([YYYY-MM-DD HH:MM](log/YYYY-MM-DD-HHmm-topic.md)) — <1-line outcome>.`

Drop resolved debates, superseded framings, and dead-end details (those live in `log/`).

## 4. Propose standing rules (don't write them)

Read `log/feedback.jsonl` and (if present) `notes/review_comments.jsonl` (fall back to skimming older `log/*.md` only if `log/feedback.jsonl` does not exist yet). If a PI preference or edit pattern recurs roughly 3 or more times in total, propose it to the PI in your reply and route it to the file that governs that behavior:

- **Agent workflow, coding, or communication style** — the project's `AGENTS.md` / `CLAUDE.md` (or user-level agent rules if cross-project)
- **Prose, voice, or formatting rules** — the project's `STYLE.md` (or `../draft/references/STYLE.md` if cross-project)
- **Editorial, title, heading, table, or figure craft rules** — `../polish/references/` or `../figures/references/` if cross-project
- **`/lab` deliberation norms** (only for `/lab` behavior) — `../lab/references/norms.md`
- **`/lab` persona calibration** — `../lab/references/personas.md`

Edit those files only after the PI approves. Project-specific research decisions belong in `CONTEXT.md` instead. If nothing recurs, skip this step.

## 5. Sync linked project tracker (if configured)

If the repository's `AGENTS.md`, `CLAUDE.md`, or local agent config links a project tracker (for example, a Linear project, GitHub milestone/issues, or Jira project) and the tracker tool or MCP integration is available, reconcile it from the freshly compacted `CONTEXT.md` (and `TODO.md`, if present):

- **Sync from compacted state, never raw chat:** Update the linked project summary, status, and open milestone or blocker issues to match `CONTEXT.md`—skip exploratory session chatter that was not promoted into `CONTEXT.md`.
- **Keep tracker issues coarse:** Track PI decisions, external blockers, and submission milestones rather than duplicating repo-internal technical checklists that belong in `TODO.md` or `CONTEXT.md`.
- **Respect configured conventions:** Follow the workflow states, priorities, and labeling rules configured in the project's or user's instructions; skip silently if no tracker link or integration is present.
