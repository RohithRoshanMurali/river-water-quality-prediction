# Phase 2 Part 4 Build Record

Generated UTC: 2026-09-30T12:56:46.973501+00:00

Status: **PASS**

## Authoritative population

- Rows: 8,324
- Stations: 276
- Date range: 2000-01-01 to 2021-12-07
- Target: dissolved oxygen, mg/L
- Primary predictors: TEMP, pH, NO3N, NO2N and TP
- Secondary predictors: NH4N and COD in prespecified variants

## Artifacts

| artifact | path |
| --- | --- |
| analysis_ready | data/processed/water_quality_analysis_ready.parquet |
| station_metadata | data/processed/station_metadata.csv |
| target | data/processed/target.csv |
| primary_features | data/processed/primary_feature_matrix.parquet |
| nh4n_features | data/processed/secondary_feature_matrix_nh4n.parquet |
| cod_features | data/processed/secondary_feature_matrix_cod.parquet |
| nh4n_cod_features | data/processed/secondary_feature_matrix_nh4n_cod.parquet |
| target_definition | outputs/phase_02/target_definition.csv |
| feature_definitions | outputs/phase_02/feature_definitions.csv |
| leakage_audit | outputs/phase_02/leakage_audit.csv |

## Artifact validation

| artifact | rows | columns | row_count_check | index_or_key_unique | schema_check | alignment_check | finite_check | status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| water_quality_analysis_ready | 8324 | 145 | True | True | True | True | True | PASS |
| station_metadata | 8324 | 7 | True | True | True | True | True | PASS |
| target | 8324 | 1 | True | True | True | True | True | PASS |
| primary_features | 8324 | 5 | True | True | True | True | True | PASS |
| nh4n_features | 4991 | 6 | True | True | True | True | True | PASS |
| cod_features | 4303 | 6 | True | True | True | True | True | PASS |
| nh4n_cod_features | 3455 | 7 | True | True | True | True | True | PASS |

## Leakage audit

| check_id | description | status | evidence |
| --- | --- | --- | --- |
| LKG-01 | Target absent from every feature matrix | PASS | {'primary': True, 'nh4n': True, 'cod': True, 'nh4n_cod': True} |
| LKG-02 | No dissolved-oxygen-derived predictor variables | PASS | The dissolved-oxygen target and DO diagnostic fields are absent. Chemical oxygen demand is an approved independent secondary predictor. |
| LKG-03 | Station ID absent from feature columns | PASS | site_id is retained only in station_metadata.csv. |
| LKG-04 | Calendar date absent from feature columns | PASS | calendar_date is retained only in station_metadata.csv. |
| LKG-05 | Row ID is index-only | PASS | row_id is the persisted DataFrame index, not a feature column. |
| LKG-06 | Station metadata absent from feature columns | PASS | Station metadata are isolated in station_metadata.csv. |
| LKG-07 | QC, method, source, unit and aggregation diagnostics excluded | PASS | Every feature matrix contains approved measurement columns only. |
| LKG-08 | No target-based classes or labels | PASS | No classification or target-derived columns were constructed. |
| LKG-09 | No learned preprocessing applied | PASS | No imputation, scaling, normalization or encoding was performed. |
| LKG-10 | No duplicate station-date rows | PASS | {'primary': 0, 'nh4n': 0, 'cod': 0, 'nh4n_cod': 0} |
| LKG-11 | No many-to-many joins | PASS | Parts 2 and 3 used pandas merge validation set to one_to_one. |
| LKG-12 | Feature identities exactly match approved definitions | PASS | {'primary': ['nitrate_n_mg_l', 'nitrite_n_mg_l', 'ph', 'temperature_deg_c', 'total_phosphorus_mg_l'], 'nh4n': ['ammonium_n_mg_l', 'nitrate_n_mg_l', 'nitrite_n_mg_l', 'ph', 'temperature_deg_c', 'total_phosphorus_mg_l'], 'cod': ['chemical_oxygen_demand_mg_l', 'nitrate_n_mg_l', 'nitrite_n_mg_l', 'ph', 'temperature_deg_c', 'total_phosphorus_mg_l'], 'nh4n_cod': ['ammonium_n_mg_l', 'chemical_oxygen_demand_mg_l', 'nitrate_n_mg_l', 'nitrite_n_mg_l', 'ph', 'temperature_deg_c', 'total_phosphorus_mg_l']} |

## Scientific constraints preserved

- No imputation, scaling, normalization or encoding was performed.
- No unusual or GRQA-flagged observations were removed.
- No detection-limit substitution was applied.
- Station ID, dates, row IDs, metadata and diagnostics are not predictors.
- No validation folds or models were created.

## Unresolved issues

- Detection-limit information remains unavailable.
- pH method sensitivity remains required later.
- Flagged-record and extreme-value sensitivities remain required later.
- Temporal stability and secondary-feature comparisons remain required.

## Stopping condition

Part 4 stops here. Validation folds and modelling have not been created.
