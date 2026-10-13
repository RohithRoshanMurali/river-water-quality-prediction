# PHASE 5 HANDOFF

## Phase status

Phase:
Phase 5 — Model Evaluation, Error Analysis, Explainability, Robustness and Environmental Interpretation

Status:
CLOSED

Closure date:
2026-10-13

## Objective completed

Phase 5 evaluated the frozen EXP_004 XGBoost model using its
authoritative out-of-fold predictions, examined prediction errors
across environmental and monitoring contexts, interpreted the exact
full-data model with SHAP, completed all approved sensitivity
analyses, and produced a qualified environmental synthesis.

The primary model, predictors, population and station-grouped folds
were not retuned or reselected. Full-data training performance was
not presented as validation evidence.

## Frozen primary model and validation evidence

Primary model:
EXP_004 — XGBoost baseline

Estimator:
`xgboost.XGBRegressor`

Primary population:

- 8,324 station-days
- 276 monitoring stations
- Five frozen predictors
- Five persisted station-grouped validation folds
- Exactly one OOF prediction per row

Authoritative pooled OOF performance:

- MAE: 1.045241 mg/L
- RMSE: 1.472165 mg/L
- R²: 0.189065
- Spearman: 0.412301

All 30 frozen-model, population, alignment, fold and metric checks
passed. The primary model remained frozen throughout Phase 5.

## Error behaviour

Average signed bias is small at the pooled level, but this does not
mean that errors are uniformly small. The residual distribution is
heavy-tailed and the model reproduces substantially less variation
than is present in observed dissolved oxygen.

Key results:

- Mean residual, observed minus predicted: -0.022893 mg/L
- Median residual: 0.034320 mg/L
- Median absolute error: 0.747689 mg/L
- 95th percentile absolute error: 3.182127 mg/L
- Observed target SD: 1.634894 mg/L
- Predicted OOF SD: 0.774519 mg/L
- Predicted-to-observed SD ratio: 0.473743
- Observed range: 0.01–20.00 mg/L
- Predicted range: 1.986591–9.558361 mg/L

The compressed prediction range produces clear regression-to-the-mean
behaviour.

Prediction is strongest in the central observed range:

- 6.00 to <6.80 mg/L: MAE 0.525 mg/L
- 6.80 to <7.60 mg/L: MAE 0.533 mg/L

Prediction is much poorer in both tails:

- Phase 3 lower statistical tail: 359 rows, MAE 3.768 mg/L,
  RMSE 4.039 mg/L and 99.7% overprediction
- Phase 3 upper statistical tail: 138 rows, MAE 3.712 mg/L,
  RMSE 3.918 mg/L and 100% underprediction

Low-DO conditions are therefore systematically harder for the frozen
model and are usually predicted too high. High-DO conditions are also
poorly reproduced and are predicted too low.

No high-error observation was deleted. The top 1% error table contains
84 station-days from 28 stations; 68 are in the lower tail and 14 are
in the upper tail.

## Descriptive subgroup performance

Subgroup results are descriptive prediction summaries and do not
identify causal environmental effects.

Notable patterns include:

- Performance varies substantially among stations, with recurrent
  difficulty at several stations containing many low-DO observations.
- The 2020–2021 monitoring population has higher error than the
  2000–2019 population.
- Pre-monsoon observations have the largest seasonal MAE and RMSE.
- The missing drainage-region metadata group has high error, but this
  category is not an environmental region and includes repeated
  difficult stations.
- Monitoring-coverage groups do not show a simple monotonic error
  pattern.

Sparse groups and groups with few stations should not be interpreted
as stable environmental characteristics.

## SHAP model attribution

SHAP was calculated using the exact frozen EXP_004 full-data model and
all 8,324 rows. Additivity was verified against model output. These
results explain the fitted model; they are not validation metrics,
environmental effects or causal estimates.

Global mean absolute SHAP importance:

1. Total phosphorus: 31.9%
2. Water temperature: 26.4%
3. pH: 23.9%
4. Nitrite-N: 11.0%
5. Nitrate-N: 6.8%

The fitted model generally assigns:

- lower predicted DO contributions to higher temperature;
- lower predicted DO contributions to higher total phosphorus,
  especially beyond the lower concentration range;
- higher predicted DO contributions to higher pH across most of the
  observed range;
- nonlinear and context-dependent contributions to nitrite-N; and
- comparatively weak global contributions to nitrate-N.

The selected SHAP patterns broadly agree with the Phase 3 descriptive
associations. This concordance supports descriptive coherence but does
not establish mechanism or causation.

## Required robustness and sensitivity results

All approved SENS-01 through SENS-05 analyses used the existing
station folds and frozen EXP_004 parameters. No sensitivity analysis
retuned the model.

### SENS-01 — GRQA flagged-record exclusion

The conservative daily-level exclusion retained 5,241 rows and
229 stations. Refitting changed same-population performance only
negligibly:

- MAE difference: -0.000877 mg/L
- RMSE difference: +0.002357 mg/L
- R² difference: -0.003578

Lower errors in the retained population primarily reflect a major
population change rather than improvement from refitting.

### SENS-02 — Predeclared suspicious extremes

The predeclared rules excluded 149 station-days, retained all
276 stations, and preserved 98.2% of the primary population.
Same-population refitting produced only small changes:

- MAE difference: -0.006648 mg/L
- RMSE difference: -0.005973 mg/L
- R² difference: +0.007246

Extreme observations materially affect tail-error summaries but do
not explain the overall modest predictive performance.

### SENS-03 — pH method representation

A total of 5,610 station-days contained paired method-0 and in-situ
pH measurements. Method agreement was imperfect:

- Mean in-situ minus method-0 difference: -0.160 pH units
- Mean absolute method difference: 0.367 pH units
- 9.1% of paired days differed by more than 1.0 pH unit

Despite these measurement differences, same-population predictive
performance changed only slightly when either method-specific pH
representation replaced the combined daily median.

### SENS-04 — Temporal stability

Training only on 2000–2019 data produced nearly unchanged performance
when evaluated in 2000–2019, but transferred poorly to 2020–2021:

- Post-2020 MAE difference: +0.132585 mg/L
- Post-2020 RMSE difference: +0.167767 mg/L
- Post-2020 R² difference: -0.184339
- Post-2020 Spearman difference: -0.161904

Only 99 stations occur in both periods, while 45 stations occur only
in 2020–2021. The result demonstrates predictive temporal and
population-transfer instability; it does not identify its cause.

### SENS-05 — Secondary feature sets

All feature comparisons used identical rows within each variant and
reported their population changes.

Primary plus NH4N:

- 4,991 rows and 200 stations
- R² improvement: +0.046055
- RMSE improvement: 0.047921 mg/L

Primary plus COD:

- 4,303 rows and 204 stations
- R² improvement: +0.134522
- RMSE improvement: 0.144802 mg/L

Primary plus NH4N and COD:

- 3,455 rows and 173 stations
- R² improvement: +0.131389
- RMSE improvement: 0.150826 mg/L

NH4N provides modest additional predictive information. COD provides
a larger and fold-consistent improvement on its available population.
These variants cover only 41.5%–60.0% of primary rows and cannot be
treated as full-population replacements or causal evidence.

## Environmental interpretation

The frozen model captures a real but modest predictive signal at
previously unseen stations. Routine temperature, pH and nutrient
measurements explain only part of observed dissolved-oxygen
variability.

The strongest conclusions are:

- central-range observations are predicted considerably better than
  low- and high-DO extremes;
- low-DO observations are systematically overpredicted;
- predictions are strongly compressed toward the population centre;
- model reliance is concentrated in total phosphorus, temperature
  and pH;
- important fitted relationships are nonlinear;
- the modest overall conclusion is robust to flagged-record,
  suspicious-extreme and pH-method sensitivities;
- transfer to the 2020–2021 monitoring population is fragile; and
- COD and, more modestly, NH4N contain additional predictive
  information where they are available.

Potential missing information may include hydrology, flow, organic
loading, channel structure, weather, local pollution inputs and other
unmeasured station characteristics. These are mechanism hypotheses
only. Phase 5 did not test or establish any specific missing driver.

The pooled OOF R² of 0.189 should be interpreted as an important
predictive limitation, not as evidence that measured predictors are
environmentally unimportant.

## Authoritative Phase 5 artifacts

Notebook:

- `notebooks/phase_05_model_evaluation/01_model_evaluation_and_interpretation.ipynb`

Integrity and readiness:

- `outputs/phase_05/frozen_oof_validation_check.csv`
- `outputs/phase_05/phase_05_readiness_final.csv`

Error and subgroup evaluation:

- `outputs/phase_05/error_summary.csv`
- `outputs/phase_05/target_range_performance.csv`
- `outputs/phase_05/high_error_observations.csv`
- `outputs/phase_05/station_error_summary.csv`
- `outputs/phase_05/temporal_error_summary.csv`
- `outputs/phase_05/seasonal_error_summary.csv`
- `outputs/phase_05/drainage_region_error_summary.csv`
- `outputs/phase_05/monitoring_coverage_error_summary.csv`

Explainability:

- `outputs/phase_05/shap_values.csv`
- `outputs/phase_05/shap_global_importance.csv`
- `outputs/phase_05/shap_dependence_summary.csv`
- `outputs/phase_05/shap_nitrite_phosphorus_context_summary.csv`
- `outputs/phase_05/phase_03_shap_concordance.csv`

Robustness:

- `outputs/phase_05/robustness_summary.csv`
- `outputs/phase_05/sens_01_grqa_exclusion_summary.csv`
- `outputs/phase_05/sens_02_extreme_exclusion_summary.csv`
- `outputs/phase_05/sens_03_ph_method_agreement_summary.csv`
- `outputs/phase_05/sens_03_ph_method_model_comparison.csv`
- `outputs/phase_05/sens_04_temporal_stability_summary.csv`
- `outputs/phase_05/sens_05_secondary_feature_comparison.csv`

Environmental synthesis:

- `outputs/phase_05/environmental_interpretation_record.csv`

## Restart instructions for later work

1. Read this handoff and the Phase 4 frozen-model handoff.
2. Treat EXP_004 and its persisted OOF predictions as authoritative.
3. Do not replace OOF validation performance with full-data training
   performance.
4. Preserve the distinction between descriptive association,
   prediction, model attribution, mechanism hypothesis and causation.
5. Retain the documented population qualifications for every
   sensitivity and secondary feature set.
6. Do not delete difficult observations or reinterpret tail errors as
   data-cleaning failures without new evidence.
7. Do not reopen tuning or primary-model selection unless a genuine
   methodological error is demonstrated.
8. Begin Phase 6 only after explicit user instruction.

## Phase boundaries retained

Phase 5 did not retune EXP_004, regenerate folds, change the primary
feature set, use station ID as a predictor, delete high-error
observations, or make causal claims.

Phase 6 has not started.
