# PROJECT MANIFEST

Project: River Water Quality Prediction

Repository root:
/content/drive/MyDrive/My_Projects/Repositories/river-water-quality-prediction

Current phase:
Phase 1 — Dataset Understanding & Audit

Current notebook:
Not started

Primary dataset:
GRQA v1.4

Source network:
GEMSTAT

Study region:
India

Temporal scope:
Provisional 2000–2021

Unit of analysis:
Monitoring station × calendar date

Daily aggregation:
Parameter-wise median within station-date

Primary candidate target:
Dissolved Oxygen, mg/L

Primary candidate predictors:
- Temperature
- pH
- Nitrate-N
- Nitrite-N
- Total phosphorus

Secondary candidate predictors:
- Ammonium-N
- COD

Intended generalization:
Previously unseen GEMSTAT monitoring stations in India

Validation philosophy:
Primary — grouped validation by station
Diagnostic — random observation-level validation

Primary metrics:
- MAE
- RMSE
- R²

Secondary metric:
Spearman correlation if scientifically useful

Random seed:
42

Current frozen artifacts:
- docs/phase_00_research_plan.md
- docs/handoffs/phase_00_handoff.md
- docs/decisions/decision_log.md

Last completed phase:
Phase 0 — Research Question, Dataset Selection & Study Design

Current task:
Set up Phase 1 environment and audit raw GRQA-GEMSTAT India data.

Next task:
Create and run Phase 1 dataset audit.

Known limitations:
- Final target remains provisional until Phase 1 quality audit
- Final feature set not frozen
- Exact temporal window not frozen
- Outlier treatment not frozen
- Detection-limit treatment not frozen
- Exact GroupKFold structure not frozen
- Basin and coordinate use remain provisional
