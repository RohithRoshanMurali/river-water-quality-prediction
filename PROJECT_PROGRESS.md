# PROJECT PROGRESS

## Current status

Current phase:
Phase 2 — Data Preparation, Target Definition, Feature Definition & Validation Design (CLOSED)

Current task:
Phase 2 closure audit, repository synchronization and handoff completed.

Last completed task:
Five-fold station-grouped validation assignments validated and Phase 2 closed.

Next task:
Create the Phase 3 work context and first narrowly scoped exploratory-data-analysis task.

## Phase status

Phase 0 — CLOSED
Phase 1 — CLOSED
Phase 2 — CLOSED
Phase 3 — READY TO START
Phase 4 — NOT STARTED
Phase 5 — NOT STARTED
Phase 6 — NOT STARTED

## Frozen scientific state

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
Temperature, pH, Nitrate-N, Nitrite-N, Total phosphorus

Secondary feature-set variants:
Ammonium-N, COD

QC and extreme-value treatment:
Observations, unusual values and GRQA flags are retained in the authoritative construction. Approved sensitivity variants remain required later.

Primary validation design:
Deterministic five-fold GroupKFold by monitoring station

Primary metrics:
MAE, RMSE, R²

Random seed:
42

## Phase 2 completed outputs

- Primary analysis-ready population: 8,324 station-days across 276 stations
- Primary + NH4N: 4,991 station-days across 200 stations
- Primary + COD: 4,303 station-days across 204 stations
- Primary + NH4N + COD: 3,455 station-days across 173 stations
- Target and predictor definitions frozen
- Twelve-check leakage audit passed
- Five grouped folds persisted for all primary rows and stations
- Fold size: 1,664–1,665 rows and 55–56 stations per validation fold
- Target, metadata and four feature matrices persisted and read-back validated
- No modelling, feature selection, tuning or SHAP performed

## Required later sensitivity analyses

- flagged-record exclusion sensitivity
- predeclared suspicious-extreme sensitivity
- pH method sensitivity
- pre/post-2020 temporal stability sensitivity
- NH4N and COD secondary feature-set comparison with population reporting

## Phase 3 entry conditions

- load persisted Phase 2 datasets rather than rebuilding raw cleaning;
- align data through `row_id`;
- preserve the frozen target and predictor hierarchy;
- use the persisted station-grouped fold assignments for downstream comparisons;
- keep identifiers, dates, metadata, QC fields and diagnostics out of predictive matrices;
- do not silently alter the primary population or validation design.

## Important Phase 2 artifact paths

- `notebooks/phase_02_data_preparation/01_build_analysis_ready_dataset.ipynb`
- `data/processed/water_quality_analysis_ready.parquet`
- `data/processed/station_metadata.csv`
- `data/processed/target.csv`
- `data/processed/primary_feature_matrix.parquet`
- `data/processed/secondary_feature_matrix_nh4n.parquet`
- `data/processed/secondary_feature_matrix_cod.parquet`
- `data/processed/secondary_feature_matrix_nh4n_cod.parquet`
- `data/processed/fold_assignments.csv`
- `outputs/phase_02/target_definition.csv`
- `outputs/phase_02/feature_definitions.csv`
- `outputs/phase_02/leakage_audit.csv`
- `outputs/phase_02/validation_design.csv`
- `outputs/phase_02/phase_02_readiness_final.csv`
- `docs/handoffs/phase_02_handoff.md`

Phase 3 is ready to start after its work context and current task are created.
