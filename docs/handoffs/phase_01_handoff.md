# PHASE 1 HANDOFF

## PHASE STATUS

Phase:
Phase 1 — Dataset Understanding & Audit

Status:
CLOSED

## Objective completed

Phase 1 determined that the GRQA v1.4 GEMSTAT India subset is technically suitable for the planned dissolved-oxygen prediction study, subject to the approved construction rules and later sensitivity analyses recorded below.

Phase 1 audited schemas, identifiers, dates, units, repeated measurements, missingness, quality-control fields, extreme observations, station coverage, temporal coverage, station metadata, target quality, predictor availability and candidate feature-set viability.

No raw file was modified. No final processed dataset or model was created.

## Confirmed study scope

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

Repeated same-day aggregation:
Parameter-wise median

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

Primary intended generalization:
Previously unseen GEMSTAT monitoring stations in India

Primary validation philosophy:
Grouped validation by station

Station ID must be retained for grouping and must not be used as a predictor.

## Main audit findings

- The exact `source == GEMSTAT` and `site_country == India` filter returned 647,458 raw parameter records.
- BOD5 had no records in the selected subset.
- Available matching records had complete station IDs, dates, values and units. Dates were parseable and values were finite.
- Each available parameter had one unit and chemical-form combination in the selected subset.
- The provisional core reconstruction reproduced 8,324 station-days from 276 stations for 2000–2021.
- The reconstructed core table had no duplicate station-date keys, missing core values or nonfinite core values after parameter-wise daily aggregation.
- Dissolved oxygen had 84,965 raw records, 84,823 station-dates and 2,145 stations during 2000–2021.
- pH had extensive repeated station-date records and two source method codes. The primary representation remains the parameter-wise daily median.
- Detection-limit flags were blank throughout the selected subset. This does not establish that censoring effects are absent.
- GRQA outlier-flag prevalence varied substantially by parameter and is not treated as an automatic exclusion rule.
- Threshold-defined unusual observations were retained because the review thresholds were investigation triggers rather than validated error limits.
- All audited stations had usable station IDs and coordinates. Drainage-region labels were incomplete, and upstream basin-area information was not usable.
- Monitoring coverage changed materially during 2020–2021. These years remain in the primary scope with a required later sensitivity analysis.

## Feature-set availability

Core set:
DO + TEMP + pH + NO3N + NO2N + TP

Core availability:
8,324 station-days across 276 stations

Core plus NH4N:
4,991 station-days across 200 stations

Core plus COD:
4,303 station-days across 204 stations

Core plus NH4N and COD:
3,455 station-days across 173 stations

The richest variant retained 41.51% of core station-days and 62.68% of core stations. NH4N and COD therefore remain prespecified secondary variants rather than mandatory primary predictors.

## Approved Phase 1 scientific decisions

All eight decisions were approved as Option A:

- P1-D01: Retain numeric observations without unsupported detection-limit substitution.
- P1-D02: Retain GRQA outlier flags and require a later flagged-record sensitivity analysis.
- P1-D03: Retain unusual observations and require a later predeclared extreme-value sensitivity analysis.
- P1-D04: Use the daily median for repeated pH measurements, preserve method metadata and assess method effects later.
- P1-D05: Retain 2000–2021 and require a later temporal-stability analysis.
- P1-D06: Confirm dissolved oxygen as the target.
- P1-D07: Confirm the five primary predictors and retain NH4N and COD as secondary variants.
- P1-D08: Use station ID for grouped validation and retain drainage labels only as supplementary metadata.

The full rationale and conditions are recorded in:

`outputs/phase_01/phase_01_scientific_decisions_approved.md`

## Approved Phase 2 construction requirements

Phase 2 must:

- filter exactly to GEMSTAT and India;
- begin from the approved 2000–2021 scope;
- use station ID and parsed calendar date as the unique analysis key;
- aggregate repeated same-day values independently by parameter using the median;
- retain aggregation counts, method-code counts, outlier-flag counts and detection-flag counts;
- use dissolved oxygen in mg/L as the target;
- prepare TEMP, pH, NO3N, NO2N and TP as the primary predictor set;
- prepare NH4N and COD only as secondary feature-set variants;
- retain quality flags and unusual values in the initial construction;
- retain station metadata and available drainage labels without excluding stations for missing drainage labels;
- preserve station ID for grouped validation while excluding it from the predictors;
- record filters, source files, row counts, aggregation rules and exclusions in the build record.

The complete approved requirement register is:

`outputs/phase_01/phase_02_input_requirements_approved.csv`

## Required later sensitivity analyses

The following analyses remain required but do not block Phase 1 closure:

- SENS-01: compare results after excluding GRQA-flagged records;
- SENS-02: compare results under a predeclared suspicious-extreme rule;
- SENS-03: quantify pH method disagreement and compare method-specific representations;
- SENS-04: assess pre/post-2020 stability, including a variant excluding 2020–2021;
- SENS-05: assess NH4N and COD while reporting changes in sample and station composition.

These requirements are recorded in:

`outputs/phase_01/phase_01_required_sensitivity_register.csv`

## Important Phase 1 artifacts

- `notebooks/phase_01_dataset_understanding/01_dataset_audit.ipynb`
- `outputs/phase_01/phase_01_finding_register.csv`
- `outputs/phase_01/phase_01_scientific_decisions_approved.csv`
- `outputs/phase_01/phase_01_scientific_decisions_approved.md`
- `outputs/phase_01/phase_01_required_sensitivity_register.csv`
- `outputs/phase_01/phase_02_input_requirements_approved.csv`
- `outputs/phase_01/phase_01_readiness_after_decisions.csv`
- `docs/handoffs/phase_01_handoff.md`

## Phase 2 readiness

Phase 1 completion criteria are satisfied. Phase 2 may begin after its work context, contract and current task are created.

Phase 2 must not silently change the approved target, temporal scope, feature hierarchy, station-grouped validation objective, QC treatment or extreme-value treatment.

