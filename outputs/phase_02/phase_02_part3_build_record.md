# Phase 2 Part 3 Build Record

Generated UTC: 2026-09-30T12:36:13.554645+00:00

Status: **PASS**

## Scope

- Constructed primary + NH4N
- Constructed primary + COD
- Constructed primary + NH4N + COD
- Used one-to-one inner joins on station ID and calendar date
- Preserved the original primary target and predictor hierarchy

## Variant summary

| variant | secondary_predictors | output_path | rows | stations | row_retention_percent | station_retention_percent | reference_row_match | reference_station_match |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| primary_plus_nh4n | NH4N | data/processed/phase_02_intermediate/primary_plus_nh4n_candidate.parquet | 4991 | 200 | 59.9592 | 72.4638 | True | True |
| primary_plus_cod | COD | data/processed/phase_02_intermediate/primary_plus_cod_candidate.parquet | 4303 | 204 | 51.6939 | 73.913 | True | True |
| primary_plus_nh4n_cod | NH4N\|COD | data/processed/phase_02_intermediate/primary_plus_nh4n_cod_candidate.parquet | 3455 | 173 | 41.5065 | 62.6812 | True | True |

## Validation

| variant | one_to_one_join_check | duplicate_station_date_keys | missing_measurement_rows | finite_measurement_check | leakage_role_check | persisted_row_check | persisted_schema_check | protected_inputs_unchanged | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| primary_plus_nh4n | True | 0 | 0 | True | True | True | True | True | PASS |
| primary_plus_cod | True | 0 | 0 | True | True | True | True | True | PASS |
| primary_plus_nh4n_cod | True | 0 | 0 | True | True | True | True | True | PASS |

## Warnings and unresolved issues

- NH4N and COD remain secondary predictors and are not members of the mandatory primary feature set.
- Differences in sample and station composition must accompany all later comparisons of secondary variants.
- Identifiers, dates, station metadata, QC fields, method fields and aggregation diagnostics remain non-predictive.

## Stopping condition

Part 3 stops here. No final target table, feature matrix, validation fold or model was created.
