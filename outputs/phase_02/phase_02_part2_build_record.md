# Phase 2 Part 2 Build Record

Generated UTC: 2026-09-30T12:23:21.682524+00:00

Status: **PASS**

## Construction

- Inputs: persisted DO, TEMP, pH, NO3N, NO2N and TP daily tables
- Join key: `site_id` + `calendar_date`
- Join type: validated one-to-one inner joins
- Target: dissolved oxygen
- Primary predictors: temperature, pH, nitrate-N, nitrite-N and total phosphorus
- No imputation, scaling, outlier removal or feature selection was applied

## Join sequence

| stage | parameter_added | left_rows | right_rows | joined_rows | rows_removed | stations | join_validation |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DO base | DO | 84823 | 84823 | 84823 | 0 | 2145 | base unique input |
| Add TEMP | TEMP | 84823 | 64565 | 37482 | 47341 | 548 | one_to_one |
| Add pH | pH | 37482 | 115597 | 37388 | 94 | 548 | one_to_one |
| Add NO3N | NO3N | 37388 | 50471 | 27230 | 10158 | 445 | one_to_one |
| Add NO2N | NO2N | 27230 | 27266 | 17945 | 9285 | 391 | one_to_one |
| Add TP | TP | 17945 | 22226 | 8324 | 9621 | 276 | one_to_one |

## Final candidate

- Path: `data/processed/phase_02_intermediate/primary_station_day_candidate.parquet`
- Rows: 8,324
- Stations: 276
- Date range: 2000-01-01 to 2021-12-07
- Duplicate station-date keys: 0
- Missing required measurements: 0
- Finite measurement check: True
- Phase 1 row reference match: True
- Phase 1 station reference match: True

## Column roles

| column | role |
| --- | --- |
| site_id | identifier |
| calendar_date | identifier |
| dissolved_oxygen_mg_l | target |
| site_name | station_metadata |
| latitude | station_metadata |
| longitude | station_metadata |
| drainage_region_name | station_metadata |
| do__parameter | construction_diagnostic_non_predictive |
| do__source_file | construction_diagnostic_non_predictive |
| do__source | construction_diagnostic_non_predictive |
| do__site_country | construction_diagnostic_non_predictive |
| do__unit | construction_diagnostic_non_predictive |
| do__source_unit | construction_diagnostic_non_predictive |
| do__param_code | construction_diagnostic_non_predictive |
| do__param_name | construction_diagnostic_non_predictive |
| do__source_param_code | construction_diagnostic_non_predictive |
| do__source_param_name | construction_diagnostic_non_predictive |
| do__param_form | construction_diagnostic_non_predictive |
| do__source_param_form | construction_diagnostic_non_predictive |
| do__filtration | construction_diagnostic_non_predictive |
| do__source_value_median | construction_diagnostic_non_predictive |
| do__raw_observation_count | construction_diagnostic_non_predictive |
| do__distinct_numeric_value_count | construction_diagnostic_non_predictive |
| do__method_code_count | construction_diagnostic_non_predictive |
| do__method_codes | construction_diagnostic_non_predictive |
| do__outlier_flag_count | construction_diagnostic_non_predictive |
| do__outlier_flag_values | construction_diagnostic_non_predictive |
| do__detection_flag_count | construction_diagnostic_non_predictive |
| do__detection_flag_values | construction_diagnostic_non_predictive |
| temperature_deg_c | primary_predictor |
| temp__parameter | construction_diagnostic_non_predictive |
| temp__source_file | construction_diagnostic_non_predictive |
| temp__source | construction_diagnostic_non_predictive |
| temp__site_country | construction_diagnostic_non_predictive |
| temp__unit | construction_diagnostic_non_predictive |
| temp__source_unit | construction_diagnostic_non_predictive |
| temp__param_code | construction_diagnostic_non_predictive |
| temp__param_name | construction_diagnostic_non_predictive |
| temp__source_param_code | construction_diagnostic_non_predictive |
| temp__source_param_name | construction_diagnostic_non_predictive |
| temp__param_form | construction_diagnostic_non_predictive |
| temp__source_param_form | construction_diagnostic_non_predictive |
| temp__filtration | construction_diagnostic_non_predictive |
| temp__source_value_median | construction_diagnostic_non_predictive |
| temp__raw_observation_count | construction_diagnostic_non_predictive |
| temp__distinct_numeric_value_count | construction_diagnostic_non_predictive |
| temp__method_code_count | construction_diagnostic_non_predictive |
| temp__method_codes | construction_diagnostic_non_predictive |
| temp__outlier_flag_count | construction_diagnostic_non_predictive |
| temp__outlier_flag_values | construction_diagnostic_non_predictive |
| temp__detection_flag_count | construction_diagnostic_non_predictive |
| temp__detection_flag_values | construction_diagnostic_non_predictive |
| ph | primary_predictor |
| ph__parameter | construction_diagnostic_non_predictive |
| ph__source_file | construction_diagnostic_non_predictive |
| ph__source | construction_diagnostic_non_predictive |
| ph__site_country | construction_diagnostic_non_predictive |
| ph__unit | construction_diagnostic_non_predictive |
| ph__source_unit | construction_diagnostic_non_predictive |
| ph__param_code | construction_diagnostic_non_predictive |
| ph__param_name | construction_diagnostic_non_predictive |
| ph__source_param_code | construction_diagnostic_non_predictive |
| ph__source_param_name | construction_diagnostic_non_predictive |
| ph__param_form | construction_diagnostic_non_predictive |
| ph__source_param_form | construction_diagnostic_non_predictive |
| ph__filtration | construction_diagnostic_non_predictive |
| ph__source_value_median | construction_diagnostic_non_predictive |
| ph__raw_observation_count | construction_diagnostic_non_predictive |
| ph__distinct_numeric_value_count | construction_diagnostic_non_predictive |
| ph__method_code_count | construction_diagnostic_non_predictive |
| ph__method_codes | construction_diagnostic_non_predictive |
| ph__outlier_flag_count | construction_diagnostic_non_predictive |
| ph__outlier_flag_values | construction_diagnostic_non_predictive |
| ph__detection_flag_count | construction_diagnostic_non_predictive |
| ph__detection_flag_values | construction_diagnostic_non_predictive |
| nitrate_n_mg_l | primary_predictor |
| no3n__parameter | construction_diagnostic_non_predictive |
| no3n__source_file | construction_diagnostic_non_predictive |
| no3n__source | construction_diagnostic_non_predictive |
| no3n__site_country | construction_diagnostic_non_predictive |
| no3n__unit | construction_diagnostic_non_predictive |
| no3n__source_unit | construction_diagnostic_non_predictive |
| no3n__param_code | construction_diagnostic_non_predictive |
| no3n__param_name | construction_diagnostic_non_predictive |
| no3n__source_param_code | construction_diagnostic_non_predictive |
| no3n__source_param_name | construction_diagnostic_non_predictive |
| no3n__param_form | construction_diagnostic_non_predictive |
| no3n__source_param_form | construction_diagnostic_non_predictive |
| no3n__filtration | construction_diagnostic_non_predictive |
| no3n__source_value_median | construction_diagnostic_non_predictive |
| no3n__raw_observation_count | construction_diagnostic_non_predictive |
| no3n__distinct_numeric_value_count | construction_diagnostic_non_predictive |
| no3n__method_code_count | construction_diagnostic_non_predictive |
| no3n__method_codes | construction_diagnostic_non_predictive |
| no3n__outlier_flag_count | construction_diagnostic_non_predictive |
| no3n__outlier_flag_values | construction_diagnostic_non_predictive |
| no3n__detection_flag_count | construction_diagnostic_non_predictive |
| no3n__detection_flag_values | construction_diagnostic_non_predictive |
| nitrite_n_mg_l | primary_predictor |
| no2n__parameter | construction_diagnostic_non_predictive |
| no2n__source_file | construction_diagnostic_non_predictive |
| no2n__source | construction_diagnostic_non_predictive |
| no2n__site_country | construction_diagnostic_non_predictive |
| no2n__unit | construction_diagnostic_non_predictive |
| no2n__source_unit | construction_diagnostic_non_predictive |
| no2n__param_code | construction_diagnostic_non_predictive |
| no2n__param_name | construction_diagnostic_non_predictive |
| no2n__source_param_code | construction_diagnostic_non_predictive |
| no2n__source_param_name | construction_diagnostic_non_predictive |
| no2n__param_form | construction_diagnostic_non_predictive |
| no2n__source_param_form | construction_diagnostic_non_predictive |
| no2n__filtration | construction_diagnostic_non_predictive |
| no2n__source_value_median | construction_diagnostic_non_predictive |
| no2n__raw_observation_count | construction_diagnostic_non_predictive |
| no2n__distinct_numeric_value_count | construction_diagnostic_non_predictive |
| no2n__method_code_count | construction_diagnostic_non_predictive |
| no2n__method_codes | construction_diagnostic_non_predictive |
| no2n__outlier_flag_count | construction_diagnostic_non_predictive |
| no2n__outlier_flag_values | construction_diagnostic_non_predictive |
| no2n__detection_flag_count | construction_diagnostic_non_predictive |
| no2n__detection_flag_values | construction_diagnostic_non_predictive |
| total_phosphorus_mg_l | primary_predictor |
| tp__parameter | construction_diagnostic_non_predictive |
| tp__source_file | construction_diagnostic_non_predictive |
| tp__source | construction_diagnostic_non_predictive |
| tp__site_country | construction_diagnostic_non_predictive |
| tp__unit | construction_diagnostic_non_predictive |
| tp__source_unit | construction_diagnostic_non_predictive |
| tp__param_code | construction_diagnostic_non_predictive |
| tp__param_name | construction_diagnostic_non_predictive |
| tp__source_param_code | construction_diagnostic_non_predictive |
| tp__source_param_name | construction_diagnostic_non_predictive |
| tp__param_form | construction_diagnostic_non_predictive |
| tp__source_param_form | construction_diagnostic_non_predictive |
| tp__filtration | construction_diagnostic_non_predictive |
| tp__source_value_median | construction_diagnostic_non_predictive |
| tp__raw_observation_count | construction_diagnostic_non_predictive |
| tp__distinct_numeric_value_count | construction_diagnostic_non_predictive |
| tp__method_code_count | construction_diagnostic_non_predictive |
| tp__method_codes | construction_diagnostic_non_predictive |
| tp__outlier_flag_count | construction_diagnostic_non_predictive |
| tp__outlier_flag_values | construction_diagnostic_non_predictive |
| tp__detection_flag_count | construction_diagnostic_non_predictive |
| tp__detection_flag_values | construction_diagnostic_non_predictive |

Only columns classified as `primary_predictor` may enter the later primary feature matrix. Identifiers, metadata, QC fields, method fields and aggregation diagnostics are explicitly non-predictive.

## Warnings and unresolved issues

- QC, method, aggregation, date, station and metadata columns are retained for audit only and are not predictive features.

## Stopping condition

Part 2 stops here. No secondary variants, separate target table, feature matrix, validation folds or models were created.
