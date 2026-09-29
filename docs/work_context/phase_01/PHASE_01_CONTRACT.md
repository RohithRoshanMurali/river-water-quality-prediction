# PHASE 1 CONTRACT

Phase:
Dataset Understanding & Audit

Status:
READY TO START

Objective:
Determine whether the selected GRQA-GEMSTAT India dataset is scientifically and technically suitable for the dissolved-oxygen prediction study.

Primary dataset:
GRQA v1.4

Source network:
GEMSTAT

Study region:
India

Provisional temporal scope:
2000–2021

Unit of analysis:
Monitoring station × calendar date

Daily aggregation:
Parameter-wise median for repeated same-day measurements.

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

Primary research question:
To what extent can dissolved oxygen concentrations in Indian rivers be predicted from routinely monitored physicochemical and nutrient variables, and how transferable are these relationships to previously unseen monitoring stations?

Primary intended generalization:
Previously unseen GEMSTAT monitoring stations in India.

Primary validation philosophy:
Grouped validation by station.

Diagnostic validation:
Random observation-level validation only.

Phase 1 must inspect:
- raw file schemas
- row counts
- column names
- data types
- parameter identities
- units
- station identifiers
- dates
- station-date uniqueness
- repeated measurements
- duplicate records
- parameter availability
- missingness
- detection-limit information
- GRQA QC flags
- GRQA outlier flags
- extreme observations
- station coverage
- temporal coverage
- station metadata
- coordinates
- drainage-region metadata
- monitoring-network changes
- target distribution
- predictor distributions
- parameter consistency
- potential harmonization issues
- candidate target quality
- candidate feature-set viability

Known Phase 0 issues requiring investigation:
- DO >15 mg/L: 1 observation
- DO <1 mg/L: 88 observations
- Temperature >35°C: 25 observations
- pH <5: 1 observation
- pH >9.5: 4 observations
- NO3-N >20 mg/L: 23 observations
- Total phosphorus >5 mg/L: 4 observations
- NO2-N >5 mg/L: 6 observations
- major increase in observations and active stations during 2020–2021
- incomplete drainage-region metadata

Do not automatically classify extreme observations as errors.

Possible explanations include:
- real environmental extremes
- unit problems
- detection-limit effects
- harmonization problems
- measurement errors

Phase 1 decisions allowed:
- confirm or reject DO as final target
- assess candidate predictors
- identify data-quality problems
- recommend temporal exclusions
- identify unusable records
- identify unit problems
- identify detection-limit issues
- assess basin metadata quality
- assess whether 2000–2021 should remain the final temporal scope

Phase 1 decisions prohibited:
- final model training
- hyperparameter tuning
- SHAP analysis
- predictive feature selection
- deleting legitimate extremes simply because they are unusual
- selecting random splitting as primary validation
- changing frozen Phase 0 decisions without evidence

Phase 1 completion criteria:
- raw files audited
- schemas documented
- units understood
- station/date structure verified
- duplicates audited
- missingness documented
- extremes investigated
- QC and detection-limit fields investigated
- station coverage documented
- temporal structure documented
- target quality assessed
- predictor viability assessed
- Phase 2 input dataset requirements clearly defined
- Phase 1 artifacts persisted
- Phase 1 handoff completed
