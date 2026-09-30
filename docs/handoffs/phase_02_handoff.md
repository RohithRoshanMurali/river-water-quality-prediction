# PHASE 2 HANDOFF

## Phase status

Phase:
Phase 2 — Data Preparation, Target Definition, Feature Definition & Validation Design

Status:
CLOSED

Closure date:
2026-09-30

## Objective completed

Phase 2 converted the audited GRQA v1.4 GEMSTAT India records into restart-safe station-date datasets, froze the target and predictor definitions, separated predictive variables from identifiers and diagnostics, completed the leakage audit, and persisted a five-fold station-grouped validation design.

No model was trained, compared or tuned. No SHAP analysis was run.

## Frozen study scope

- Dataset: GRQA v1.4
- Source network: GEMSTAT
- Country: India
- Temporal scope: 2000–2021
- Unit of analysis: monitoring station × calendar date
- Daily aggregation: parameter-specific median
- Target: dissolved oxygen, mg/L
- Primary predictors: TEMP, pH, NO3N, NO2N and TP
- Secondary predictors: NH4N and COD in prespecified variants
- Intended generalization: previously unseen monitoring stations
- Primary validation: five-fold GroupKFold by station

Station ID, calendar date, deterministic row ID, station metadata, units, source fields, QC flags, method fields and aggregation diagnostics are non-predictive.

## Construction summary

The Phase 2 notebook filtered every required parameter exactly to `source == GEMSTAT`, `site_country == India` and years 2000–2021. Repeated station-date observations were aggregated independently by parameter using the median.

The workflow retained raw observation counts, distinct-value counts, method-code counts, GRQA outlier-flag counts, detection-flag counts, station metadata and source provenance. Unusual observations and GRQA flags were retained. No unsupported detection-limit substitution was applied.

Eight parameter-specific daily tables were created for DO, TEMP, pH, NO3N, NO2N, TP, NH4N and COD. Every table passed schema, date, value, unit, aggregation, count-reconciliation, station-date uniqueness and persisted read-back checks.

## Authoritative populations

Primary:

- 8,324 station-days
- 276 stations
- 2000-01-01 through 2021-12-07
- DO + TEMP + pH + NO3N + NO2N + TP

Primary plus NH4N:

- 4,991 station-days
- 200 stations
- 59.96% of primary rows
- 72.46% of primary stations

Primary plus COD:

- 4,303 station-days
- 204 stations
- 51.69% of primary rows
- 73.91% of primary stations

Primary plus NH4N and COD:

- 3,455 station-days
- 173 stations
- 41.51% of primary rows
- 62.68% of primary stations

All four populations exactly reproduce the Phase 1 provisional references.

## Authoritative processed data

- `data/processed/water_quality_analysis_ready.parquet`
- `data/processed/station_metadata.csv`
- `data/processed/target.csv`
- `data/processed/primary_feature_matrix.parquet`
- `data/processed/secondary_feature_matrix_nh4n.parquet`
- `data/processed/secondary_feature_matrix_cod.parquet`
- `data/processed/secondary_feature_matrix_nh4n_cod.parquet`
- `data/processed/fold_assignments.csv`
- `data/processed/station_fold_assignments.csv`

The analysis-ready table retains construction and QC diagnostics for audit. Downstream predictive work must use the dedicated feature matrices rather than treating every analysis-ready column as a predictor.

## Frozen definitions and leakage controls

Target definition:

`outputs/phase_02/target_definition.csv`

Feature definitions:

`outputs/phase_02/feature_definitions.csv`

Leakage audit:

`outputs/phase_02/leakage_audit.csv`

All 12 leakage checks passed. The target and all identifier, date, metadata, QC, method, source, unit and aggregation-diagnostic fields are excluded from feature matrices. No imputation, scaling, normalization, encoding or target-derived classification was applied.

## Validation design

The authoritative design is deterministic five-fold GroupKFold by `site_id`.

- 8,324 row assignments
- 276 stations
- 1,664–1,665 validation rows per fold
- 55–56 validation stations per fold
- zero station overlap between training and validation within every fold
- target values not used to assign or balance folds

Secondary feature subsets inherit the primary station mapping. They do not receive independently generated folds.

Important records:

- `outputs/phase_02/validation_design.csv`
- `outputs/phase_02/fold_balance_summary.csv`
- `outputs/phase_02/fold_assignment_validation.csv`

## Restart instructions

Phase 3 and later work must restart from persisted Phase 2 artifacts.

1. Load `station_metadata.csv` for row ID, station ID, calendar date and descriptive station metadata.
2. Load `target.csv` using `row_id` as the alignment key.
3. Load the appropriate persisted feature matrix. Its `row_id` index identifies the matching target rows.
4. Load `fold_assignments.csv` and join by `row_id` for the authoritative validation fold.
5. Use `station_fold_assignments.csv` when station-level fold lookup is required.
6. Do not repeat raw-data cleaning or reconstruct folds unless a genuine Phase 2 error is discovered and documented.

## Required later sensitivity analyses

The following approved analyses remain required:

- exclusion of GRQA-flagged records;
- predeclared suspicious-extreme sensitivity;
- pH method sensitivity;
- pre/post-2020 temporal stability, including an exclusion variant for 2020–2021;
- NH4N and COD comparisons that report performance and population changes.

Detection-limit information remains unavailable in the selected subset. Drainage-region metadata remain incomplete and supplementary.

## Downstream constraints

Phase 3 must load the persisted Phase 2 artifacts and preserve the frozen target, predictor hierarchy, row alignment and station-grouped validation design.

Do not use station ID, date, row ID, fold ID, metadata or construction diagnostics as predictors. Do not replace grouped validation with a random observation-level split.

## Phase 2 completion evidence

- `outputs/phase_02/phase_02_part1_build_record.md`
- `outputs/phase_02/phase_02_part2_build_record.md`
- `outputs/phase_02/phase_02_part3_build_record.md`
- `outputs/phase_02/phase_02_part4_build_record.md`
- `outputs/phase_02/phase_02_part5_build_record.md`
- `outputs/phase_02/authoritative_artifact_validation.csv`
- `outputs/phase_02/phase_02_readiness_final.csv`
- `notebooks/phase_02_data_preparation/01_build_analysis_ready_dataset.ipynb`

All Phase 2 completion criteria are satisfied. Phase 3 may begin after its work context and narrowly scoped first task are created.
