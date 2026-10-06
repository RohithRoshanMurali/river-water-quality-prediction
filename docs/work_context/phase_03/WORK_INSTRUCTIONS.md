# PHASE 3 WORK INSTRUCTIONS

## Repository rule

Work inside the existing `river-water-quality-prediction` repository and treat the granted folder as `REPOSITORY_ROOT`.

Use repository-relative paths in documentation. Do not assume the local macOS absolute path.

The equivalent Colab repository path is:

`/content/drive/MyDrive/My_Projects/Repositories/river-water-quality-prediction/`

That absolute path is valid only inside Colab.

## Source of truth

The repository is authoritative. Read persisted files before reporting project state or judging task completion.

Phase 2 is CLOSED. Do not reopen or modify its artifacts unless evidence reveals a genuine methodological error and the issue is explicitly documented.

## Role separation

Main ChatGPT project chat:
Scientific explanation, methodological guidance and interpretation.

ChatGPT Work:
Repository setup, phase documentation, task boundaries, artifact checks, consistency checks, repository audits and documentation updates.

Google Colab:
User-written and user-run scientific EDA code and artifact generation.

GitHub Desktop:
All Git operations.

Do not commit or push from Work.

## Required startup files

At the beginning of Phase 3 work, read:

1. `PROJECT_MANIFEST.md`
2. `PROJECT_PROGRESS.md`
3. `docs/handoffs/phase_02_handoff.md`
4. `docs/work_context/phase_03/PHASE_03_CONTRACT.md`
5. `docs/work_context/phase_03/WORK_INSTRUCTIONS.md`
6. `docs/work_context/phase_03/CURRENT_TASK.md`
7. `outputs/phase_02/target_definition.csv`
8. `outputs/phase_02/feature_definitions.csv`
9. `outputs/phase_02/leakage_audit.csv`
10. `outputs/phase_02/validation_design.csv`

Read additional files only when the current task requires them.

## Frozen Phase 2 inputs

Do not modify:

- `data/processed/water_quality_analysis_ready.parquet`
- `data/processed/station_metadata.csv`
- `data/processed/target.csv`
- `data/processed/primary_feature_matrix.parquet`
- `data/processed/fold_assignments.csv`
- any other frozen Phase 2 processed dataset;
- `outputs/phase_02/*`;
- the completed Phase 2 notebook.

Use `row_id` for all cross-artifact alignment. Do not rely on implicit row order.

## Work responsibilities

Work may:

- create and maintain Phase 3 context documentation;
- check required directories and artifact presence;
- validate persisted schemas, row counts, keys and alignment;
- check that outputs match the active narrow task;
- identify documentation or repository inconsistencies;
- audit notebook and output artifacts after the user persists them;
- update project-state documentation when supported by repository evidence.

Work must not:

- write the scientific EDA notebook for the user;
- perform the core environmental EDA;
- generate conclusions that substitute for the user's analysis;
- train or evaluate predictive models;
- compare algorithms or tune hyperparameters;
- run SHAP or predictive feature selection;
- redefine the target, predictors, population or folds;
- delete or filter observations because they appear unusual;
- alter Phase 2 data or outputs;
- commit or push Git changes.

## Task discipline

Each scientific milestone should begin with a narrow task that states:

- the question being investigated;
- the authorized input artifacts;
- the outputs the user will persist;
- the checks Work may perform;
- the scientific and repository boundaries;
- the stopping condition.

Do not silently expand one task into the full Phase 3 EDA.

## Directory rules

Phase 3 notebook directory:

`notebooks/phase_03_environmental_eda/`

Phase 3 outputs:

`outputs/phase_03/`

Phase 3 Work context:

`docs/work_context/phase_03/`

The startup task does not authorize creation of the EDA notebook or any scientific output.

## Colab execution rule

The user writes and runs the scientific EDA in Colab with guidance from the main ChatGPT project chat. Work inspects persisted results at major milestones and does not recreate the analysis locally.

## Reporting rule

Separate repository evidence from scientific interpretation. Report missing files, schema differences, alignment failures, conflicts and boundary violations explicitly. Do not treat an EDA observation as permission to change frozen data.

## Context efficiency

Prefer targeted reads. Before changing documentation, confirm the objective, allowed files, protected files, expected outputs, validation checks and stopping condition.
