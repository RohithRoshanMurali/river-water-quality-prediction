# PROJECT PROGRESS

## Current status

Current phase:
Phase 1 — Dataset Understanding & Audit

Current task:
Set up Phase 1 environment and audit the selected GRQA-GEMSTAT India dataset.

Last completed task:
Phase 0 dataset selection and study design completed.

Next task:
Create and run the Phase 1 dataset audit notebook.

## Phase status

Phase 0 — CLOSED
Phase 1 — READY TO START
Phase 2 — NOT STARTED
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
Dissolved Oxygen

Random seed:
42

Primary metrics:
MAE, RMSE, R²

## Important Phase 0 findings

- Candidate core dataset: 8,324 station-days
- Stations: 276
- Preferred temporal scope: 2000–2021
- 210 stations have at least 10 observations
- 133 stations have at least 20 observations
- 52 stations have at least 50 observations
- BOD5 has no usable overlap in the India/GEMSTAT subset
- NH4-N and COD remain secondary candidate predictors
- Random observation-level validation is expected to be optimistic relative to station-grouped validation

## Known limitations

- Final target not yet frozen
- Final predictors not yet frozen
- Exact temporal window not yet frozen
- Outlier treatment unresolved
- Detection-limit treatment unresolved
- Drainage-region metadata incomplete
- 2020–2021 monitoring expansion requires investigation

## Open questions

- Does DO pass the full Phase 1 quality audit?
- Should the full 2000–2021 period be retained?
- Which candidate predictors have sufficient completeness?
- Should NH4-N and COD form a secondary richer feature set?
- How should detection-limit and QC flags be handled?
- Are drainage regions reliable enough for robustness analysis?

## Important artifact paths

- docs/phase_00_research_plan.md
- docs/handoffs/phase_00_handoff.md
- docs/data_registry.csv
- docs/artifact_registry.csv
- docs/decisions/decision_log.md
