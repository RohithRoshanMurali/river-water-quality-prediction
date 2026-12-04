# River Water Quality Prediction

![Workflow: collect river records, prepare daily data, train XGBoost on four station groups, then test on the fifth and repeat](river-water-quality-workflow.jpg)

This project asks a simple question: **How well do routine water tests estimate dissolved oxygen at river monitoring stations the model has never seen?**

Dissolved oxygen is the oxygen in water that fish and other aquatic organisms need. We used water measurements taken on the same day as the oxygen reading to see how closely a model could estimate it.

**The main result:** Our best model, XGBoost, was off by about **1.05 mg/L on average** at test stations. A simple model that always predicted the training average was off by **1.16 mg/L**. XGBoost improved on that baseline, but it still struggled with the lowest and highest oxygen readings. [Full model comparison](outputs/phase_04/model_comparison.csv)

## What data did we use?

We used Indian river records from **GEMSTAT**, published in the Global River Water Quality Archive (GRQA) v1.4. The main dataset contains **8,324 daily records from 276 monitoring stations** between **2000 and 2021**.

The model used five measurements: water temperature, pH, nitrate-N, nitrite-N, and total phosphorus. Each row represents one station on one day. When a station had several readings for the same measurement on the same day, we used the middle value (median). [Data registry](docs/data_registry.csv) · [GRQA v1.4 release](https://zenodo.org/records/15335450)

## How did we test it?

We split the stations into five groups. For each round, we trained on four groups and tested on the fifth. All records from any one station stayed together. Every model used the same groups, so the comparison tested how well each model worked at new stations. [Saved station groups](data/processed/station_fold_assignments.csv)

## What did we do?

| Phase | Work completed | Details |
| --- | --- | --- |
| 0 | Defined the research question and picked the dataset. | [Research plan](docs/handoffs/phase_00_handoff.md) |
| 1 | Checked units, missing values, repeated readings, and unusual measurements. | [Data checks](docs/handoffs/phase_01_handoff.md) |
| 2 | Built the daily dataset and saved the records and station groups used for testing. | [Data preparation](docs/handoffs/phase_02_handoff.md) |
| 3 | Looked at how oxygen levels and sampling varied across stations, years, seasons, and river regions. | [Data exploration](docs/handoffs/phase_03_handoff.md) |
| 4 | Compared five approaches, from a simple average to linear regression and tree-based models. Selected and saved XGBoost. | [Model selection](docs/handoffs/phase_04_handoff.md) |
| 5 | Checked where the model made large errors, which measurements influenced its estimates, and how results changed under different data choices. | [Final evaluation](docs/handoffs/phase_05_handoff.md) |

Phases 0–5 are complete. Phase 6 is pending. [Project progress](PROJECT_PROGRESS.md)

## What did we learn?

- **Very low and very high readings were hard to estimate.** The model almost always estimated too high for the lowest group of oxygen readings and estimated too low for every reading in the highest group. The average error was about **3.8 mg/L** in the lowest group and **3.7 mg/L** in the highest. [Errors by oxygen range](outputs/phase_05/target_range_performance.csv)
- **Three measurements influenced the model most.** Total phosphorus, temperature, and pH had the largest influence on the fitted model's estimates. What causes oxygen levels to change remains a separate scientific question. [Model interpretation](outputs/phase_05/shap_global_importance.csv)
- **Performance dropped when the monitoring period changed.** Training only on data before 2020 raised the average error on 2020–2021 test records from **1.16 to 1.29 mg/L**. Using a different pH method or removing flagged or unusual readings made smaller differences when compared on the same records. [Sensitivity checks](outputs/phase_05/robustness_summary.csv)
- **Extra water tests helped where they were available.** Ammonium and chemical oxygen demand improved estimates on the smaller sets of records with those measurements. [Extra measurement results](outputs/phase_05/sens_05_secondary_feature_comparison.csv)

Sampling varied across stations and years. The main model had only five inputs, so the study leaves open how much river flow, oxygen exchange with the air, and organic pollution might improve estimates. [Study limitations](PROJECT_MANIFEST.md)

## Explore or rerun the project

- **Explore the results.** Start with the processed data, test predictions, and error plot. [Processed data](data/processed) · [Test predictions](outputs/phase_04/experiments/EXP_004/oof_predictions.csv) · [Error plot](outputs/phase_05/observed_vs_predicted_and_residual_diagnostics.png)
- **Rerun the notebooks.** Open them in Google Colab, mount Google Drive, and set the project path to your copy of the repository. Use the saved data and station groups. Install the base packages, plus `xgboost` for Phases 4–5 and `shap` for Phase 5. The pH-method check also needs the original `pH_GRQA.csv`. [Notebooks](notebooks) · [Base packages](requirements.txt) · [Saved model](outputs/phase_04/primary_model/EXP_004_full_data_model.ubj)
- **Rebuild the data from scratch.** Download GRQA v1.4, put the source files under `data/raw/GRQA/`, and run the data-check and preparation notebooks. [Data download](https://zenodo.org/records/15335450) · [Expected files](docs/data_registry.csv)
