# PROJECT MANIFEST

Project: River Water Quality Prediction

Repository root:
`/content/drive/MyDrive/My_Projects/Repositories/river-water-quality-prediction`

Current phase:
Phase 4 — Baseline and Machine Learning Modelling (CLOSED)

Phase 2 status:
CLOSED

Phase 3 status:
CLOSED

Phase 4 status:
CLOSED

Completed Phase 2 notebook:
`notebooks/phase_02_data_preparation/01_build_analysis_ready_dataset.ipynb`

Completed Phase 3 notebook:
`notebooks/phase_03_environmental_eda/01_environmental_eda.ipynb`

Completed Phase 4 notebook:
`notebooks/phase_04_modeling/01_baseline_and_machine_learning_modelling.ipynb`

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

Last completed phase:
Phase 4 — Baseline and Machine Learning Modelling

Current task:
Phase 4 closure and handoff — COMPLETE

Next task:
Phase 5 — Model Evaluation and Interpretation — NOT STARTED. Begin only after explicit user instruction.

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

## Known limitations and required later analyses

- Detection-limit information is unavailable in the selected subset.
- GRQA flagged-record sensitivity remains required.
- Predeclared suspicious-extreme sensitivity remains required.
- pH method sensitivity remains required.
- Pre/post-2020 temporal stability sensitivity remains required.
- NH4N and COD comparisons must report performance and population changes.
- Drainage-region metadata remain incomplete and supplementary.

Phase 5 and later work must load persisted Phase 2 artifacts and must not repeat raw-data cleaning unless a genuine Phase 2 error is discovered and documented.
