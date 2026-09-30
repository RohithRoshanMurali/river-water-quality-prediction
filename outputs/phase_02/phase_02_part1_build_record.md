# Phase 2 Part 1 Build Record

Generated UTC: 2026-09-30T12:07:53.179278+00:00

Status: **PASS**

## Scope

- Source: GRQA v1.4
- Network filter: exact `source == GEMSTAT`
- Country filter: exact `site_country == India`
- Temporal scope: 2000–2021 inclusive
- Analysis key: monitoring station ID × calendar date
- Aggregation: parameter-specific daily median
- Parameters: DO, TEMP, pH, NO3N, NO2N, TP, NH4N and COD

No parameters were merged. No target matrix, feature matrix, validation fold, preprocessing transformation or model was created.

GRQA flags and unusual values were retained. No detection-limit substitution, imputation, scaling or outlier removal was applied.

## Artifacts created

| parameter | path | rows | stations | date_min | date_max |
| --- | --- | --- | --- | --- | --- |
| DO | data/processed/phase_02_intermediate/do_daily.parquet | 84823 | 2145 | 2000-01-01 | 2021-12-11 |
| TEMP | data/processed/phase_02_intermediate/temp_daily.parquet | 64565 | 711 | 2000-01-01 | 2021-12-11 |
| pH | data/processed/phase_02_intermediate/ph_daily.parquet | 115597 | 2331 | 2000-01-01 | 2021-12-11 |
| NO3N | data/processed/phase_02_intermediate/no3n_daily.parquet | 50471 | 1855 | 2000-01-01 | 2021-12-07 |
| NO2N | data/processed/phase_02_intermediate/no2n_daily.parquet | 27266 | 528 | 2000-01-01 | 2021-12-07 |
| TP | data/processed/phase_02_intermediate/tp_daily.parquet | 22226 | 427 | 2000-01-01 | 2021-12-07 |
| NH4N | data/processed/phase_02_intermediate/nh4n_daily.parquet | 32685 | 1595 | 2000-01-01 | 2021-12-07 |
| COD | data/processed/phase_02_intermediate/cod_daily.parquet | 25629 | 569 | 2000-01-01 | 2021-12-07 |

## Validation summary

| parameter | filtered_rows | aggregated_rows | unique_stations | duplicate_station_date_keys | unit_check | row_count_reconciliation_check | persisted_readback_check | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DO | 84965 | 84823 | 2145 | 0 | True | True | True | PASS |
| TEMP | 66965 | 64565 | 711 | 0 | True | True | True | PASS |
| pH | 151419 | 115597 | 2331 | 0 | True | True | True | PASS |
| NO3N | 51868 | 50471 | 1855 | 0 | True | True | True | PASS |
| NO2N | 28231 | 27266 | 528 | 0 | True | True | True | PASS |
| TP | 23322 | 22226 | 427 | 0 | True | True | True | PASS |
| NH4N | 33188 | 32685 | 1595 | 0 | True | True | True | PASS |
| COD | 25833 | 25629 | 569 | 0 | True | True | True | PASS |

## Warnings

| parameter | warnings |
| --- | --- |
| DO | Detection-limit flags are blank in the retained subset; this does not prove censoring is absent. Drainage-region metadata are incomplete and remain supplementary. |
| TEMP | Detection-limit flags are blank in the retained subset; this does not prove censoring is absent. Drainage-region metadata are incomplete and remain supplementary. |
| pH | Detection-limit flags are blank in the retained subset; this does not prove censoring is absent. Drainage-region metadata are incomplete and remain supplementary. 2 method codes are present; method metadata were retained. |
| NO3N | Detection-limit flags are blank in the retained subset; this does not prove censoring is absent. Drainage-region metadata are incomplete and remain supplementary. |
| NO2N | Detection-limit flags are blank in the retained subset; this does not prove censoring is absent. Drainage-region metadata are incomplete and remain supplementary. |
| TP | Detection-limit flags are blank in the retained subset; this does not prove censoring is absent. Drainage-region metadata are incomplete and remain supplementary. |
| NH4N | Detection-limit flags are blank in the retained subset; this does not prove censoring is absent. Drainage-region metadata are incomplete and remain supplementary. |
| COD | Detection-limit flags are blank in the retained subset; this does not prove censoring is absent. Drainage-region metadata are incomplete and remain supplementary. |

## Unresolved issues

- Detection-limit information remains unavailable where flags are blank.
- pH method effects remain reserved for the approved later sensitivity analysis.
- Drainage-region metadata remain supplementary and incomplete.

## Stopping condition

Part 1 stops here. The parameter-specific daily tables have not been joined into a primary analysis-ready dataset.
