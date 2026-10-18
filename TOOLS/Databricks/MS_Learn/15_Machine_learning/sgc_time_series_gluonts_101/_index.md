---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_time_series_gluonts_101"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Forecasting time series with GluonTS

**Learn page, split into 8 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101)

<!-- explainer:start -->
> **From Microsoft Learn** - Forecast probabilistic time series on AI Runtime (serverless GPU) with GluonTS deep learning models, including evaluation metrics and checkpoint management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-time-series-gluonts-101); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-time-series-gluonts-101.html)

Run probabilistic time series forecasting with [GluonTS](https://ts.gluon.ai/stable/) on AI Runtime. GluonTS is a Python library focused on deep learning-based approaches for time series modeling.

GluonTS provides a toolkit for forecasting and anomaly detection, with pre-built implementations of state-of-the-art [models](https://ts.gluon.ai/stable/getting_started/models.html). It supports both PyTorch and MXNet implementations and includes essential components like neural network architectures, feature processing, and [evaluation metrics](https://ts.gluon.ai/stable/api/gluonts/gluonts.evaluation.html).

The notebook covers:

- Loading and preparing electricity consumption data
- Creating train/test splits for backtesting
- Training a DeepAR model for forecasting
- Evaluating predictions with confidence intervals
- Saving and loading model checkpoints

Note

This example requires the Databricks AI environment version 6 or above.

## Sections (read in order)

1. [Connect to serverless GPU compute + Configure Unity Catalog storage for model checkpoints](<01_Connect_to_serverless_GPU_compute.md>)
2. [Import required libraries](<02_Import_required_libraries.md>)
3. [Load electricity consumption dataset](<03_Load_electricity_consumption_datas.md>)
4. [Configure prediction parameters](<04_Configure_prediction_parameters.md>)
5. [Convert data to GluonTS format](<05_Convert_data_to_GluonTS_format.md>)
6. [Create train/test split for backtesting](<06_Create_train_test_split_for_backte.md>)
7. [Train a DeepAR model](<07_Train_a_DeepAR_model.md>)
8. [Resume training from checkpoint](<08_Resume_training_from_checkpoint.md>)
