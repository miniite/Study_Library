---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/gpu_classic_ml"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-classic-ml"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic machine learning

**Learn page** · `sample` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-classic-ml)

<!-- explainer:start -->
> **From Microsoft Learn** - Run classic machine learning on AI Runtime with notebook tutorials and Databricks CLI recipes for XGBoost, TabFM, and time series forecasting.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-classic-ml](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-classic-ml); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

These examples run classic machine learning tasks on AI Runtime. They show how to use GPU acceleration for traditional ML algorithms, tabular foundation models, and time series forecasting, including XGBoost regression, zero-shot prediction with TabFM, and probabilistic forecasting with GluonTS.

| Example | Interface | Description |
| --- | --- | --- |
| [XGBoost model training](<sgc_xgboost.md>) | Notebook | This notebook demonstrates how to train an XGBoost regression model on a single GPU. XGBoost can significantly benefit from GPU acceleration for large datasets. |
| [Tune XGBoost hyperparameters with Optuna](<sgc_xgboost_optuna_tuning/_index.md>) | Notebook | This notebook demonstrates hyperparameter optimization for an XGBoost classification model on a single GPU using Optuna and MLflow experiment tracking. |
| [Zero-shot tabular predictions with TabFM](<sgc_tabfm.md>) | Notebook | This notebook demonstrates zero-shot classification and regression with Google's TabFM tabular foundation model. TabFM uses in-context learning to make predictions in a single forward pass, with no fine-tuning or dataset-specific training. |
| [Time series forecasting with GluonTS](<sgc_time_series_gluonts_101/_index.md>) | Notebook | This notebook demonstrates an end-to-end workflow for probabilistic time-series forecasting of electricity consumption data with GluonTS's DeepAR model on a serverless GPU cluster. It covers data ingestion, resampling, model training, prediction, visualization, and evaluation. |
| [XGBoost training on a single GPU](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/training/xgboost-single-gpu) | CLI | Train an XGBoost classifier on the Forest CoverType dataset on one A10 GPU, log metrics to MLflow, and register the model in Unity Catalog. |
| [XGBoost hyperparameter search with Ray Tune](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/tune/hyperparameter-search-xgboost-asha) | CLI | Use Ray Tune and ASHA to search XGBoost hyperparameters across four A10 GPUs, log the best configuration to MLflow, and register the model in Unity Catalog. |
