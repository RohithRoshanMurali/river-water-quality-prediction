# DECISION LOG

## DEC_001

Date:
2026-09-29

Question:
Which dataset should be used for the River Water Quality Prediction project?

Decision:
Use GRQA v1.4, restricted to the GEMSTAT monitoring network in India.

Alternatives considered:
- CPCB / CWC / India-WRIS
- data.gov.in datasets
- Tamil Nadu CWC monitoring data
- TNPCB sources
- US Water Quality Portal
- WATERBASE / Europe

Reason:
GRQA-GEMSTAT India provides the strongest balance of provenance, spatial coverage, temporal coverage, repeated station observations, measured physicochemical variables, metadata, and grouped-validation potential.

Affected phases:
All phases

Reversible:
Only if Phase 1 finds a serious integrity problem.

---

## DEC_002

Date:
2026-09-29

Question:
What should one observation represent?

Decision:
One monitoring station × one calendar date.

Reason:
This provides a clear environmental unit while allowing repeated monitoring observations across stations and time.

Affected phases:
Phase 1 onward

Reversible:
Only if Phase 1 reveals structural problems.

---

## DEC_003

Date:
2026-09-29

Question:
How should repeated same-day parameter observations be aggregated?

Decision:
Use the median independently for each parameter within station-date before joining parameters.

Reason:
Median aggregation reduces sensitivity to repeated extreme measurements while preserving one daily observation per station.

Affected phases:
Phase 1 onward

Reversible:
Only if Phase 1 identifies a better scientifically justified treatment.

---

## DEC_004

Date:
2026-09-29

Question:
What is the primary generalization objective?

Decision:
Generalize to previously unseen GEMSTAT monitoring stations in India.

Reason:
This tests spatial/site transfer and avoids evaluating only repeated observations from stations already seen during training.

Affected phases:
Phase 2 onward

Reversible:
No, unless Phase 1 shows insufficient station support.

---

## DEC_005

Date:
2026-09-29

Question:
What validation philosophy should guide modelling?

Decision:
Use grouped validation by station as the primary validation approach.

Use random observation-level validation only as a diagnostic baseline.

Reason:
Repeated observations from the same station may make random splitting unrealistically easy.

Affected phases:
Phase 2 onward

Reversible:
Exact folds remain provisional.

---

## DEC_006

Date:
2026-09-29

Question:
What is the preferred prediction target?

Decision:
Dissolved Oxygen is the strongly preferred target, pending Phase 1 quality audit.

Reason:
DO has strong environmental significance, sufficient coverage, clear relationships with physicochemical variables, and avoids WQI circularity.

Affected phases:
Phase 1 onward

Reversible:
Yes, if Phase 1 identifies target-quality problems.

---

## DEC_007

Date:
2026-09-29

Question:
How broad should this project become?

Decision:
Keep the project as compact tabular environmental ML.

Included:
- environmental EDA
- regression
- grouped validation
- baseline models
- Random Forest
- XGBoost
- error analysis
- SHAP
- environmental interpretation
- limited robustness analysis

Excluded:
- deep learning
- LSTM
- forecasting
- remote-sensing enrichment
- rainfall/discharge enrichment
- hydrodynamic modelling
- causal inference
- large model leaderboards
- full global GRQA modelling

Reason:
The project is intended as a 1–2 week supporting portfolio project.

Affected phases:
All phases

Reversible:
Only if a major scientific reason emerges.
