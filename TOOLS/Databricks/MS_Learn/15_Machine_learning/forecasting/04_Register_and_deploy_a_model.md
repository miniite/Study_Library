---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/forecasting/04_Register_and_deploy_a_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Forecasting with AutoML (classic compute) - Register and deploy a model

[← Run the experiment and monitor the results](<03_Run_the_experiment_and_monitor_the.md>) · [overview ↑](<_index.md>) · section 4/4 of [Forecasting with AutoML (classic compute)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use AutoML to automatically finding the best forecasting algorithm and hyperparameter configuration to predict values based on time-series data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Register and deploy your model using the AutoML UI. When a run completes, the top row shows the best model based on the primary metric.

1. Select the link in the **Models** column for the model you want to register.
2. Select ![register model button](<../../_media/register_model_button_94d645_e250f8.png>) to register it to Unity Catalog or [Model Registry](<../manage_model_lifecycle/_index.md>).

   Note

   Databricks recommends you register models to Unity Catalog for the latest features.
3. After registration, you can deploy the model to a [custom model serving endpoint](<../create_manage_serving_endpoints/_index.md>).

### No module named 'pandas.core.indexes.numeric

When serving a model built using AutoML with Model Serving, you may get the error: `No module named 'pandas.core.indexes.numeric`.

This is due to an incompatible `pandas` version between AutoML and the model serving endpoint environment. You can resolve this error by running the [add-pandas-dependency.py script](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/add-pandas-dependency.py). The script edits the `requirements.txt` and `conda.yaml` for your logged model to include the appropriate `pandas` dependency version: `pandas==1.5.3`

1. Modify the script to include the `run_id` of the MLflow run where your model was logged.
2. Re-register the model to Unity Catalog or the model registry.
3. Try serving the new version of the MLflow model.

## Next steps

- [Forecasting API](<../forecasting_train_api.md>)
- [Forecasting data preparation settings](<../forecasting_data_prep.md>)
- [Forecast with covariates](<../automl_covariate_forecast.md>)
