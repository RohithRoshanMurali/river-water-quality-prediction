# PHASE 2 WORK INSTRUCTIONS

## Repository rule

You are working inside the existing local repository:

river-water-quality-prediction

Treat the granted folder as:

REPOSITORY_ROOT

Use repository-relative paths inside Work.

Do not assume the absolute local macOS path.

The equivalent Colab path is:

/content/drive/MyDrive/My_Projects/Repositories/river-water-quality-prediction/

That absolute path is valid only inside Colab.

## Role separation

Main ChatGPT Project:
Scientific reasoning and methodological decisions.

ChatGPT Work:
Repository inspection, documentation, consistency checks, file-level support.

Google Colab:
Scientific data processing, validation, feature construction and artifact generation.

GitHub Desktop:
All Git operations.

Do not commit or push from Work.

## Required startup files

At the beginning of Phase 2, read:

1. PROJECT_MANIFEST.md
2. PROJECT_PROGRESS.md
3. docs/handoffs/phase_01_handoff.md
4. docs/work_context/phase_02/PHASE_02_CONTRACT.md
5. docs/work_context/phase_02/WORK_INSTRUCTIONS.md
6. docs/work_context/phase_02/CURRENT_TASK.md
7. outputs/phase_01/phase_02_input_requirements_approved.csv
8. outputs/phase_01/phase_01_required_sensitivity_register.csv

Read other files only when required by the current task.

## Authoritative upstream scientific state

Phase 1 is CLOSED.

Do not reopen Phase 1 decisions unless evidence reveals a genuine methodological error.

Frozen Phase 1 outcomes include:

- GRQA v1.4
- GEMSTAT
- India
- 2000–2021
- station × date analysis unit
- daily parameter-wise median
- DO target
- TEMP, pH, NO3N, NO2N, TP primary predictors
- NH4N and COD secondary variants
- station-grouped validation philosophy
- station ID excluded from predictors
- unusual observations retained initially
- GRQA flags retained initially
- drainage metadata supplementary only

## Protected files

Do not modify unless explicitly authorized:

- data/raw/*
- docs/phase_00_research_plan.md
- docs/handoffs/phase_00_handoff.md
- docs/handoffs/phase_01_handoff.md
- frozen Phase 1 outputs
- Phase 1 scientific decision files

## Phase 2 Work responsibilities

Work may help with:

- repository inspection
- reviewing Phase 2 outputs
- validating schemas
- checking artifact consistency
- reviewing fold-assignment files
- checking leakage-audit documentation
- updating allowed documentation
- reviewing restart safety

Work must not independently:

- redesign methodology
- redefine the target
- redefine primary predictors
- change temporal scope
- train models
- tune models
- run SHAP
- perform model-based feature selection
- remove unusual observations
- alter raw data
- commit or push Git changes

## Data-location rules

Raw data:
data/raw/GRQA/

Processed Phase 2 data:
data/processed/

Phase 2 outputs:
outputs/phase_02/

Phase 2 notebook directory:
notebooks/phase_02_data_preparation/

Phase 2 Work context:
docs/work_context/phase_02/

## Colab execution rule

Scientific construction should be executed in Colab.

Work should inspect persisted results rather than recreate scientific computation unnecessarily.

## Context efficiency

Prefer targeted reads.

Do not scan the entire repository automatically.

Before changing files, confirm:

- objective
- files allowed to change
- files forbidden to change
- expected outputs
- validation checks
- scientific constraints

Treat persisted repository artifacts as the source of truth.
