# PHASE 4 HANDOFF

## Phase status

Phase:
Phase 4 — Baseline and Machine Learning Modelling

Status:
CLOSED

Closure date:
2026-10-06

## Objective completed

Phase 4 trained and compared baseline, linear and nonlinear regression
models on the frozen Phase 2 primary population. Every authoritative
performance estimate uses the persisted five-fold station-grouped
assignments. No random observation split was used.

The user wrote and ran the modelling notebook incrementally in Google
Colab. No target, predictor, population or fold definition was changed.

## Frozen modelling population

- 8,324 station-days
- 276 monitoring stations
- Target: dissolved oxygen, mg/L
- Predictors: water temperature, pH, nitrate-N, nitrite-N and total phosphorus
- Intended generalization: previously unseen monitoring stations
- Validation: persisted deterministic five-fold grouping by station

## Authoritative experiments

- EXP_001 — Training-fold mean baseline: MAE 1.157886, RMSE 1.635879, R² -0.001325, Spearman -0.006896
- EXP_002 — Standardized Linear Regression: MAE 1.081517, RMSE 1.563954, R² 0.084790, Spearman 0.362579
- EXP_003 — Random Forest baseline: MAE 1.048620, RMSE 1.480294, R² 0.180085, Spearman 0.415452
- EXP_004 — XGBoost baseline: MAE 1.045241, RMSE 1.472165, R² 0.189065, Spearman 0.412301
- EXP_005 — Nested-tuned XGBoost: MAE 1.046405, RMSE 1.474816, R² 0.186142, Spearman 0.408212

## Primary model

The user confirmed **EXP_004 — XGBoost baseline** as the primary model.

Its pooled OOF performance is:

- MAE: 1.045241 mg/L
- RMSE: 1.472165 mg/L
- R²: 0.189065
- Spearman: 0.412301

The model has the best pooled MAE, RMSE and R² among the authoritative
experiments. It also has substantially less overfitting than the
Random Forest baseline. Limited nested tuning did not improve its
outer-fold performance.

Predictive performance remains modest. Model selection does not imply
causation or final environmental interpretation.

## Model specification

EXP_004 uses `xgboost.XGBRegressor` with:

- 400 estimators
- learning rate 0.03
- maximum depth 3
- minimum child weight 5
- row subsampling 0.8
- feature subsampling 0.8
- L2 regularization 1.0
- histogram tree method
- random seed 42

No imputation, feature deletion, target transformation or predictor
transformation was applied. The float64 conversion was storage-only.

## Tuning decision

Limited nested tuning compared maximum depths 2, 3 and 4 using only
the persisted station folds. Depth 2 was selected within every outer
fold but slightly worsened pooled outer OOF performance. Further
tuning was stopped.

Ridge was not run because Linear Regression coefficients were stable
and there was no meaningful evidence that shrinkage was needed.

## Authoritative Phase 4 artifacts

- `notebooks/phase_04_modeling/01_baseline_and_machine_learning_modelling.ipynb`
- `outputs/phase_04/experiment_registry.csv`
- `outputs/phase_04/model_comparison.csv`
- `outputs/phase_04/modelling_decisions.md`
- `outputs/phase_04/primary_model_selection.json`
- `outputs/phase_04/primary_model_selection.md`
- `outputs/phase_04/phase_04_readiness_final.csv`
- `outputs/phase_04/experiments/EXP_001/` through `EXP_005/`
- `outputs/phase_04/primary_model/EXP_004_full_data_model.ubj`
- `outputs/phase_04/primary_model/training_record.json`

## Restart instructions for Phase 5

1. Read this handoff and the frozen primary-model selection.
2. Load the native EXP_004 full-data model and its training record.
3. Use the persisted EXP_004 OOF predictions for performance analysis.
4. Preserve the exact target, five predictors, population and folds.
5. Do not report full-data training performance as validation evidence.
6. Keep interpretation associational rather than causal.
7. Perform SHAP or other interpretation only within the later phase
   explicitly assigned to it.
8. Retain the approved flagged-record, extreme-value, pH-method,
   temporal-stability, NH4N and COD sensitivity requirements.

## Phase boundaries retained

Phase 4 did not perform SHAP, final environmental interpretation,
full robustness testing, target redefinition, feature deletion,
random observation-level validation or large hyperparameter searches.
