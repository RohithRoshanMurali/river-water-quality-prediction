# CURRENT TASK

## Previous task completed

Task:
Phase 2 scientific construction — Part 5: station-grouped validation assignments

Status:
COMPLETE — PASS

Completion date:
2026-09-30

Validated evidence:

- five deterministic GroupKFold assignments exist for all 8,324 primary rows and 276 stations;
- every row has exactly one fold ID from 0 through 4;
- every station belongs to exactly one fold and station overlap is zero;
- primary folds contain 1,664–1,665 rows and 55–56 stations each;
- row and station imbalance ratios are approximately 1.001 and 1.018;
- row-ID, station-ID, target and primary-feature alignment checks passed;
- the primary station mapping transfers completely to all secondary variants;
- no secondary row or station lacks an assignment;
- target diagnostics were reported but target values were not used to assign folds;
- station ID, row ID and fold ID remain absent from feature columns;
- protected Part 4 inputs remained unchanged;
- persisted assignment read-back checks passed;
- the executed notebook contains no error outputs and reports Part 5 PASS;
- no model was trained or evaluated.

Authoritative Part 5 records:

- `data/processed/fold_assignments.csv`
- `data/processed/station_fold_assignments.csv`
- `outputs/phase_02/validation_design.csv`
- `outputs/phase_02/fold_balance_summary.csv`
- `outputs/phase_02/fold_assignment_validation.csv`
- `outputs/phase_02/phase_02_part5_build_record.md`

## Task

Phase 2 closure audit, repository synchronization and handoff

## Mode

WORK REPOSITORY CLOSURE — NO SCIENTIFIC TRANSFORMATION

Phase 2 remains IN PROGRESS until this closure task passes.

## Objective

Perform the final Phase 2 restart-safety and completion audit, register the authoritative artifacts, synchronize project state, create the Phase 2 handoff, and close Phase 2 without performing new scientific analysis.

## Required inputs

- `PROJECT_MANIFEST.md`
- `PROJECT_PROGRESS.md`
- `docs/work_context/phase_02/PHASE_02_CONTRACT.md`
- `docs/work_context/phase_02/WORK_INSTRUCTIONS.md`
- `docs/work_context/phase_02/CURRENT_TASK.md`
- `docs/handoffs/phase_01_handoff.md`
- `docs/data_registry.csv`
- `docs/artifact_registry.csv`
- `notebooks/phase_02_data_preparation/01_build_analysis_ready_dataset.ipynb`
- all authoritative files under `data/processed/`
- all Phase 2 validation, definition and build records under `outputs/phase_02/`

Inspect only the artifacts required to prove the Phase 2 contract is complete.

## Required closure audit

Verify:

1. the executed Phase 2 notebook exists, has no error outputs and contains completed Parts 1 through 5;
2. the authoritative analysis-ready dataset exists and contains 8,324 unique station-days across 276 stations;
3. target, station metadata and all feature matrices exist and are restart-safe;
4. target and feature definitions are frozen;
5. the leakage audit passes;
6. the five-fold station-grouped validation design and assignments pass;
7. important schemas, counts, date ranges, units and alignment identities are documented;
8. no model, prediction, tuning or SHAP artifact exists;
9. raw data and frozen Phase 1 artifacts were not overwritten by the Phase 2 workflow;
10. downstream work can restart from persisted Phase 2 artifacts without reconstructing raw cleaning;
11. all Phase 2 completion criteria in the contract are satisfied.

If any required condition is not supported by persisted evidence, do not close Phase 2. Record the exact failure and stop.

## Repository updates after a passing audit

Only after every closure check passes:

1. update `docs/data_registry.csv` with the authoritative processed datasets and validation assignments;
2. update `docs/artifact_registry.csv` with the Phase 2 notebook, definitions, audits, validation records and handoff;
3. create `outputs/phase_02/phase_02_readiness_final.csv` containing the final completion checklist;
4. create `docs/handoffs/phase_02_handoff.md` summarizing scope, construction, populations, definitions, leakage controls, validation design, limitations, restart instructions and downstream constraints;
5. update `PROJECT_MANIFEST.md` to show Phase 2 closed, identify the Phase 2 notebook and authoritative datasets, and name the next phase;
6. update `PROJECT_PROGRESS.md` to show Phase 2 closed and Phase 3 ready to start;
7. update the status line in `docs/work_context/phase_02/PHASE_02_CONTRACT.md` from its startup state to `CLOSED` without changing the scientific contract;
8. mark this current task complete and state that no further Phase 2 scientific task remains.

## Allowed files

Work may create or update only:

- `PROJECT_MANIFEST.md`
- `PROJECT_PROGRESS.md`
- `docs/data_registry.csv`
- `docs/artifact_registry.csv`
- `docs/work_context/phase_02/PHASE_02_CONTRACT.md` — status line only
- `docs/work_context/phase_02/CURRENT_TASK.md`
- `outputs/phase_02/phase_02_readiness_final.csv`
- `docs/handoffs/phase_02_handoff.md`

## Forbidden files and actions

Do not modify:

- any file under `data/raw/`;
- any scientific dataset under `data/processed/`;
- the Phase 2 notebook;
- existing Phase 2 scientific outputs or validation records;
- any file under `outputs/phase_01/`;
- any Phase 0 or Phase 1 handoff, decision or research-plan artifact.

Do not:

- rerun scientific construction;
- alter target or predictor definitions;
- change fold assignments;
- perform EDA belonging to Phase 3;
- train or compare models;
- tune hyperparameters;
- run SHAP;
- commit or push Git changes from Work.

## Expected outputs

1. final Phase 2 closure checklist;
2. synchronized data registry;
3. synchronized artifact registry;
4. Phase 2 handoff;
5. project manifest showing Phase 2 closed;
6. project progress showing Phase 2 closed and Phase 3 ready to start;
7. Phase 2 contract status marked closed;
8. current task marked complete.

## Stopping condition

Stop after the closure audit and repository documentation updates are complete.

Do not begin Phase 3 EDA, modelling, feature selection, tuning or SHAP.
