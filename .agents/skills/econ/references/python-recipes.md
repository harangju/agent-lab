# Python Econometrics Recipes (`pyfixest` & `linearmodels`)

Canonical templates for panel regressions, event studies, IV, wild cluster bootstrap, and locked JSON + LaTeX export in Python (`pandas`, `pyarrow`, `pyfixest`, `linearmodels`, `wildboottest`).

## 1. `pyfixest` (Default for Panel FE, Event Studies & Panel IV)

### 1.1 Single-Shock TWFE & Multi-Way Clustering
```python
import pyfixest as pf

m_unit = pf.feols(
    "outcome ~ treat_post + controls | unit_id + period",
    data=df,
    vcov={"CRV1": "unit_id"},
)
m_twoway = pf.feols(
    "outcome ~ treat_post + controls | unit_id + period",
    data=df,
    vcov={"CRV1": ["unit_id", "period"]},
)
```

### 1.2 Sun-Abraham Event Study (Staggered Adoption)
```python
# `cohort` = first treatment period; np.inf for never-treated units
m_sa = pf.feols(
    "outcome ~ sunab(cohort, period) | unit_id + period",
    data=df,
    vcov={"CRV1": "unit_id"},
)
pf.iplot(m_sa, ref_line=-1)
```
*Note:* For Callaway-Sant'Anna, BJS imputation, `HonestDiD`, or continuous/reversible DiD (`DIDmultiplegt`), run the R recipe in [r-recipes.md](r-recipes.md) via `Rscript` subprocess and ingest its locked JSON/TeX outputs.

### 1.3 Panel IV with High-Dimensional FE
```python
m_iv = pf.feols(
    "outcome ~ x_exog | unit_id + period | endog ~ z",
    data=df,
    vcov={"CRV1": "unit_id"},
)
print(m_iv.summary())
```

### 1.4 Wild Cluster Bootstrap (`G < 30` clusters)
```python
import wildboottest as wb

wbt = wb.wildboottest(
    model=m_unit,
    param="treat_post",
    cluster=df["cluster_id"],
    B=9999,
    weights_type="rademacher",
    seed=20240101,
)
```

## 2. `linearmodels` (Textbook Panel Models & Cross-Section 2SLS)

Always set and assert the MultiIndex `(unit_id, period)` before fitting.

```python
from linearmodels.panel import PanelOLS, FirstDifferenceOLS
from linearmodels.iv import IV2SLS

df_idx = df.set_index(["unit_id", "period"])
assert df_idx.index.is_unique

res_fe = PanelOLS.from_formula(
    "outcome ~ 1 + treat_post + controls + EntityEffects + TimeEffects",
    data=df_idx,
).fit(cov_type="clustered", cluster_entity=True)

res_iv = IV2SLS.from_formula(
    "outcome ~ 1 + x_exog + [endog ~ z]",
    data=df,
).fit(cov_type="clustered", clusters=df["cluster_id"])
print(res_iv.first_stage)  # Kleibergen-Paap rk Wald F; use R ivDiag for Olea-Pflueger F / AR / tF
```

## 3. Exporting Locked JSON + `booktabs` LaTeX Tables

Always emit both a locked `results/*.json` (for `/draft` and `/audit` verification) and the `.tex` table from the same fitted objects—never mix `pyfixest` and `linearmodels` columns in one table.

```python
import json
from pathlib import Path
import pyfixest as pf

RESULTS = Path("results")
TABLES = Path("paper/tables")
RESULTS.mkdir(parents=True, exist_ok=True)
TABLES.mkdir(parents=True, exist_ok=True)

m1 = pf.feols("y ~ treat_post | unit_id + period", data=df, vcov={"CRV1": "unit_id"})
m2 = pf.feols("y ~ treat_post + x1 + x2 | unit_id + period", data=df, vcov={"CRV1": "unit_id"})
m3 = pf.feols("y ~ treat_post + x1 + x2 | unit_id + period + stratum^period", data=df, vcov={"CRV1": "unit_id"})

# 1. Script-exported LaTeX table
pf.etable(
    [m1, m2, m3],
    type="tex",
    file_name=str(TABLES / "table_main.tex"),
    keep=["treat_post"],
    coef_fmt="b (se)",
    notes="Cluster-robust SEs (unit level) in parentheses.",
)

# 2. Locked JSON for provenance checks (/audit, /draft)
ctrl_mean = float(df.loc[df["treat_post"] == 0, "y"].mean())
summary = {
    "control_mean": ctrl_mean,
    "models": {
        name: {
            "coef": float(m.coef()["treat_post"]),
            "se": float(m.se()["treat_post"]),
            "p_value": float(m.pvalue()["treat_post"]),
            "pct_of_control_mean": float(100.0 * m.coef()["treat_post"] / ctrl_mean),
            "n": int(m._N),
            "r2_within": float(m._r2_within) if hasattr(m, "_r2_within") else None,
        }
        for name, m in [("baseline", m1), ("controls", m2), ("stratum_period_fe", m3)]
    },
}
(RESULTS / "main_estimates.json").write_text(json.dumps(summary, indent=2) + "\n")
```
