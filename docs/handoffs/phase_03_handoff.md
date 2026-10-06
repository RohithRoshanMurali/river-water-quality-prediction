# PHASE 3 HANDOFF

## Phase status

Phase:
Phase 3 — Environmental Exploratory Analysis

Status:
CLOSED

Closure date:
2026-10-01

## Objective completed

Phase 3 described the environmental structure of the frozen Phase 2 primary population before modelling. The user wrote and ran the scientific EDA in Google Colab with incremental guidance. Work audited the persisted outputs after each milestone and performed the final repository audit.

No predictive model was trained, compared or tuned. No SHAP analysis or predictive feature selection was performed. The frozen target, primary predictors, population and station-grouped folds were not changed.

## Authoritative population retained

- 8,324 monitoring station × calendar-date observations
- 276 monitoring stations
- 2000-01-01 through 2021-12-07
- Target: dissolved oxygen, mg/L
- Primary predictors: water temperature, pH, nitrate-N, nitrite-N and total phosphorus
- Intended generalization: previously unseen GEMSTAT monitoring stations in India
- Validation design retained for later work: deterministic five-fold GroupKFold by station

All Phase 3 analyses restart from persisted Phase 2 artifacts and align rows through `row_id`.

## Scientific work completed

1. Dataset overview and dissolved-oxygen target distribution
2. Primary predictor distributions
3. Station sampling coverage and dissolved-oxygen variation
4. Annual temporal coverage and target structure
5. Calendar-month and seasonal structure
6. Supplementary drainage-region coverage and target differences
7. Predictor-target relationships, descriptive correlations and possible nonlinearity
8. Lower statistical dissolved-oxygen-tail conditions and environmental synthesis

The user-written notebook is:

`notebooks/phase_03_environmental_eda/01_environmental_eda.ipynb`

It contains 68 executed code cells, no unexecuted code cells and no saved execution errors.

## Main environmental findings

### Monitoring structure

Sampling is strongly unequal across stations and time. Station coverage ranges from 1 to 167 observations, and 147 of 276 stations have 20 or fewer observations. Annual coverage ranges from 162 station-days in 2018 to 1,326 in 2021. The sharp 2020–2021 expansion is a monitoring-regime change as well as a sample-size change.

Station, year, month, season and region summaries must therefore be interpreted as descriptions of the observed monitoring population rather than nationally representative environmental estimates.

### Dissolved oxygen

The target median is 6.80 mg/L, with an interquartile range of 6.00–7.60 mg/L and an observed range of 0.01–20.00 mg/L. The distribution has a stronger lower tail and a sparse upper tail.

The conventional boxplot fences are 3.60 and 10.00 mg/L. They identify 359 lower-tail and 138 upper-tail observations. These are statistical markers only, not ecological thresholds, regulatory standards or target classes.

### Predictor distributions

Water temperature and pH have longer lower tails. Nitrate-N, nitrite-N and total phosphorus are strongly right-skewed, contain repeated low values and include isolated upper observations. All five predictors are complete and finite in the primary population.

No observation was deleted or capped, and no transformation, scaling or imputation decision was made during Phase 3.

### Station structure

Station-level dissolved-oxygen medians differ meaningfully, but their reliability varies with coverage. The lower statistical tail occurs across 81 stations yet is partly concentrated: PINGALWADA (`IND02472`) contributes 98 observations, or 27.30% of the full lower tail, and the three largest contributors account for 44.01%.

This supports local environmental heterogeneity as a modelling hypothesis and reinforces the need for station-grouped validation.

### Temporal and seasonal structure

Annual station-day medians range from 6.50 to 7.20 mg/L. Temporal summaries do not establish a monotonic or causal national trend because station composition and sampling intensity change substantially.

Monthly medians show a broad seasonal cycle, with higher dissolved oxygen in winter and lower values around the southwest-monsoon period. The documented IMD seasonal medians are 7.12 mg/L in winter, 6.70 pre-monsoon, 6.40 during the southwest monsoon and 6.90 post-monsoon. Coverage and regional diversity limit causal interpretation.

### Drainage-region context

Drainage-region labels are missing for 1,297 station-days from 43 stations. The missing category was kept explicit and was never treated as a geographic region.

Named-region coverage is highly unequal, ranging from 2 stations and 4 observations for INDUS to 95 stations and 2,911 observations for GANGES-BRAHMAPUTRA-MEGHNA. Regional target differences are supplementary and cannot isolate causal drainage-region effects.

### Predictor-target relationships

Unadjusted predictor-target correlations are modest. Water temperature has the clearest negative association; pH has a modest positive association; nitrate-N is weakly negative; nitrite-N has no stable global monotonic direction; and total phosphorus has a modest negative association with visible curvature.

Nitrite-N and total phosphorus have a Spearman correlation of 0.536, substantially larger than their Pearson correlation of 0.158. This is consistent with shared monotonic structure combined with skewness, repeated values and distant observations.

These correlations are for scientific understanding only and were not used to rank or select predictors.

### Lower statistical dissolved-oxygen tail

The 359 lower-tail station-days represent 4.31% of the primary population. Compared with remaining observations, their predictor medians are:

- water temperature: 25.00 versus 26.00 degrees Celsius;
- pH: 7.63 versus 7.94;
- nitrate-N: 1.30 versus 0.725 mg/L;
- nitrite-N: 0.09 versus 0.03 mg/L;
- total phosphorus: 0.38 versus 0.05 mg/L.

Temperature prevalence is U-shaped across descriptive bins, showing that low dissolved oxygen is not explained only by high temperature. Lower-tail prevalence decreases across pH bins and increases toward the upper nitrite and total-phosphorus ranges.

Total phosphorus has the clearest separation: its lower-tail interquartile range is 0.204–0.790 mg/L versus 0.013–0.140 mg/L in the remaining population. The highest phosphorus bin contains 49.58% of all lower-tail observations, and the highest two bins contain 73.82%. This is a co-occurrence pattern, not proof of phosphorus causation or an environmental threshold.

## Environmental hypotheses carried forward

1. Dissolved oxygen likely reflects multiple environmental regimes rather than one universal predictor threshold.
2. Temperature may have a broadly decreasing but context-dependent and nonlinear relationship with dissolved oxygen.
3. Lower pH and elevated nutrients commonly co-occur with the lower statistical dissolved-oxygen tail.
4. Total phosphorus is the clearest measured lower-tail co-condition in the primary population.
5. Nitrite-N and nitrate-N relationships may differ across stations and environmental contexts.
6. Persistent station differences indicate important local environmental conditions or station-specific measurement contexts.
7. Temporal, seasonal, regional and predictor dependence must be considered together during later modelling.

These are modelling hypotheses, not causal conclusions, predictor rankings or intervention recommendations.

## Preprocessing implications

- Predictor scales differ substantially.
- Nutrient predictors are strongly right-skewed and contain repeated low values and distant upper observations.
- Possible nonlinear and context-dependent relationships should be represented in later algorithm comparisons.
- Raw-scale and scientifically defensible transformed variants may be compared later; Phase 3 selects none.
- Any scaling, transformation, imputation or learned preprocessing must be fitted inside each training fold.
- No EDA result justifies automatic deletion, winsorization, capping or target relabelling.

## Required downstream sensitivities

The approved requirements remain unchanged:

- GRQA flagged-record exclusion sensitivity;
- predeclared suspicious-extreme sensitivity;
- pH method sensitivity;
- pre/post-2020 temporal stability, including a 2020–2021 exclusion variant;
- NH4N and COD secondary feature-set comparisons with explicit population reporting.

Detection-limit information remains unavailable in the selected subset. Drainage-region metadata remain incomplete and supplementary.

## Restart instructions for later work

1. Load `data/processed/station_metadata.csv` for `row_id`, `site_id`, calendar date and descriptive metadata.
2. Load `data/processed/target.csv` for the frozen dissolved-oxygen target.
3. Load `data/processed/primary_feature_matrix.parquet` for the five frozen primary predictors.
4. Load `data/processed/fold_assignments.csv` and align by `row_id` for the authoritative validation folds.
5. Read the Phase 3 summary tables and findings under `outputs/phase_03/` rather than rerunning EDA to rediscover established context.
6. Keep station ID, row ID, date, fold ID, metadata, QC fields, method fields and construction diagnostics out of predictive matrices.
7. Do not use random observation-level cross-validation as the primary validation design.
8. Do not alter the target, primary feature set, population or folds without documenting a genuine upstream methodological error.

## Phase 3 completion evidence

- `outputs/phase_03/phase_03_readiness_final.csv`
- `outputs/phase_03/part_01_findings.md` through `outputs/phase_03/part_08_findings.md`
- all Part 1–8 summary CSV files and PNG figures under `outputs/phase_03/`
- `notebooks/phase_03_environmental_eda/01_environmental_eda.ipynb`
- `docs/work_context/phase_03/PHASE_03_CONTRACT.md`
- `docs/work_context/phase_03/WORK_INSTRUCTIONS.md`
- `docs/work_context/phase_03/CURRENT_TASK.md`

The final read-only audit found every required scientific artifact, valid figures, complete population reconciliation, no notebook execution errors, no prohibited modelling calls and no changes to frozen Phase 2 artifacts.

Phase 4 has not started. Its work context and first task must be defined separately before any modelling work begins.
