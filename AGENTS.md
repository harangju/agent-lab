# AGENTS.md

Operational rules for agents working in `agent-lab` and across projects using its skills.

## Research Rigor Guardrails
- **Strongest-rival pilot before scaling:** Before scaling any new method or after any architecture/framing pivot, check recent literature and run a cheap 1-seed pilot against the strongest published rival (never only a weak/strawman control); proactively suggest `/lab critique` after pivots and major re-runs.
- **Unmodified-base significance & subgroup checks:** Never claim a headline win without verifying statistical significance against the unmodified base model (not just a degraded control), inspecting disaggregated subgroup/per-family breakdowns for hidden floor collapses, and accounting for all completed null external runs.
- **Halt when fixes erode claims:** If a bug fix or re-run weakens headline numbers, stop and surface the broken claim immediately rather than polishing prose or tables around it.
- **Pre-checked handoffs (review once):** Before handing a deliverable (manuscript edit, figure, analysis, or UI) back to the PI, run its tests/linters and inspect the rendered output (compiled PDF pages or live view) yourself so the PI reviews once on substance, never as your compiler or visual QA.

## Skimmable Structured Writing
- **Cohesive TL;DR:** Open logs, `CONTEXT.md`, reports, and summaries with 2–3 plain-English sentences of unbroken prose (never sentence-per-bullet narrative fragments).
- **Key-first atomic bullets:** Start every bullet immediately with the unique entity, decision, or topic (`- **<Key>:** <1-line value>`), never repeated boilerplate prefixes (`Confirmed:`, `Fixed:`, `Note:`, `Do not use...`). Keep one fact per line (1–2 lines max) with no inline multi-fact piles or mid-record sentence resets.
- **Key-first compact tables & pointers:** Put the entity/experiment key in Column 0 (≤4 columns), link to locked JSONs/files instead of dumping raw numbers inline, and push forensic details into `<details>` or leave them to git.

## Skill-Authoring & Repository Hygiene
- **Single source of truth:** Author and edit all skills under `.agents/skills/` (`.claude/skills` symlinks to `../.agents/skills`).
- **Keep global craft separate from project state:** Skills hold general, reusable research craft rules—never leak project-specific terminology, unpublished numbers, or dead ends into shared skill files (those belong in each project's `CONTEXT.md`, `AGENTS.md`, or `notes/STYLE.md`).
- **Keep private config out of git:** Store personal profiles and local exemplar pointers under `~/.config/agent-lab/` rather than committing them to this public repository.
