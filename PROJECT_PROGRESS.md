# PROJECT PROGRESS

## Current status

Current phase:
Phase 5 — Model Evaluation, Error Analysis, Explainability, Robustness and Environmental Interpretation (CLOSED)

Current task:
Phase 5 closure and handoff — COMPLETE

Last completed task:
Phase 5 final scientific audit, notebook validation and handoff — COMPLETE (PASS)

Next task:
Phase 6 — NOT STARTED. Begin only after explicit user instruction.

## Phase status

Phase 0 — CLOSED
Phase 1 — CLOSED
Phase 2 — CLOSED
Phase 3 — CLOSED
Phase 4 — CLOSED
Phase 5 — CLOSED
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

## Phase 5 sensitivity completion

All approved Phase 1 and Phase 2 sensitivity requirements were completed in Phase 5:

- GRQA flagged-record exclusion — COMPLETE
- predeclared suspicious-extreme exclusion — COMPLETE
- pH method sensitivity — COMPLETE
- pre/post-2020 temporal stability — COMPLETE
- exclusion of 2020–2021 from model training — COMPLETE
- NH4N secondary feature-set comparison — COMPLETE
- COD secondary feature-set comparison — COMPLETE
- NH4N plus COD secondary feature-set comparison — COMPLETE

Every refitted comparison retained the existing station folds and frozen EXP_004 parameters. Population and station changes were reported for all secondary feature sets.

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

## Phase 3 startup status

- Work context created under `docs/work_context/phase_03/`
- All authoritative Phase 2 startup inputs are present
- Persisted schemas, unique keys, row alignment and fold coverage remain valid
- `notebooks/phase_03_environmental_eda/` exists and contains no notebook yet
- `outputs/phase_03/` exists and contains no scientific outputs
- No conflicting Phase 3 artifacts were found
- Repository is ready for user-written and user-run Colab EDA

## Phase 3 completed work

### Part 1 — Dataset overview and target-distribution EDA

- Status: COMPLETE — PASS
- Frozen primary population confirmed at 8,324 station-days across 276 stations
- Target, predictor and metadata alignment confirmed through `row_id`
- Dataset overview and target summary persisted and read back successfully
- Target-distribution figure persisted as a valid PNG
- Findings distinguish observations from hypotheses and retain all unusual values
- Notebook contains no execution errors, model fitting, random splitting or SHAP analysis
- Required outputs:
  - `outputs/phase_03/part_01_dataset_overview.csv`
  - `outputs/phase_03/part_01_target_distribution_summary.csv`
  - `outputs/phase_03/part_01_target_distribution.png`
  - `outputs/phase_03/part_01_findings.md`

### Part 2 — Primary predictor distributions and data characteristics

- Status: COMPLETE — PASS
- Persisted matrix matches the five frozen primary predictor definitions exactly
- All 8,324 rows are aligned, complete and finite
- Predictor summary contains marginal statistics and statistical-tail diagnostics
- Figure shows both central distribution views and full observed ranges
- Findings retain every observation and defer preprocessing decisions
- Notebook contains no execution errors, model fitting, random splitting or SHAP analysis
- Required outputs:
  - `outputs/phase_03/part_02_predictor_distribution_summary.csv`
  - `outputs/phase_03/part_02_predictor_distributions.png`
  - `outputs/phase_03/part_02_findings.md`

### Part 3 — Station sampling coverage and dissolved-oxygen variation

- Status: COMPLETE — PASS
- Station summary contains 276 unique stations and reconciles to all 8,324 rows
- Station sampling ranges from 1 to 167 observations with strongly unequal coverage
- Part 1 lower and upper statistical tails reconcile to 359 and 138 observations
- Station IDs are retained only for descriptive grouping and audit
- Figure and findings preserve sparse stations and avoid causal station claims
- Notebook contains no execution errors, model fitting, random splitting or SHAP analysis
- Required outputs:
  - `outputs/phase_03/part_03_station_summary.csv`
  - `outputs/phase_03/part_03_station_coverage_and_target_variation.png`
  - `outputs/phase_03/part_03_findings.md`

### Part 4 — Annual temporal coverage and dissolved-oxygen structure

- Status: COMPLETE — PASS
- Annual summary covers every year from 2000 through 2021
- Station-day and equal-station-year views are reported separately
- Station-year table contains 1,354 unique keys and reconciles to all 8,324 rows
- Annual lower and upper statistical tails reconcile to 359 and 138 observations
- Findings document the 2020–2021 monitoring-regime change without causal attribution
- Notebook contains no execution errors, model fitting, trend testing, random splitting or SHAP analysis
- Required outputs:
  - `outputs/phase_03/part_04_annual_summary.csv`
  - `outputs/phase_03/part_04_station_year_summary.csv`
  - `outputs/phase_03/part_04_annual_target_and_coverage.png`
  - `outputs/phase_03/part_04_findings.md`

### Part 5 — Calendar-month and seasonal dissolved-oxygen structure

- Status: COMPLETE — PASS
- Monthly summary covers all 12 months and reconciles to all 8,324 rows
- All 264 possible year-month combinations are represented, with strongly unequal coverage
- Station-year-month table contains 6,125 unique keys
- Seasonal mapping follows the documented India Meteorological Department convention
- Seasonal summaries retain the all-India mapping limitation and avoid causal claims
- Notebook contains no execution errors, model fitting, random splitting or SHAP analysis
- Required outputs:
  - `outputs/phase_03/part_05_monthly_summary.csv`
  - `outputs/phase_03/part_05_station_year_month_summary.csv`
  - `outputs/phase_03/part_05_seasonal_summary.csv`
  - `outputs/phase_03/part_05_monthly_and_seasonal_structure.png`
  - `outputs/phase_03/part_05_findings.md`

### Part 6 — Supplementary drainage-region coverage and dissolved-oxygen differences

- Status: COMPLETE — PASS
- Summary contains 11 named drainage regions plus one explicit missing-metadata category
- Region totals reconcile to all 8,324 station-days and 276 stations
- Part 1 lower and upper statistical tails reconcile to 359 and 138 observations
- Missing drainage-region metadata remain explicit for 1,297 station-days from 43 stations
- Figure and findings qualify unequal station, row and temporal coverage and avoid causal regional claims
- Notebook contains 57 executed code cells with no execution errors, model fitting, random splitting or SHAP analysis
- Required outputs:
  - `outputs/phase_03/part_06_drainage_region_summary.csv`
  - `outputs/phase_03/part_06_drainage_region_variation.png`
  - `outputs/phase_03/part_06_findings.md`

### Part 7 — Predictor-target relationships and descriptive correlation structure

- Status: COMPLETE — PASS
- Predictor-target summary contains exactly the five frozen primary predictors with 8,324 paired observations each
- Pearson and Spearman matrices contain only the target and five frozen primary predictors and are complete and symmetric
- Descriptive quantile bins retain all 8,324 rows for every predictor and keep repeated values together
- Figure shows central-density and full-range views without altering persisted feature values
- Findings treat correlations as descriptive, retain nonlinear and tail uncertainty, and make no feature-selection decision
- Notebook contains 62 executed code cells with no execution errors, model fitting, random splitting, search or SHAP import
- Required outputs:
  - `outputs/phase_03/part_07_predictor_target_summary.csv`
  - `outputs/phase_03/part_07_correlation_matrix.csv`
  - `outputs/phase_03/part_07_predictor_target_relationships.png`
  - `outputs/phase_03/part_07_findings.md`

### Part 8 — Low-dissolved-oxygen conditions and environmental synthesis

- Status: COMPLETE — PASS
- Reuses the persisted Part 1 lower statistical fence of 3.60 mg/L without creating a new target definition or ecological class
- Predictor summary contains exactly the five frozen predictors and reconciles 359 lower-tail plus 7,965 remaining station-days to 8,324
- Predictor-bin table contains 49 tied-value-preserving bins and reconciles every predictor to 8,324 rows and 359 lower-tail observations
- Figure and findings integrate station, temporal, seasonal, regional and predictor contexts without causal or regulatory claims
- No observation was removed, transformed, capped or relabelled
- Notebook contains 68 executed code cells with no execution errors, model fitting, random splitting, search or SHAP import
- Frozen Phase 2 data, outputs, notebook and handoff show no Git changes
- Required outputs:
  - `outputs/phase_03/part_08_low_do_predictor_summary.csv`
  - `outputs/phase_03/part_08_low_do_prevalence_by_predictor_bin.csv`
  - `outputs/phase_03/part_08_low_do_conditions.png`
  - `outputs/phase_03/part_08_findings.md`

## Phase 3 closure

- Status: CLOSED — PASS
- Closure date: 2026-10-01
- Final readiness record: `outputs/phase_03/phase_03_readiness_final.csv`
- Handoff: `docs/handoffs/phase_03_handoff.md`
- All 13 scientific areas in the Phase 3 contract are addressed
- All Part 1–8 scientific artifacts are present, non-empty and internally consistent
- Eight PNG figures are valid
- The user-written notebook contains 68 executed code cells, zero unexecuted code cells and zero saved errors
- No prohibited modelling, feature selection, random splitting, tuning or SHAP work was performed
- Frozen Phase 2 artifacts remain unchanged
- Phase 4 has not started

## Phase 4 completed work

- Status: CLOSED — PASS
- Closure date: 2026-10-06
- Frozen primary population retained at 8,324 station-days and 276 stations
- Frozen target, five predictors and station-grouped folds retained unchanged
- EXP_001: training-fold mean baseline
- EXP_002: fold-standardized Linear Regression
- Ridge skipped because coefficient stability and generalization behaviour
  did not justify shrinkage
- EXP_003: Random Forest baseline
- EXP_004: XGBoost baseline
- EXP_005: limited nested XGBoost depth tuning
- Further tuning stopped because EXP_005 did not improve outer OOF performance
- User-confirmed primary model: EXP_004 — XGBoost baseline
- Primary pooled OOF MAE: 1.045241 mg/L
- Primary pooled OOF RMSE: 1.472165 mg/L
- Primary pooled OOF R²: 0.189065
- Primary pooled OOF Spearman: 0.412301
- Full-data primary model saved in native XGBoost format and reload-verified
- All nine final readiness checks passed
- Notebook contains no unexecuted saved code cells or saved errors
- No SHAP, final environmental interpretation, full robustness analysis,
  target change, predictor deletion or random observation split performed

### Authoritative Phase 4 paths

- `notebooks/phase_04_modeling/01_baseline_and_machine_learning_modelling.ipynb`
- `outputs/phase_04/experiment_registry.csv`
- `outputs/phase_04/model_comparison.csv`
- `outputs/phase_04/modelling_decisions.md`
- `outputs/phase_04/primary_model_selection.json`
- `outputs/phase_04/phase_04_readiness_final.csv`
- `outputs/phase_04/primary_model/EXP_004_full_data_model.ubj`
- `docs/handoffs/phase_04_handoff.md`

## Phase 5 completed work

### Part 1 — Frozen model and OOF integrity

- Status: COMPLETE — PASS
- EXP_004 identity, parameters, checksum and feature order verified
- Exactly one authoritative OOF prediction for each of 8,324 rows
- All 276 stations belong to exactly one persisted validation fold
- Pooled and fold-specific metrics reproduce Phase 4

### Part 2 — Error analysis

- Status: COMPLETE — PASS
- Pooled OOF MAE: 1.045241 mg/L
- Pooled OOF RMSE: 1.472165 mg/L
- Pooled OOF R²: 0.189065
- Predictions reproduce only 47.4% of the observed target standard deviation
- Central DO ranges are predicted substantially better than either tail
- The lower statistical tail contains 359 rows with MAE 3.768 mg/L
- The upper statistical tail contains 138 rows with MAE 3.712 mg/L
- No high-error observation was deleted

### Part 3 — Descriptive subgroup evaluation

- Status: COMPLETE — PASS
- Station, year, monitoring period, season, drainage-region and monitoring-coverage summaries persisted
- Subgroup results are explicitly descriptive rather than causal
- Sparse groups and incomplete drainage metadata remain qualified

### Part 4 — Frozen-model SHAP interpretation

- Status: COMPLETE — PASS
- SHAP calculated for all 8,324 rows and exactly five frozen predictors
- Additivity checked against frozen-model output
- Global reliance ranks total phosphorus, temperature and pH highest
- Selected dependence patterns document nonlinearity
- Phase 3 associations and Phase 5 model attributions are explicitly separated

### Part 5 — Required robustness and sensitivity

- Status: COMPLETE — PASS
- SENS-01 through SENS-05 completed using existing station folds
- GRQA, extreme-value and pH-method refitting effects are small on identical populations
- Pre-2020-only training transfers poorly to 2020–2021
- NH4N adds modest predictive information on its available population
- COD adds a larger fold-consistent improvement on its available population
- Secondary feature sets are not compared as though their populations were identical

### Part 6 — Environmental synthesis

- Status: COMPLETE — PASS
- The model captures real but modest unseen-station predictive signal
- Low-DO observations are systematically difficult and overpredicted
- High-DO observations are also poorly reproduced and underpredicted
- Predictions are compressed toward the population centre
- Observation, association, prediction, attribution, mechanism hypothesis and causation remain separated
- Possible missing drivers remain hypotheses rather than established explanations

## Phase 5 closure

- Status: CLOSED — PASS
- Closure date: 2026-10-13
- Final readiness record: `outputs/phase_05/phase_05_readiness_final.csv`
- Handoff: `docs/handoffs/phase_05_handoff.md`
- Notebook: `notebooks/phase_05_model_evaluation/01_model_evaluation_and_interpretation.ipynb`
- Ten final readiness checks passed
- Notebook contains one canonical file and zero saved error outputs
- EXP_004 remains frozen and unchanged
- Phase 6 has not started

