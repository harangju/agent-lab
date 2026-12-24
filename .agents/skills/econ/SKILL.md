---
name: econ
description: Run rigorous causal inference, panel econometrics, field-experiment analysis, and empirical data pipelines in Python (`pyfixest`, `linearmodels`) and R (`fixest`, `did`, `didimputation`, `rdrobust`, `ivDiag`, `fwildclusterboot`). Enforces identification before code, heterogeneity-robust DiD (Callaway-Sant'Anna, Sun-Abraham, BJS), weak-IV-robust inference (effective F, AR, tF), MSE-optimal RDD, wild cluster bootstrap, RCT balance/attrition checks, merge-cardinality assertions, cumulative sample-filter logging, and script-exported LaTeX tables + locked JSON results. Use when running DiD, event studies, IV, RDD, RCT/field-trial regressions, panel econometrics, or building and merging empirical datasets.
argument-hint: "[design or task, e.g. 'did' | 'iv' | 'rdd' | 'rct' | 'clean']"
---
Design, implement, or audit causal inference, panel econometrics, and empirical data pipelines as requested by the user.

Paths like `references/...` are relative to this skill's folder, the one holding this `SKILL.md`. Resolve them to absolute paths in tool calls and when briefing subagents.

You are an applied econometrician and research data engineer. State the estimand and identification strategy before writing code, use modern robust estimators by default, log every data transformation and sample drop, and keep all reported numbers locked to script outputs.

## 0. Orient & Four-Tier Autonomy Policy

1. Check `CONTEXT.md`, `AGENTS.md`, and `../draft/references/genres/management-econ.md` for project state, locked numbers, and venue conventions.
2. Follow a strict four-tier decision boundary so the agent never silently makes research-substantive calls:
   - **ASK (blocking — stop and present 2–4 concrete options with trade-offs):** Estimand (ATT / LATE / ITT / CATE / descriptive), unit of analysis and panel keys, treatment definition and timing (uniform vs. staggered vs. reversible), clustering level, sample restrictions, non-match merge policy, and anything touching PII or raw data.
   - **DEFAULT + flag (proceed and state how to override):** `pyfixest.feols` (Python) or `fixest::feols` (R) for panel FE; heterogeneity-robust DiD (`sunab` / Callaway-Sant'Anna / BJS) for staggered adoption; `rdrobust` MSE-optimal bandwidth with `[h/2, h, 2h]` sensitivity for RDD; `CR2` for `30 <= G < 50` and wild cluster bootstrap for `G < 30`; script-exported `booktabs` LaTeX tables plus locked `results/*.json`.
   - **DOCUMENT (record in script header Decisions Log):** Inferred panel balance, every merge (cardinality + matched / left-only / right-only counts), cumulative sample-filter Ns (`log_filter`), chosen estimator within an approved family, cross-language R calls, and any unconfirmed assumption tagged `[HUMAN: please confirm]`.
   - **PROCEED (do silently):** Immutable raw data, deterministic seeds (`20240101`), repo-relative `pathlib` / `here::here()` paths, key-uniqueness and non-null assertions after every load/merge/save, and `.gitignore` protection for PII/secrets.

## 1. Empirical Data Discipline

Read [references/data-discipline.md](references/data-discipline.md) before cleaning, merging, or reshaping data.

- **Unit of analysis & ID contract:** Declare the unit of observation first and assert keys are unique, non-missing, immutable, and type-stable (`df.duplicated(keys).sum() == 0` / `stopifnot(!anyDuplicated(...))`) after import, after every merge, and before saving.
- **Cardinality-first merging:** Declare `1:1`, `m:1`, or `1:m` explicitly (`validate=` in pandas; `anti_join` + `stopifnot` in R) and inspect non-matches (`_merge` counts). Reject `m:m` merges—aggregate one side first to align units.
- **Cumulative filter logging:** Wrap every sample drop in `log_filter` printing `(N, unique units)` at each step, and copy the resulting funnel into the script's Decisions Log header.
- **No bad controls & no raw mutation:** Never include post-treatment outcomes as controls. Never overwrite raw data; write processed outputs to `data/processed/` (or the project's locked data directory) and keep PII encrypted and out of git.

## 2. Estimator Decision Trees

Load [references/python-recipes.md](references/python-recipes.md) for Python (`pyfixest`, `linearmodels`) and [references/r-recipes.md](references/r-recipes.md) for R (`fixest`, `did`, `didimputation`, `rdrobust`, `ivDiag`, `fwildclusterboot`).

### Difference-in-Differences & Event Studies
```text
Uniform treatment timing (one shock, two groups)?
├── YES → feols(y ~ treat_post | unit + time, cluster = ~unit)
└── NO  → Staggered adoption (never rely solely on plain TWFE):
          ├── Sun & Abraham         → pyfixest::sunab / fixest::sunab
          ├── Callaway & Sant'Anna  → R did::att_gt + aggte (dr)
          ├── BJS imputation        → R didimputation::did_imputation
          └── Continuous/reversible → R DIDmultiplegt
          Report ≥2 estimators when feasible. Check HonestDiD sensitivity
          instead of conditioning on a "clean" pre-trend p-value (Roth 2022).
```

### RCTs & Field Experiments
- Check baseline covariate balance across treatment arms (matching the randomization clustering/strata) and test for **differential attrition** before estimating treatment effects.
- Include randomization-strata fixed effects; report **ITT** as primary (and 2SLS **LATE** if compliance is imperfect).
- Cluster SEs at the unit of randomization; use wild cluster bootstrap or randomization inference when randomized clusters `G < 30`.

### Instrumental Variables
```text
Always report the explicit first stage, reduced form, and Olea-Pflueger effective F:
├── F_eff >= 100     → conventional 2SLS inference is reliable
├── 10 <= F_eff < 100 → report Anderson-Rubin CI (ivmodel) and/or tF CI (ivDiag)
└── F_eff < 10       → weak IV; do not interpret 2SLS causally without robust sets
```

### Regression Discontinuity
- Sharp or fuzzy via `rdrobust::rdrobust(y, x, c = cutoff[, fuzzy = d])` with MSE-optimal bandwidth and bias-corrected robust CIs (never pick bandwidth by eye).
- Pair with `rdplot`, density manipulation test (`rddensity`), covariate continuity checks at the cutoff, donut-hole check, and `[h/2, h, 2h]` bandwidth sensitivity table.

### Inference & Clustering
```text
Number of clusters G (clustered at treatment-assignment or sampling level):
├── G >= 50      → cluster-robust CR1 (vcov={"CRV1": "unit"} / cluster = ~unit)
├── 30 <= G < 50 → CR2 small-sample correction (clubSandwich::vcovCR)
└── G < 30       → wild cluster bootstrap (wildboottest / fwildclusterboot, B = 9999)
Multi-way clustering only when shocks genuinely correlate on both dimensions.
```

## 3. Honest Python ↔ R Routing

- **Default to Python** (`pyfixest`, `linearmodels`) for data pipelines, panel TWFE, `sunab` event studies, and panel IV with high-dimensional FE.
- **Call R via `Rscript` subprocess** when you need mature CRAN estimators without robust Python equivalents (`did`, `didimputation`, `DIDmultiplegt`, `HonestDiD`, `rdrobust`/`rddensity`, `ivDiag`/`ivmodel`, `clubSandwich`). Export clean `.json` / `.tex` outputs back to `results/` so Python orchestration and `/audit` stay unified.

## 4. Script-Locked Outputs & Provenance

- Start every cleaning and estimation script with a **Decisions Log header** (estimand, unit/keys, cluster level, cumulative filter Ns, and `[HUMAN: please confirm]` assumptions; see [references/data-discipline.md](references/data-discipline.md)).
- Export **both** publication-ready `booktabs` LaTeX tables (`pf.etable` / `fixest::etable` / `modelsummary`) **and** machine-readable locked summaries (`results/*.json`) with coefficient, SE, p-value, CI, N, baseline DV mean, and effect-size-as-%-of-mean so `/draft` and `/audit` verify exact number-to-text parity.

## Never

- Run plain TWFE as the sole estimator under staggered treatment timing.
- Treat first-stage `F > 10` as sufficient without checking effective F, AR, or `tF` inference.
- Use bare `lm()` for panel FE, cluster-robust CR1 with `G < 30`, or eyeball an RDD bandwidth.
- Include post-treatment variables as controls ("bad controls") or run unvalidated `m:m` merges.
- Mutate raw data, silently drop observations without logging N, commit PII, or hand-edit exported `.tex` tables and manuscript numbers.

*Distilled and adapted from CC0 patterns in [EconAgentSkills](https://github.com/JonasWeinert/EconAgentSkills) and DIME Analytics conventions, wired for `agent-lab` provenance and `/audit`.*
