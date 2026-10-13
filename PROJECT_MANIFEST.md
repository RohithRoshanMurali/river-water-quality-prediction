# PROJECT MANIFEST

Project: River Water Quality Prediction

Repository root:
`/content/drive/MyDrive/My_Projects/Repositories/river-water-quality-prediction`

Current phase:
Phase 5 — Model Evaluation, Error Analysis, Explainability, Robustness and Environmental Interpretation (CLOSED)

Phase 2 status:
CLOSED

Phase 3 status:
CLOSED

Phase 4 status:
CLOSED

Phase 5 status:
CLOSED

Completed Phase 2 notebook:
`notebooks/phase_02_data_preparation/01_build_analysis_ready_dataset.ipynb`

Completed Phase 3 notebook:
`notebooks/phase_03_environmental_eda/01_environmental_eda.ipynb`

Completed Phase 4 notebook:
`notebooks/phase_04_modeling/01_baseline_and_machine_learning_modelling.ipynb`

Completed Phase 5 notebook:
`notebooks/phase_05_model_evaluation/01_model_evaluation_and_interpretation.ipynb`

Primary dataset:
GRQA v1.4

Source network:
GEMSTAT

Study region:
India

Temporal scope:
2000–2021

Unit of analysis:
Monitoring station × calendar date

Daily aggregation:
Parameter-wise median within station-date

Primary target:
Dissolved Oxygen, mg/L

Primary predictors:

- Temperature
- pH
- Nitrate-N
- Nitrite-N
- Total phosphorus

Secondary feature-set variants:

- Ammonium-N
- COD

Intended generalization:
Previously unseen GEMSTAT monitoring stations in India

Validation design:

- Primary: deterministic five-fold GroupKFold by monitoring station
- Station ID is retained for grouping and excluded from predictors
- Random observation-level splitting is diagnostic only and is not the primary design

Primary metrics:

- MAE
- RMSE
- R²

Secondary metric:
Spearman correlation if scientifically useful

Random seed:
42

## Authoritative Phase 2 population

- Primary: 8,324 station-days across 276 stations
- Primary + NH4N: 4,991 station-days across 200 stations
- Primary + COD: 4,303 station-days across 204 stations
- Primary + NH4N + COD: 3,455 station-days across 173 stations

## Authoritative Phase 2 datasets

- `data/processed/water_quality_analysis_ready.parquet`
- `data/processed/station_metadata.csv`
- `data/processed/target.csv`
- `data/processed/primary_feature_matrix.parquet`
- `data/processed/secondary_feature_matrix_nh4n.parquet`
- `data/processed/secondary_feature_matrix_cod.parquet`
- `data/processed/secondary_feature_matrix_nh4n_cod.parquet`
- `data/processed/fold_assignments.csv`
- `data/processed/station_fold_assignments.csv`

## Current frozen artifacts

- `docs/phase_00_research_plan.md`
- `docs/handoffs/phase_00_handoff.md`
- `docs/decisions/decision_log.md`
- `docs/handoffs/phase_01_handoff.md`
- `outputs/phase_01/phase_01_scientific_decisions_approved.md`
- `outputs/phase_01/phase_02_input_requirements_approved.csv`
- `outputs/phase_02/target_definition.csv`
- `outputs/phase_02/feature_definitions.csv`
- `outputs/phase_02/leakage_audit.csv`
- `outputs/phase_02/validation_design.csv`
- `outputs/phase_02/phase_02_readiness_final.csv`
- `docs/handoffs/phase_02_handoff.md`
- `outputs/phase_03/phase_03_readiness_final.csv`
- `docs/handoffs/phase_03_handoff.md`
- `notebooks/phase_03_environmental_eda/01_environmental_eda.ipynb`
- `outputs/phase_04/experiment_registry.csv`
- `outputs/phase_04/model_comparison.csv`
- `outputs/phase_04/primary_model_selection.json`
- `outputs/phase_04/phase_04_readiness_final.csv`
- `docs/handoffs/phase_04_handoff.md`
- `notebooks/phase_04_modeling/01_baseline_and_machine_learning_modelling.ipynb`
- `outputs/phase_05/frozen_oof_validation_check.csv`
- `outputs/phase_05/phase_05_readiness_final.csv`
- `outputs/phase_05/robustness_summary.csv`
- `outputs/phase_05/environmental_interpretation_record.csv`
- `docs/handoffs/phase_05_handoff.md`
- `notebooks/phase_05_model_evaluation/01_model_evaluation_and_interpretation.ipynb`

Last completed phase:
Phase 5 — Model Evaluation, Error Analysis, Explainability, Robustness and Environmental Interpretation

Current task:
Phase 5 closure and handoff — COMPLETE

Next task:
Phase 6 — NOT STARTED. Begin only after explicit user instruction.

## Authoritative Phase 4 result

- Five experiments completed and persisted: EXP_001 through EXP_005
- Primary model: EXP_004 — XGBoost baseline
- Pooled OOF MAE: 1.045241 mg/L
- Pooled OOF RMSE: 1.472165 mg/L
- Pooled OOF R²: 0.189065
- Pooled OOF Spearman: 0.412301
- Primary selection frozen after explicit user confirmation
- Full-data native XGBoost model saved and reload-verified
- No SHAP or final environmental interpretation performed

## Authoritative Phase 5 result

Closure date:
2026-10-13

Frozen primary model:
EXP_004 — XGBoost baseline

Authoritative unseen-station OOF performance:

- MAE: 1.045241 mg/L
- RMSE: 1.472165 mg/L
- R²: 0.189065
- Spearman: 0.412301

Primary evaluation findings:

- Predictions reproduce 47.4% of the observed dissolved-oxygen standard deviation.
- Central observed DO ranges are predicted substantially better than either tail.
- The 359-row lower statistical tail has MAE 3.768 mg/L and is almost always overpredicted.
- The 138-row upper statistical tail has MAE 3.712 mg/L and is always underpredicted.
- Total phosphorus, temperature and pH have the largest global SHAP importance for the fitted model.
- SHAP results are model attributions, not causal environmental effects.
- All approved SENS-01 through SENS-05 analyses are complete.
- Pre-2020-only training transfers poorly to the 2020–2021 monitoring population.
- COD and NH4N add predictive information on reduced-coverage populations.

Final Phase 5 readiness:

- Ten final readiness checks passed.
- One canonical Phase 5 notebook is preserved with zero saved error outputs.
- EXP_004 remains frozen and unchanged.
- No fold was regenerated and no Phase 5 tuning was performed.

## Known limitations after Phase 5

- Overall unseen-station performance remains modest.
- Predictions are compressed toward the population centre.
- Low- and high-DO extremes are poorly reproduced.
- Predictive performance varies across stations, periods and environmental contexts.
- Temporal transfer to the expanded 2020–2021 monitoring population is fragile.
- Drainage-region metadata remain incomplete and supplementary.
- Secondary NH4N and COD feature sets cover smaller and different populations.
- Detection-limit information is unavailable in the selected subset.
- Hydrology, flow, organic loading, channel structure, weather, local pollution inputs and other station characteristics were not jointly tested.
- No specific missing driver or causal mechanism has been established.

Phase 6 and later work must load persisted Phase 2 through Phase 5 artifacts and must not repeat raw-data cleaning, fold construction, model selection or tuning unless a genuine methodological error is discovered and documented.
