# R Econometrics Recipes (`fixest`, `did`, `didimputation`, `rdrobust`, `ivDiag`)

Canonical R templates for heterogeneity-robust DiD, weak-IV-robust inference, bias-corrected RDD, few-cluster inference, and locked JSON + LaTeX export. When running inside a Python-orchestrated project, invoke these scripts via `Rscript` and write `.json` and `.tex` artifacts into `results/` and `paper/tables/`.

## 1. Difference-in-Differences

### 1.1 Single-Shock TWFE & Sun-Abraham (`fixest`)
```r
library(fixest)

# Uniform shock
m_twfe <- feols(y ~ treat_post + controls | unit_id + period,
                data = df, cluster = ~unit_id)

# Staggered adoption — Sun & Abraham (2021)
# `cohort` = first treated period; Inf or NA for never-treated
m_sa <- feols(y ~ sunab(cohort, period) | unit_id + period,
              data = df, cluster = ~unit_id)
summary(m_sa, agg = "att")
summary(m_sa, agg = "cohort")
```

### 1.2 Callaway & Sant'Anna (`did`)
```r
library(did)
set.seed(20240101)

att <- att_gt(
  yname         = "y",
  tname         = "period",
  idname        = "unit_id",
  gname         = "cohort",          # 0 or NA for never-treated
  data          = df,
  control_group = "notyettreated",   # or "nevertreated"
  est_method    = "dr",              # doubly robust
  bstrap        = TRUE,
  cband         = TRUE
)
agg_simple  <- aggte(att, type = "simple")
agg_dynamic <- aggte(att, type = "dynamic", min_e = -5, max_e = 5)
```

### 1.3 Borusyak, Jaravel & Spiess Imputation (`didimputation`)
```r
library(didimputation)

est_bjs <- did_imputation(
  data    = df,
  yname   = "y",
  gname   = "cohort",
  tname   = "period",
  idname  = "unit_id",
  horizon = TRUE
)
```

### 1.4 Continuous / Reversible Treatment & HonestDiD Sensitivity
```r
# Continuous or switching treatment
library(DIDmultiplegt)
did_multiplegt(df, Y = "y", G = "unit_id", T = "period", D = "treatment",
               placebo = 3, dynamic = 5, brep = 200)

# Parallel-trends sensitivity (Roth 2022) — avoid pre-test conditioning
# library(HonestDiD)
# createSensitivityResults_relativeMagnitudes(betahat = ..., sigma = ..., numPrePeriods = ..., numPostPeriods = ...)
```

## 2. Instrumental Variables & Weak-IV-Robust Inference

```r
library(fixest)
library(ivmodel)
library(ivDiag)

# Panel IV with FE
iv <- feols(y ~ x_exog | unit_id + period | endog ~ z, data = df, cluster = ~unit_id)
summary(iv, stage = 1)
fitstat(iv, ~ ivf + ivwald)

# Anderson-Rubin confidence set (valid regardless of instrument strength)
mod_ar <- ivmodel(Y = df$y, D = df$endog, Z = as.matrix(df[, z_vars, drop = FALSE]),
                  X = as.matrix(df[, x_exog, drop = FALSE]))
AR.test(mod_ar, alpha = 0.05)

# Olea-Pflueger effective F + Lee et al. (2022) tF-adjusted CIs
iv_diag <- ivDiag(data = df, Y = "y", D = "endog", Z = z_vars,
                  controls = x_exog, cl = "unit_id")
```

## 3. Regression Discontinuity (`rdrobust` & `rddensity`)

```r
library(rdrobust)
library(rddensity)

# Main sharp RDD (add `fuzzy = df$treatment` for fuzzy RDD)
rd_main <- rdrobust(y = df$y, x = df$running, c = 0)
summary(rd_main)

# Density manipulation test at cutoff
dens <- rddensity(X = df$running, c = 0)
summary(dens)

# Bandwidth sensitivity: [h/2, h, 2h]
h_opt <- rd_main$bws[1, 1]
bw_sens <- lapply(c(h_opt / 2, h_opt, 2 * h_opt), function(h) {
  rdrobust(y = df$y, x = df$running, c = 0, h = h)
})
```
Always also run `rdrobust` on pre-determined covariates (placebo balance) and a donut-hole specification dropping observations immediately around the cutoff.

## 4. Few-Cluster Inference (`clubSandwich` & `fwildclusterboot`)

```r
# 30 <= G < 50: CR2 small-sample correction
library(clubSandwich)
coef_test(m_twfe, vcov = "CR2", cluster = df$cluster_id)

# G < 30: Wild cluster bootstrap
library(fwildclusterboot)
set.seed(20240101)
boot <- boottest(m_twfe, param = "treat_post", clustid = "cluster_id",
                 B = 9999, type = "rademacher")
summary(boot)
```

## 5. Locked JSON + `booktabs` LaTeX Table Export

```r
library(fixest)
library(modelsummary)
library(jsonlite)

dir.create("results", recursive = TRUE, showWarnings = FALSE)
dir.create("paper/tables", recursive = TRUE, showWarnings = FALSE)

# Script-exported LaTeX table (modelsummary works across fixest/did/rdrobust)
modelsummary(
  list("Baseline" = m1, "+ Controls" = m2, "+ Stratum x Period FE" = m3),
  output   = "paper/tables/table_main.tex",
  fmt      = 3,
  coef_map = c("treat_post" = "Treatment x Post"),
  gof_map  = c("nobs", "r.squared", "adj.r.squared"),
  stars    = c("*" = 0.10, "**" = 0.05, "***" = 0.01),
  notes    = "Cluster-robust SEs (unit level) in parentheses.",
  escape   = FALSE
)

# Locked JSON for /draft & /audit replication checks
ctrl_mean <- mean(df$y[df$treat_post == 0], na.rm = TRUE)
out <- list(
  control_mean = ctrl_mean,
  models = lapply(list(baseline = m1, controls = m2, stratum_period_fe = m3), function(m) {
    b <- unname(coef(m)["treat_post"])
    s <- unname(se(m)["treat_post"])
    list(coef = b, se = s, p_value = unname(pvalue(m)["treat_post"]),
         pct_of_control_mean = 100 * b / ctrl_mean, n = nobs(m))
  })
)
write_json(out, "results/main_estimates.json", auto_unbox = TRUE, pretty = TRUE)
```
