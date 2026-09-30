# PROJECT PROGRESS

## Current status

Current phase:
Phase 1 — Dataset Understanding & Audit (CLOSED)

Current task:
Phase 1 audit, scientific decisions and handoff completed.

Last completed task:
Phase 1 scientific decisions approved and Phase 1 handoff completed.

Next task:
Create the Phase 2 contract, work instructions and current task before constructing processed data.

## Phase status

Phase 0 — CLOSED
Phase 1 — CLOSED
Phase 2 — READY TO START
Phase 3 — NOT STARTED
Phase 4 — NOT STARTED
Phase 5 — NOT STARTED
Phase 6 — NOT STARTED

## Frozen decisions

Primary dataset:
GRQA v1.4

Source network:
GEMSTAT

Study region:
India

Unit of analysis:
Monitoring station × calendar date

Daily aggregation:
Parameter-wise median within station-date

Intended generalization:
Previously unseen monitoring stations

Primary validation philosophy:
Grouped validation by station

Diagnostic validation:
Random observation-level validation

Primary candidate target:
Dissolved Oxygen — CONFIRMED

Final temporal scope:
2000–2021

Primary predictors:
Temperature, pH, Nitrate-N, Nitrite-N, Total phosphorus

Secondary feature-set variants:
Ammonium-N, COD

QC and extreme-value treatment:
Retain observations and flags in the initial construction. Apply only approved sensitivity variants later.

Random seed:
42

Primary metrics:
MAE, RMSE, R²

## Important Phase 1 findings

- Candidate core dataset: 8,324 station-days
- Stations: 276
- Preferred temporal scope: 2000–2021
- 210 stations have at least 10 observations
- 133 stations have at least 20 observations
- 52 stations have at least 50 observations
- BOD5 has no usable overlap in the India/GEMSTAT subset
- NH4-N and COD remain secondary candidate predictors
- Random observation-level validation is expected to be optimistic relative to station-grouped validation
- Exact GEMSTAT + India filtering returned 647,458 raw parameter records
- DO passed the Phase 1 coverage audit and is confirmed as the target
- Core reconstruction reproduced 8,324 station-days across 276 stations
- The core plus NH4N and COD variant retained 3,455 station-days across 173 stations
- Detection-limit flags are blank in the selected subset
- All audited stations have usable coordinates, but drainage-region metadata are incomplete
- Monitoring composition changed materially during 2020–2021

## Required later sensitivity analyses

- flagged-record exclusion sensitivity
- predeclared suspicious-extreme sensitivity
- pH method sensitivity
- pre/post-2020 temporal stability sensitivity
- NH4N and COD secondary feature-set comparison

These analyses remain required but do not block Phase 1 closure.

## Phase 2 entry conditions

- create the Phase 2 work context before data construction
- follow the approved Phase 2 input requirements
- preserve station ID for grouping and exclude it from predictors
- retain QC flags and unusual values in the initial construction
- keep NH4N and COD as secondary variants
- record all filters, aggregation rules and exclusions

## Important artifact paths

- docs/phase_00_research_plan.md
- docs/handoffs/phase_00_handoff.md
- docs/handoffs/phase_01_handoff.md
- docs/data_registry.csv
- docs/artifact_registry.csv
- docs/decisions/decision_log.md
- notebooks/phase_01_dataset_understanding/01_dataset_audit.ipynb
- outputs/phase_01/phase_01_scientific_decisions_approved.md
- outputs/phase_01/phase_02_input_requirements_approved.csv
- outputs/phase_01/phase_01_required_sensitivity_register.csv
