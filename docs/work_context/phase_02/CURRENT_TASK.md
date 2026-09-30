# CURRENT TASK

## Task

Phase 2 startup and readiness audit

## Mode

READ-ONLY

## Objective

Confirm that all Phase 2 upstream artifacts, folders and approved construction requirements are present before scientific data preparation begins in Colab.

## Read first

1. PROJECT_MANIFEST.md
2. PROJECT_PROGRESS.md
3. docs/handoffs/phase_01_handoff.md
4. docs/work_context/phase_02/PHASE_02_CONTRACT.md
5. docs/work_context/phase_02/WORK_INSTRUCTIONS.md
6. outputs/phase_01/phase_02_input_requirements_approved.csv
7. outputs/phase_01/phase_01_required_sensitivity_register.csv

## Inspect

- data/raw/GRQA/
- data/processed/
- outputs/phase_01/
- outputs/phase_02/
- notebooks/phase_02_data_preparation/
- docs/data_registry.csv
- docs/artifact_registry.csv

## Report

1. Whether all required Phase 1 upstream artifacts exist
2. Whether the approved Phase 2 input-requirement file exists and is readable
3. Whether the Phase 1 sensitivity register exists
4. Whether the Phase 2 notebook directory exists
5. Whether a Phase 2 notebook already exists
6. Whether data/processed/ is ready
7. Whether outputs/phase_02/ exists
8. Whether any suspicious duplicate or pre-existing Phase 2 processed files exist
9. Whether any repository inconsistency would block Phase 2
10. Whether the repository is ready for the first Phase 2 Colab construction notebook

## Restrictions

Do not modify files.

Do not create notebooks.

Do not create processed datasets.

Do not perform scientific data transformation.

Do not run modelling.

Do not change Phase 1 decisions.

Stop after the readiness report.
