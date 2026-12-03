# River Water Quality Prediction

A machine learning study of **same-day dissolved oxygen (DO) in Indian rivers**. The project tests how well routinely measured water-quality variables predict DO at monitoring stations excluded from model training.

The selected XGBoost model achieved **1.045 mg/L mean absolute error (MAE)** and **R² = 0.189** across **8,324 station-days at 276 stations**. Performance was strongest near the centre of the observed range. The model usually overestimated low DO and underestimated high DO.

**Project status:** Phases 0–5 are complete. Phase 5 closed on 13 October 2026. Phase 6 has yet to start. [Project manifest](PROJECT_MANIFEST.md) · [Detailed progress log](PROJECT_PROGRESS.md)

## Data and validation

| Item | Study design |
| --- | --- |
| Source | Global River Water Quality Archive (GRQA) v1.4, GEMSTAT India records, 2000–2021 |
| Analysis unit | One station on one calendar date, using the median for repeated measurements of each parameter |
| Target | Dissolved oxygen in mg/L |
| Primary predictors | Water temperature, pH, nitrate-N, nitrite-N, and total phosphorus |
| Secondary predictors | Ammonium-N (NH₄-N) and chemical oxygen demand (COD), tested on subsets with matching measurements |
| Validation | Five fixed GroupKFold splits by station. Each station appears in one validation fold. Station IDs, dates, coordinates, and quality-control fields stay out of the model inputs. |
| Scoring | Pooled out-of-fold (OOF) predictions, one per station-day. MAE, RMSE, R², and Spearman correlation. |

The primary analysis retained flagged and unusual measurements. Phase 5 tested how excluding them affected performance. [Data registry](docs/data_registry.csv) · [Data preparation handoff](docs/handoffs/phase_02_handoff.md) · [Saved station folds](data/processed/station_fold_assignments.csv)

## Completed work

| Phase | What we did | Records |
| --- | --- | --- |
| 0 · Research design | Defined the prediction question, screened candidate datasets, selected GRQA/GEMSTAT India, and set the unseen-station validation goal. | [Research plan](docs/phase_00_research_plan.md) · [Handoff](docs/handoffs/phase_00_handoff.md) |
| 1 · Data audit | Checked schemas, units, missingness, repeated measurements, quality flags, extreme values, and station coverage. Documented pH method differences, unavailable detection-limit information, and the 2020–2021 monitoring shift. | [Handoff](docs/handoffs/phase_01_handoff.md) · [Approved decisions](outputs/phase_01/phase_01_scientific_decisions_approved.md) |
| 2 · Data preparation | Built the station-day dataset, saved the target, feature matrices and metadata, and verified row alignment, group separation, and leakage controls. | [Handoff](docs/handoffs/phase_02_handoff.md) · [Leakage audit](outputs/phase_02/leakage_audit.csv) |
| 3 · Exploratory analysis | Examined DO and predictor distributions, sampling across stations and years, seasonal and drainage-region patterns, predictor relationships, and conditions associated with low DO. | [Handoff](docs/handoffs/phase_03_handoff.md) · [Analysis outputs](outputs/phase_03) |
| 4 · Model comparison | Compared a training-fold mean, standardized linear regression, Random Forest, and two XGBoost configurations on identical folds. Selected the XGBoost baseline and verified that the saved full-data model reloads. | [Handoff](docs/handoffs/phase_04_handoff.md) · [Selection record](outputs/phase_04/primary_model_selection.md) |
| 5 · Evaluation and interpretation | Reproduced the frozen OOF results, analysed subgroup and tail errors, calculated SHAP values for the full-data model, ran five sensitivity analyses, and passed all ten closure checks. | [Handoff](docs/handoffs/phase_05_handoff.md) · [Readiness checks](outputs/phase_05/phase_05_readiness_final.csv) |

## Held-out-station results

All five experiments used the same 8,324 station-days and fixed station folds. Scores below pool the held-out predictions. [Full model comparison](outputs/phase_04/model_comparison.csv)

| Experiment | Model | MAE (mg/L) ↓ | RMSE (mg/L) ↓ | R² ↑ | Spearman ↑ |
| --- | --- | ---: | ---: | ---: | ---: |
| EXP_001 | Training-fold mean | 1.158 | 1.636 | −0.001 | −0.007 |
| EXP_002 | Standardized linear regression | 1.082 | 1.564 | 0.085 | 0.363 |
| EXP_003 | Random Forest baseline | 1.049 | 1.480 | 0.180 | 0.415 |
| **EXP_004** | **XGBoost baseline (selected)** | **1.045** | **1.472** | **0.189** | **0.412** |
| EXP_005 | XGBoost with nested depth tuning | 1.046 | 1.475 | 0.186 | 0.408 |

- **Errors at the extremes.** The standard deviation of predicted DO was 47.4% of the observed DO standard deviation. The model overpredicted 99.7% of the 359 lower-tail observations (MAE 3.768 mg/L) and underpredicted all 138 upper-tail observations (MAE 3.712 mg/L). [Prediction diagnostics](outputs/phase_05/observed_vs_predicted_and_residual_diagnostics.png) · [Error by DO range](outputs/phase_05/target_range_performance.csv)
- **Model interpretation.** Total phosphorus, temperature, and pH had the largest mean absolute SHAP values in the full-data model. These values describe how the fitted model used those features. [SHAP summary](outputs/phase_05/shap_global_importance.csv) · [Beeswarm plot](outputs/phase_05/shap_beeswarm.png)
- **Sensitivity checks.** Excluding flagged or unusual observations and changing the pH method caused small performance changes in matched comparisons. Training on pre-2020 data increased 2020–2021 held-out MAE from 1.157 to 1.290 mg/L. [Sensitivity results](outputs/phase_05/robustness_summary.csv)
- **Additional predictors.** On matched subsets, adding NH₄-N reduced MAE by 0.028 mg/L across 4,991 station-days. Adding COD reduced MAE by 0.082 mg/L across 4,303 station-days. The joint variant reduced MAE by 0.094 mg/L across 3,455 station-days. [Feature-set comparison](outputs/phase_05/sens_05_secondary_feature_comparison.csv)

## Scope and limitations

The primary scores describe same-day estimation at unseen GEMSTAT stations within the study population. Uneven monitoring coverage, a shift in station composition in 2020–2021, incomplete drainage labels, and errors at both DO extremes limit how far these results extend. Flow, reaeration, and organic loading are possible explanations for errors. Their effects remain untested in this study. [Environmental interpretation](outputs/phase_05/environmental_interpretation_record.csv)

## Reproduction

- **Review the results.** The repository includes the [processed data](data/processed), [saved folds](data/processed/fold_assignments.csv), [selected model's OOF predictions](outputs/phase_04/experiments/EXP_004/oof_predictions.csv), and [full-data XGBoost model](outputs/phase_04/primary_model/EXP_004_full_data_model.ubj).
- **Rerun the analysis.** Open the notebooks in Google Colab, mount Google Drive, and point the notebook's repository path to your checkout. For the primary analysis, start with the processed data and saved folds. Install the base requirements and add `xgboost` for Phases 4–5 and `shap` for Phase 5. The pH-method sensitivity check also reads the raw `pH_GRQA.csv`. [Notebooks](notebooks) · [Base requirements](requirements.txt)
- **Rebuild from source.** Download the GRQA v1.4 data and metadata. Place them under `data/raw/GRQA/` using the filenames and layout in the data registry. Run the dataset audit and preparation notebooks before the later phases. The raw GRQA files are Git-ignored. [GRQA v1.4 release](https://zenodo.org/records/15335450) · [Data registry](docs/data_registry.csv) · [Preparation notebook](notebooks/phase_02_data_preparation/01_build_analysis_ready_dataset.ipynb)

Research choices and provenance are recorded in the [decision log](docs/decisions/decision_log.md) and [artifact registry](docs/artifact_registry.csv).
