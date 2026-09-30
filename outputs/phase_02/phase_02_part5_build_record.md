# Phase 2 Part 5 Build Record

Generated UTC: 2026-09-30T13:06:45.068762+00:00

Status: **PASS**

## Validation design

- Method: GroupKFold
- Folds: 5
- Grouping variable: monitoring station ID
- Target used for assignment: no
- Random observation-level split used: no
- Justification: 276 primary stations provide approximately 55 unseen stations per validation fold while retaining about 80% of stations for training.

## Primary fold balance

| fold_id | rows | stations | row_percent | station_percent | target_count | target_mean | target_median | target_std | target_min | target_max |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1665 | 55 | 20.0024 | 19.9275 | 1665 | 6.778978978978979 | 6.8 | 1.3195777260771018 | 0.39 | 14.0 |
| 1 | 1665 | 55 | 20.0024 | 19.9275 | 1665 | 6.5525525525525525 | 6.86 | 1.9615228538155385 | 0.2 | 12.0 |
| 2 | 1665 | 55 | 20.0024 | 19.9275 | 1665 | 6.642096096096096 | 6.75 | 1.4663626126144422 | 0.2 | 12.31 |
| 3 | 1665 | 56 | 20.0024 | 20.2899 | 1665 | 6.736736936936937 | 6.9 | 1.8916010212369587 | 0.01 | 14.0 |
| 4 | 1664 | 55 | 19.9904 | 19.9275 | 1664 | 6.709287860576922 | 6.79 | 1.4218658777579558 | 0.1 | 20.0 |

Target summaries are diagnostic only. Target values were not used to create or balance folds.

## Secondary transfer

| population | rows | stations | missing_assignments | station_mapping_match | status |
| --- | --- | --- | --- | --- | --- |
| primary | 8324 | 276 | 0 | True | PASS |
| nh4n | 4991 | 200 | 0 | True | PASS |
| cod | 4303 | 204 | 0 | True | PASS |
| nh4n_cod | 3455 | 173 | 0 | True | PASS |

## Validation

| status | n_splits | primary_rows | primary_stations | minimum_fold_rows | maximum_fold_rows | minimum_fold_stations | maximum_fold_stations | row_imbalance_ratio | station_imbalance_ratio | station_isolation_check | target_alignment_check | secondary_transfer_check | protected_inputs_unchanged |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PASS | 5 | 8324 | 276 | 1664 | 1665 | 55 | 56 | 1.0006009615384615 | 1.018181818181818 | True | True | True | True |

## Scientific constraints preserved

- Each monitoring station belongs to exactly one validation fold.
- Secondary variants inherit the primary station mapping.
- Station ID, row ID and fold ID are not predictive features.
- No preprocessing, feature selection or modelling was performed.

## Stopping condition

Part 5 stops here. No model was trained or evaluated.
