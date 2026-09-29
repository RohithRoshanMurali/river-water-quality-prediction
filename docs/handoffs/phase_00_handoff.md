# PHASE 0 HANDOFF

## PHASE STATUS

Phase:
Phase 0 — Research Question, Dataset Selection & Study Design

Status:
CLOSED

## Primary dataset

GRQA v1.4

Source network:
GEMSTAT

Study region:
India

Preferred temporal scope:
2000–2021

## Candidate analysis dataset

8,324 station-days

276 stations

Stations with >=10 observations:
210

Stations with >=20 observations:
133

Stations with >=50 observations:
52

## Unit of analysis

One monitoring station × one calendar date.

Repeated same-day measurements are aggregated using the parameter-wise median.

## Primary candidate target

Dissolved Oxygen, mg/L

## Primary candidate predictors

- Temperature
- pH
- Nitrate-N
- Nitrite-N
- Total phosphorus

## Secondary candidate predictors

- Ammonium-N
- COD

## Intended generalization

Previously unseen GEMSTAT monitoring stations in India.

## Validation philosophy

Primary:
Grouped validation by station.

Diagnostic:
Random observation-level validation.

Possible robustness:
Drainage-region or basin holdout if metadata quality supports it.

## Primary research question

To what extent can dissolved oxygen concentrations in Indian rivers be predicted from routinely monitored physicochemical and nutrient variables, and how transferable are these relationships to previously unseen monitoring stations?

## Main leakage risks

- DO-derived variables such as DOSAT
- station identity as predictor
- random splitting across repeated station observations
- repeated station-date records
- derived nutrient combinations
- preprocessing before grouped validation
- feature selection before CV
- full-data scaling or imputation
- QC metadata as predictors
- coordinates allowing location memorization
- target-based water-quality classifications

## Known Phase 1 quality issues

- rare extreme DO values
- rare extreme temperature values
- rare extreme pH values
- high nitrate values
- high phosphorus values
- high nitrite values
- possible detection-limit issues
- incomplete drainage-region metadata
- strong increase in observations during 2020–2021

Do not automatically remove extreme observations.

## Frozen decisions

- GRQA v1.4
- GEMSTAT
- India
- multi-station study
- station × date unit
- daily median aggregation
- unseen-station generalization
- grouped station validation philosophy
- DO strongly preferred as target
- broad 2000–2021 scope
- WATERBASE / Europe as backup
- compact project scope

## Still provisional

- final target
- final feature set
- exact temporal window
- exact exclusions
- outlier treatment
- detection-limit treatment
- transformations
- imputation
- coordinates as predictors
- basin labels as predictors
- exact GroupKFold structure
- final models
- hyperparameters

## Phase 1 objective

Audit the selected GRQA-GEMSTAT India dataset directly and determine whether it is scientifically and technically suitable for final modelling.

## Phase 1 must inspect

- raw schema
- station/date uniqueness
- parameter availability
- missingness
- duplicates
- detection-limit flags
- GRQA outlier flags
- extreme observations
- station coverage
- station metadata
- basin metadata
- temporal coverage
- parameter consistency
- potential unit issues
- monitoring-network changes
- target distribution
- predictor distributions
- candidate feature-set viability

## Phase 1 must not assume

- every extreme value is erroneous
- 2000–2021 is automatically final
- all candidate predictors will survive
- NH4-N and COD belong in the primary feature set
- drainage regions are perfect basin labels
- random splitting is acceptable as primary validation
- outliers should be deleted
- coordinates should be predictors
- DO is final before quality audit
