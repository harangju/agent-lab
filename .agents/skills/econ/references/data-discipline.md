# Empirical Data Discipline

Foundational patterns for cleaning, merging, validating, and logging empirical panels and experimental datasets in Python and R.

## 1. Decisions Log Script Header

Begin every cleaning or estimation script with a reviewable header block. Tag any agent-inferred choice with `[HUMAN: please confirm]` so the PI can audit substantive assumptions at a glance.

```python
"""
scripts/estimate_main.py
Purpose  : Main staggered DiD specification on outcome Y
Inputs   : data/processed/analysis_panel.parquet
Outputs  : results/main_estimates.json, paper/tables/table_main.tex
Estimand : ATT of treatment on Y
Unit/Key : (unit_id, period) — asserted unique & non-null
Cluster  : unit_id (treatment-assignment level)
Filters  : raw 14,012 -> drop missing(industry) 13,801 ->
           drop outcome.isna() 12,711 -> balanced_window 12,432
ASSUMPTIONS [HUMAN: please confirm]:
  - unit_id is stable across waves; reassigned units excluded.
  - Pre-treatment baseline covariates fixed at t = 0.
"""
```

## 2. ID Contract & Uniqueness Assertions

An identifier must be **unique**, **non-missing**, **immutable across waves**, and **type-stable** (never mix `"01234"` string IDs with `1234` integers). Assert after import, after every merge, and before saving:

```python
# Python
keys = ["unit_id", "period"]
assert df[keys].notna().all().all(), "Null values in panel keys"
assert df.duplicated(keys).sum() == 0, f"Duplicate keys: {df.duplicated(keys).sum()}"
```

```r
# R
stopifnot(!any(is.na(df$unit_id)), !any(is.na(df$period)))
stopifnot(!anyDuplicated(df[, c("unit_id", "period")]))
```

## 3. Merge-Cardinality Validation

Always declare cardinality (`1:1`, `m:1`, `1:m`) before merging and inspect non-matches. Reject `m:m` merges—aggregate one side to the target unit first.

```python
# Python (pandas)
def checked_merge(left, right, on, how="left", validate="1:1", label="merge"):
    out = left.merge(right, on=on, how=how, validate=validate, indicator=True)
    counts = out["_merge"].value_counts().to_dict()
    print(f"[{label}] validate={validate} | {counts}")
    if counts.get("left_only", 0) > 0 or counts.get("right_only", 0) > 0:
        # Stop or log explicitly according to PI policy
        print(f"  WARNING: unmatched rows in {label}: {counts}")
    return out.drop(columns="_merge")
```

```r
# R (dplyr)
library(dplyr)
stopifnot(!anyDuplicated(master$unit_id), !anyDuplicated(using$unit_id))
only_master <- anti_join(master, using, by = "unit_id")
only_using  <- anti_join(using, master, by = "unit_id")
message(sprintf("[merge] only_master=%d, only_using=%d", nrow(only_master), nrow(only_using)))
out <- left_join(master, using, by = "unit_id", relationship = "one-to-one")
stopifnot(!anyDuplicated(out$unit_id))
```

## 4. Cumulative Sample-Filter Logging

Every filter logs row count and unique-unit count before and after. Copy the funnel into the Decisions Log header and save it to `results/sample_funnel.json` when building a paper dataset.

```python
# Python
funnel = []

def log_filter(df, label, unit_col="unit_id"):
    rec = {"step": label, "n_rows": int(len(df)), "n_units": int(df[unit_col].nunique())}
    funnel.append(rec)
    print(f"[{label}] N = {rec['n_rows']:,}, units = {rec['n_units']:,}")
    return df

clean = (
    raw
    .pipe(log_filter, "raw")
    .query("period >= 2024").pipe(log_filter, "period >= 2024")
    .dropna(subset=["outcome"]).pipe(log_filter, "outcome non-missing")
)
```

```r
# R
log_filter <- function(df, label, unit_col = "unit_id") {
  message(sprintf("[%s] N = %d, units = %d",
                  label, nrow(df), dplyr::n_distinct(df[[unit_col]])))
  df
}
```

## 5. RCT / Field-Trial Balance & Attrition Checks

Run both before estimating treatment effects:

```python
# Python: balance + differential attrition with clustered/HC2 SEs via pyfixest
import pyfixest as pf

def rct_balance_and_attrition(df, treat_col, covariates, attrit_col=None, strata_col=None, cluster_col=None):
    fe = f" | {strata_col}" if strata_col else ""
    vcov = {"CRV1": cluster_col} if cluster_col else "HC2"
    rows = []
    targets = ([attrit_col] if attrit_col else []) + list(covariates)
    for col in targets:
        m = pf.feols(f"{col} ~ {treat_col}{fe}", data=df.dropna(subset=[col]), vcov=vcov)
        ctrl_mean = df.loc[df[treat_col] == 0, col].mean()
        rows.append({
            "variable": col,
            "is_attrition": col == attrit_col,
            "control_mean": float(ctrl_mean),
            "diff": float(m.coef().iloc[0]),
            "se": float(m.se().iloc[0]),
            "p_value": float(m.pvalue().iloc[0]),
            "n": int(m._N),
        })
    return rows
```

## 6. PII & Raw-Data Hygiene

- **Immutable raw:** Never write into `data/raw/`. Every cleaning step emits a new parquet/csv in `data/processed/` or `data/intermediate/`.
- **PII quarantine:** Names, emails, IDs linked to real identities, GPS, DOB, and small-cell quasi-identifiers stay encrypted/gitignored (`data/encrypted/`, `.env`, `*.dta` with PII). Analysis scripts read only de-identified keys.
- **Deterministic seeds & paths:** Set `rng = np.random.default_rng(20240101)` / `set.seed(20240101)` and resolve paths with `Path(__file__).resolve().parents[1]` or `here::here()`.
