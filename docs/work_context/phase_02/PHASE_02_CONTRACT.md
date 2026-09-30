# PHASE 2 CONTRACT

## Phase
Phase 2 — Data Preparation, Target Definition, Feature Definition & Validation Design

## Status
READY TO START

## Objective
Construct the authoritative analysis-ready dataset from the audited GRQA v1.4 GEMSTAT India data and freeze the target, feature definitions, leakage controls, and validation assignments required for downstream EDA and modelling.

## Authoritative upstream inputs
- PROJECT_MANIFEST.md
- PROJECT_PROGRESS.md
- docs/handoffs/phase_01_handoff.md
- outputs/phase_01/phase_02_input_requirements_approved.csv
- outputs/phase_01/phase_01_required_sensitivity_register.csv
- outputs/phase_01/phase_01_scientific_decisions_approved.md

## Frozen Phase 1 decisions

Dataset:
GRQA v1.4

Source:
GEMSTAT

Region:
India

Temporal scope:
2000–2021

Unit of analysis:
Monitoring station × calendar date

Aggregation:
Parameter-wise daily median

Target:
Dissolved Oxygen, mg/L

Primary predictors:
- TEMP
- pH
- NO3N
- NO2N
- TP

Secondary predictor variants:
- NH4N
- COD

Primary generalization:
Previously unseen monitoring stations

Validation philosophy:
Grouped by station

Station ID:
Retain for grouping, never use as a predictor

QC treatment:
Retain GRQA outlier flags initially

Extreme-value treatment:
Retain unusual observations initially

Detection limits:
Do not apply unsupported substitution rules

Drainage-region metadata:
Supplementary only

## Phase 2 scientific questions

1. Can the audited raw records be converted reproducibly into one valid station-date table?
2. What exact records enter the primary analysis dataset?
3. What target and predictor definitions are frozen for downstream analysis?
4. Are there any leakage risks remaining after construction?
5. What grouped validation structure should all downstream model comparisons use?
6. Can Phase 3 and Phase 4 restart directly from persisted Phase 2 artifacts?

## Required analyses

### 1. Construct filtered parameter tables
Filter exactly to:
- source == GEMSTAT
- site_country == India
- years 2000–2021

Retain only approved scientific and metadata fields.

### 2. Apply daily aggregation
For each parameter independently:

same station + same calendar date
→ median numeric value

Preserve aggregation metadata where available:
- raw observation count
- method-code count
- GRQA outlier-flag count
- detection-flag count

### 3. Construct primary station-day table
Target:
DO

Predictors:
TEMP
pH
NO3N
NO2N
TP

Expected provisional reference:
8,324 station-days
276 stations

Do not force the final result to match the Phase 1 reference if construction evidence differs.

### 4. Construct secondary feature variants
Primary + NH4N

Primary + COD

Primary + NH4N + COD

Preserve sample and station counts for each variant.

### 5. Freeze target definition
Document:
- target name
- unit
- source
- construction
- missingness
- retained QC metadata
- retained extreme observations

### 6. Freeze predictor definitions
For each predictor document:
- parameter
- unit
- source
- construction
- transformation status
- inclusion status
- leakage risk
- metadata retained

### 7. Leakage audit
Explicitly verify:
- target not in predictors
- no DO-derived variables
- station ID not used as predictor
- no full-dataset preprocessing learned before folds
- no duplicate station-date rows
- no cross-station leakage through identifiers
- no target-based classifications
- QC metadata not used as predictive variables
- no accidental many-to-many joins

### 8. Validation design
Create station-grouped validation assignments.

Primary philosophy:
GroupKFold by station

The exact number of folds must be justified based on station count and fold balance.

Persist assignments.

Random observation-level split is diagnostic only and should not replace grouped validation.

### 9. Persist Phase 2 datasets
Save authoritative downstream-ready artifacts in data/processed/.

Potential outputs:
- water_quality_analysis_ready.parquet
- station_metadata.csv
- target.csv
- primary_feature_matrix.parquet
- secondary_feature_matrix_nh4n.parquet
- secondary_feature_matrix_cod.parquet
- secondary_feature_matrix_nh4n_cod.parquet
- fold_assignments.csv

Exact filenames may be refined, but one authoritative identity must be maintained.

## Phase 2 prohibitions

Do not:
- train models
- compare algorithms
- tune hyperparameters
- run SHAP
- perform feature selection based on model performance
- delete unusual observations without approved evidence
- use station ID as a predictor
- silently change temporal scope
- silently change target
- silently change predictor hierarchy
- use random CV as the primary validation design
- overwrite raw files
- overwrite frozen Phase 1 artifacts

## Expected outputs

At minimum:

1. analysis-ready primary dataset
2. station metadata table
3. target table
4. primary feature matrix
5. secondary feature-set variants
6. fold assignments
7. leakage audit
8. target definition record
9. feature definition record
10. Phase 2 construction/build record

## Completion criteria

Phase 2 closes when:

- primary processed dataset exists
- target is frozen
- primary predictors are frozen
- secondary variants are defined
- station/date uniqueness is verified
- leakage audit passes
- validation assignments are persisted
- important schemas and counts are documented
- downstream notebooks can restart from saved artifacts
- PROJECT_MANIFEST.md is updated
- PROJECT_PROGRESS.md is updated
- artifact and data registries are updated
- docs/handoffs/phase_02_handoff.md is created

## Downstream dependency

Phase 3 must load persisted Phase 2 artifacts.

Phase 3 must not repeat raw-data cleaning unless a genuine Phase 2 error is discovered.
