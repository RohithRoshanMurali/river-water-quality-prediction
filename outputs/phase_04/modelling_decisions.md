# Phase 4 Modelling Decisions

Date: 2026-10-06

## Frozen scientific inputs

- Population: 8,324 station-days from 276 stations
- Target: dissolved oxygen (`dissolved_oxygen_mg_l`)
- Predictors: temperature_deg_c, ph, nitrate_n_mg_l, nitrite_n_mg_l, total_phosphorus_mg_l
- Validation: persisted deterministic five-fold grouping by station
- Primary metrics: MAE, RMSE and R²
- Secondary metric: pooled Spearman correlation

## Decisions

### Naive baseline

EXP_001 used the training-fold target mean. It provides the
authoritative no-skill reference. The optional median baseline was
not run because the mean baseline was sufficient for the primary
RMSE/R² comparison and the observed mean-median difference was
modest.

### Linear Regression

EXP_002 used fold-fitted standardization followed by ordinary Linear
Regression. It improved over the naive baseline without systematic
overfitting.

### Ridge

Ridge was not run. There were only five predictors, standardized
coefficients retained the same sign across all folds, coefficient
magnitudes were moderate, and Linear Regression showed no meaningful
overfitting. These results did not justify introducing and tuning a
shrinkage parameter.

### Random Forest

EXP_003 improved over Linear Regression but showed a large mean R²
generalization gap of
0.475056.

### XGBoost

EXP_004 achieved the best pooled MAE, RMSE and R² with substantially
less overfitting than Random Forest.

### Limited tuning

EXP_005 used a nested comparison of `max_depth` values 2, 3 and 4,
reusing only the persisted station folds. Depth 2 was selected inside
every outer fold, but its outer OOF performance was slightly worse
than EXP_004. No further tuning was justified.

### Primary-model decision

The user confirmed EXP_004 as the primary Phase 4 model. The
selection is frozen. Predictive performance remains modest and does
not support causal or final environmental interpretation.
