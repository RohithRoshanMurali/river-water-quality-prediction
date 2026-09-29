# PHASE 0 RESEARCH PLAN

## Status and authority

Phase 0 — Research Question, Dataset Selection & Study Design — CLOSED.

This authoritative Phase 0 artifact was reconstructed on 2026-09-29 from
`docs/handoffs/phase_00_handoff.md` and `docs/decisions/decision_log.md`
(DEC_001–DEC_007). It consolidates those records without introducing new
scientific decisions. The source handoff and decision log remain unchanged.

## Project objective and research question

Assess how well dissolved oxygen concentrations in Indian rivers can be
predicted from routinely monitored physicochemical and nutrient variables,
and how transferable these relationships are to previously unseen monitoring
stations.

## Scientific motivation

Dissolved oxygen has environmental significance, sufficient candidate coverage,
and relationships with physicochemical variables. Using DO as the preferred
target avoids WQI circularity (DEC_006). Testing transfer to unseen stations
addresses spatial/site generalization rather than only repeated observations
from stations already represented in training (DEC_004).

## Dataset selection and provenance

Use GRQA v1.4, restricted to the GEMSTAT monitoring network in India (DEC_001).
This selection balances provenance, spatial and temporal coverage, repeated
station observations, measured physicochemical variables, metadata, and
potential for grouped validation. The primary dataset is GRQA; GEMSTAT is the
selected source network. Raw-file provenance details and integrity remain to
be audited in Phase 1; this reconstruction does not verify raw contents.

The Phase 0 handoff reports a candidate dataset of 8,324 station-days across
276 stations: 210 stations with at least 10 observations, 133 with at least
20, and 52 with at least 50. These are inherited Phase 0 findings, not new
raw-file row counts or confirmed Phase 1 results.

## Study region and temporal scope

Study Indian rivers using multiple GEMSTAT monitoring stations. The broad
preferred scope is 2000–2021. The exact temporal window and exclusions remain
provisional pending Phase 1, including investigation of the monitoring
expansion during 2020–2021.

## Unit of analysis and aggregation

One observation represents one monitoring station × one calendar date
(DEC_002). Aggregate repeated same-day measurements independently for each
parameter using the median within station-date, before joining parameters
(DEC_003). This reduces sensitivity to repeated extreme measurements while
preserving one daily observation per station.

## Provisional target and candidate predictors

Dissolved Oxygen (mg/L) is the strongly preferred target, pending Phase 1
quality assessment (DEC_006); it is not yet the final target.

Primary candidate predictors:
- Temperature
- pH
- Nitrate-N
- Nitrite-N
- Total phosphorus

Secondary candidate predictors:
- Ammonium-N
- COD

The final feature set is not frozen. Secondary candidates are not assumed to
belong in the primary feature set.

## Scientific hypotheses

The source records do not specify formal numbered hypotheses. The following
are restatements of the existing research question and validation rationale,
not new directional, causal, or statistical commitments:

- Routinely monitored physicochemical and nutrient variables may provide
  predictive information about DO; the degree of transfer to unseen stations
  is the central question to evaluate.
- Random observation-level validation may appear optimistic because the same
  stations contribute repeated observations; station-grouped validation is
  needed to assess the intended transfer (DEC_005).

No effect directions, significance thresholds, or performance thresholds are
established here.

## Intended generalization and validation philosophy

Generalize to previously unseen GEMSTAT monitoring stations in India
(DEC_004). Use grouped validation by station as the primary approach, and
random observation-level validation only as a diagnostic baseline (DEC_005).
Exact folds and GroupKFold structure remain provisional. Drainage-region or
basin holdout is a possible robustness analysis only if metadata quality
supports it.

## Leakage risks

The Phase 0 handoff identifies:
- DO-derived variables such as DOSAT
- Station identity as a predictor
- Random splitting across repeated station observations
- Repeated station-date records
- Derived nutrient combinations
- Preprocessing before grouped validation
- Feature selection before cross-validation
- Full-data scaling or imputation
- QC metadata as predictors
- Coordinates allowing location memorization
- Target-based water-quality classifications

## Scope boundaries and backup dataset

Keep the project as compact tabular environmental ML, intended as a 1–2 week
supporting portfolio project (DEC_007).

The overall project scope includes environmental EDA, regression, grouped
validation, baseline models, Random Forest, XGBoost, error analysis, SHAP,
environmental interpretation, and limited robustness analysis. This is an
inherited scope boundary, not a final model selection or authorization to run
later-phase work during Phase 1.

Excluded: deep learning, LSTM, forecasting, remote-sensing enrichment,
rainfall/discharge enrichment, hydrodynamic modelling, causal inference,
large model leaderboards, and full global GRQA modelling.

WATERBASE / Europe remains the backup dataset identified in the handoff.
It is not the active dataset.

## Frozen Phase 0 decisions

- GRQA v1.4 as the primary dataset (DEC_001).
- GEMSTAT as the selected network and India as the study region (DEC_001).
- A multi-station study (handoff).
- Station × calendar date as the observation unit (DEC_002).
- Parameter-wise daily median aggregation before joining (DEC_003).
- Unseen-station generalization (DEC_004).
- Primary station-grouped validation; random validation diagnostic only
  (DEC_005).
- DO strongly preferred, subject to quality audit (DEC_006).
- Broad preferred 2000–2021 scope, with exact window provisional (handoff).
- WATERBASE / Europe as backup (handoff).
- Compact project scope (DEC_007).

The decision log's existing conditions for reconsideration remain unchanged;
this reconstruction does not exercise them.

## Decisions remaining provisional

- Final target
- Final feature set
- Exact temporal window
- Exact exclusions
- Outlier treatment
- Detection-limit treatment
- Transformations
- Imputation
- Coordinates as predictors
- Basin labels as predictors
- Exact GroupKFold structure
- Final models
- Hyperparameters

## Phase 1 objective

Audit the selected GRQA-GEMSTAT India dataset directly to determine whether it
is scientifically and technically suitable for final modelling.

Inspect raw schema, station/date uniqueness, parameter availability,
missingness, duplicates, detection-limit and GRQA outlier flags, extreme
observations, station coverage and metadata, basin metadata, temporal
coverage, parameter consistency, potential unit issues, monitoring-network
changes, target and predictor distributions, and candidate feature-set
viability.

Known issues include rare extreme DO, temperature, and pH observations; high
nitrate, phosphorus, and nitrite values; possible detection-limit issues;
incomplete drainage-region metadata; and the increase in observations during
2020–2021. Do not automatically classify extremes as errors or remove them.
Do not assume the exact period, final target, predictors, basin labels, or
coordinate use are settled before the audit.
