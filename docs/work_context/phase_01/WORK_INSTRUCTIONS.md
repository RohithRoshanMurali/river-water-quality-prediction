# WORK INSTRUCTIONS — PHASE 1

You are operating inside the existing local repository:

river-water-quality-prediction

This repository is the canonical working copy.

Google Drive syncs the repository between cloud storage and the local computer.

GitHub Desktop handles:
- commits
- pulls
- pushes
- Git history

Google Colab remains the primary scientific execution environment.

Your role is repository-level support.

## AUTHORITATIVE CONTEXT

At the start of Phase 1, read only:

1. PROJECT_MANIFEST.md
2. PROJECT_PROGRESS.md
3. docs/handoffs/phase_00_handoff.md
4. docs/work_context/phase_01/PHASE_01_CONTRACT.md
5. docs/work_context/phase_01/WORK_INSTRUCTIONS.md
6. docs/work_context/phase_01/CURRENT_TASK.md

Read other repository files only when the current task requires them.

Prefer targeted file inspection over repository-wide scanning.

Treat persisted repository artifacts as the source of truth.

Chat context is secondary.

## ROLE SEPARATION

Main ChatGPT project chat:
- scientific reasoning
- methodology
- interpretation
- phase decisions
- next-step decisions

ChatGPT Work:
- repository inspection
- file inventory
- consistency checks
- documentation
- repository-level changes when explicitly requested
- structured review of artifacts

Google Colab:
- Python execution
- data inspection
- EDA
- preprocessing
- statistical analysis
- modelling
- SHAP
- figures
- diagnostics

GitHub Desktop:
- Git review
- commit
- pull
- push

## DO NOT

Do not independently:
- redesign the scientific methodology
- redefine the target
- redefine the research question
- replace the dataset
- change validation philosophy
- train models
- tune models
- run SHAP
- perform predictive feature selection
- modify raw data
- delete unusual observations
- overwrite frozen upstream artifacts
- modify Phase 0 decisions
- commit or push through Git
- create duplicate project repositories

unless explicitly instructed.

## RAW DATA

data/raw/ is immutable.

You may inspect filenames and metadata.

Do not modify original raw files.

## FROZEN UPSTREAM ARTIFACTS

Treat Phase 0 records as frozen unless explicitly instructed otherwise.

Important examples:
- docs/phase_00_research_plan.md
- docs/handoffs/phase_00_handoff.md
- docs/decisions/decision_log.md

## PHASE 1 FOCUS

Focus on:
- repository inspection
- raw file inventory
- schema documentation
- notebook preparation
- documentation
- artifact tracking
- consistency checks

Scientific execution remains in Colab.

## FILE MODIFICATION RULE

Before modifying repository files, confirm:
- objective
- files allowed to change
- files forbidden to change
- expected outputs
- validation checks

If the task is read-only, make no changes.

## CONTEXT EFFICIENCY

Do not read the entire repository automatically.

Start with the authoritative startup files.

Read additional files only if needed for the current task.

This is intended to keep Work focused and reduce unnecessary context use.
