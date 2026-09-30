# PROJECT MANIFEST

Project: River Water Quality Prediction

Repository root:
/content/drive/MyDrive/My_Projects/Repositories/river-water-quality-prediction

Current phase:
Phase 2 — Data Preparation, Target Definition, Feature Definition & Validation Design (CLOSED)

Current notebook:
notebooks/phase_01_dataset_understanding/01_dataset_audit.ipynb

Primary dataset:
GRQA v1.4

Source network:
GEMSTAT

Study region:
India

Temporal scope:
2000–2021

Unit of analysis:
Monitoring station × calendar date

Daily aggregation:
Parameter-wise median within station-date

Primary target:
Dissolved Oxygen, mg/L

Primary predictors:
- Temperature
- pH
- Nitrate-N
- Nitrite-N
- Total phosphorus

Secondary feature-set variants:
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
- docs/handoffs/phase_01_handoff.md
- outputs/phase_01/phase_01_scientific_decisions_approved.md
- outputs/phase_01/phase_02_input_requirements_approved.csv

Last completed phase:
Phase 2 — Data Preparation, Target Definition, Feature Definition & Validation Design

Current task:
Phase 1 handoff completed. Phase 1 is closed.

Next task:
Create the Phase 2 work context and construction plan before building any processed dataset.

Known limitations:
- Detection-limit information is unavailable in the selected subset
- GRQA flag sensitivity remains required
- Extreme-value sensitivity remains required
- pH method sensitivity remains required
- 2020–2021 temporal sensitivity remains required
- NH4N and COD must be assessed as secondary variants
- Exact GroupKFold structure not frozen
- Drainage-region metadata remain incomplete
