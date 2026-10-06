# PHASE 3 CONTRACT

## Phase

Phase 3 — Environmental Exploratory Analysis

## Status

CLOSED

Closure date:
2026-10-01

## Objective

Understand the environmental structure of the frozen Phase 2 analysis-ready dataset before modelling.

Phase 3 should answer:

> What environmental patterns, distributions, spatial differences, temporal patterns and predictor-target relationships exist in the frozen analysis-ready dataset before modelling?

## Authoritative upstream inputs

- `PROJECT_MANIFEST.md`
- `PROJECT_PROGRESS.md`
- `docs/handoffs/phase_02_handoff.md`
- `outputs/phase_02/target_definition.csv`
- `outputs/phase_02/feature_definitions.csv`
- `outputs/phase_02/leakage_audit.csv`
- `outputs/phase_02/validation_design.csv`
- `data/processed/water_quality_analysis_ready.parquet`
- `data/processed/station_metadata.csv`
- `data/processed/target.csv`
- `data/processed/primary_feature_matrix.parquet`
- `data/processed/fold_assignments.csv`

These Phase 2 artifacts are frozen. Phase 3 must load them as persisted and align them through `row_id`.

## Frozen scientific state

- Dataset: GRQA v1.4
- Source network: GEMSTAT
- Study region: India
- Temporal scope: 2000–2021
- Unit of analysis: monitoring station × calendar date
- Daily aggregation: parameter-wise median
- Primary target: dissolved oxygen, mg/L
- Primary predictors: temperature, pH, nitrate-N, nitrite-N and total phosphorus
- Secondary predictor variants: ammonium-N and COD
- Primary population: 8,324 station-days across 276 stations
- Intended generalization: previously unseen monitoring stations
- Validation design: deterministic five-fold GroupKFold by station

Station ID, calendar date, row ID, fold ID, metadata, QC fields, source fields, unit fields, method fields and construction diagnostics remain non-predictive.

## Scientific areas for the later Colab EDA

1. Dataset overview
2. Dissolved-oxygen target distribution
3. Predictor distributions
4. Station-level variation
5. Temporal structure
6. Seasonal structure
7. Drainage-region differences where metadata permit
8. Predictor-target relationships
9. Correlations for scientific understanding only
10. Potential nonlinear relationships
11. Low-dissolved-oxygen conditions
12. Potential environmental hypotheses for modelling
13. Data characteristics relevant to later preprocessing

Drainage-region analysis is supplementary because the metadata are incomplete.

## Learning-first workflow

Work defines and audits the task

→ the user writes and runs EDA code in Google Colab

→ the main ChatGPT project chat explains and interprets the analysis

→ Work audits persisted outputs at major milestones

Work must not generate the full scientific EDA notebook or execute the core EDA on the user's behalf.

## Phase 3 boundaries

Phase 3 must not:

- train predictive models;
- compare algorithms;
- tune hyperparameters;
- run SHAP;
- perform predictive feature selection;
- change the target;
- change the primary feature set;
- change the frozen validation folds;
- change Phase 2 processed datasets;
- create new target definitions;
- use random cross-validation as the primary design;
- remove observations based on EDA appearance alone;
- use identifiers, metadata, QC fields or diagnostics as predictive variables;
- repeat raw-data cleaning or rebuild the Phase 2 population without evidence of a genuine methodological error.

EDA may document issues, patterns and hypotheses. A Phase 2 artifact may be reconsidered only when evidence identifies a genuine methodological error, and that issue must be documented before any upstream change.

## Allowed Work activities

- repository setup;
- phase and task documentation;
- task-boundary enforcement;
- artifact presence and schema checks;
- row-alignment and consistency checks;
- restart-safety audits;
- repository audits;
- documentation updates;
- milestone audits of outputs persisted by the user from Colab.

## Phase 3 data rules

- Restart entirely from persisted Phase 2 artifacts.
- Use `row_id` as the alignment key.
- Use `station_metadata.csv` for dates and descriptive spatial or station metadata.
- Use `target.csv` for the frozen dissolved-oxygen target.
- Use `primary_feature_matrix.parquet` for the five frozen primary predictors.
- Retain `fold_assignments.csv` unchanged for later grouped modelling work.
- Use the analysis-ready table for audit or diagnostic fields, not as an unrestricted predictive matrix.
- Preserve unusual observations and GRQA-flagged records in the authoritative population.
- Treat correlations as descriptive, not as predictive feature-selection evidence.

## Expected Phase 3 outputs

Scientific outputs will be defined incrementally through narrow tasks and created by the user in Colab. They should be persisted under `outputs/phase_03/` and documented before Phase 3 closure.

No Phase 3 scientific output is authorized by this startup task.

## Completion principle

Phase 3 may close only after the user has completed the scoped Colab EDA, the resulting artifacts have been persisted and audited, scientific observations and limitations have been documented, and no frozen Phase 2 definition or validation assignment has been silently changed.

## Completion result

All completion conditions were satisfied. Parts 1–8, the user-written notebook, persisted outputs and frozen upstream artifacts passed the final repository audit. Closure evidence is recorded in `outputs/phase_03/phase_03_readiness_final.csv` and `docs/handoffs/phase_03_handoff.md`.
