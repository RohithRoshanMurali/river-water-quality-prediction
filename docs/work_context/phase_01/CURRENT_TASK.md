# CURRENT TASK

Task:
Perform the initial Phase 1 repository audit.

Mode:
READ-ONLY

Do not modify any repository files.

## READ FIRST

1. PROJECT_MANIFEST.md
2. PROJECT_PROGRESS.md
3. docs/handoffs/phase_00_handoff.md
4. docs/work_context/phase_01/PHASE_01_CONTRACT.md
5. docs/work_context/phase_01/WORK_INSTRUCTIONS.md

## INSPECT

Repository root

data/raw/

notebooks/phase_01_dataset_understanding/

Relevant Phase 1 documentation paths

## REPORT

1. Repository structure relevant to Phase 1

2. Raw data files found

For each file report:
- filename
- extension / format
- approximate size if available
- likely role based on filename only

Do not infer scientific contents from filenames beyond what is obvious.

3. Whether the expected GRQA raw files appear to be present

4. Whether the Phase 1 notebook directory exists

Expected path:

notebooks/phase_01_dataset_understanding/

5. Whether a Phase 1 notebook already exists

Expected future notebook:

01_dataset_audit.ipynb

6. Duplicate or suspicious files

7. Missing expected project files

8. Any repository-structure inconsistency with the project operating protocol

9. Any setup issue that should be fixed before Colab analysis begins

## IMPORTANT

Do not:
- modify files
- create notebooks
- rename files
- move files
- edit raw data
- update documentation
- run modelling
- make scientific decisions

Stop after reporting the repository audit.
