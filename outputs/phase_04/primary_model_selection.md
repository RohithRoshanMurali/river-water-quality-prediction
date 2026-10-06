# Phase 4 Primary Model Selection

Status: **FROZEN — USER CONFIRMED**

Confirmed at: 2026-10-06T17:27:27.897439+05:30

Primary experiment: **EXP_004**

Primary model: **XGBoost baseline**

## Pooled out-of-fold performance

- MAE: 1.045241 mg/L
- RMSE: 1.472165 mg/L
- R²: 0.189065
- Spearman: 0.412301

## Selection rationale

EXP_004 ranks first on pooled MAE, RMSE and R². It shows
substantially less overfitting than the Random Forest baseline.
The limited nested XGBoost tuning experiment did not improve
outer-fold performance.

## Qualification

Predictive performance remains modest. This selection does not
constitute causal or final environmental interpretation.

The frozen target, five primary predictors, 8,324-row population,
276 stations and persisted station-grouped folds remain unchanged.
