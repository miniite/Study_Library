---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/forecasting/02_Advanced_configurations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Forecasting with AutoML (classic compute) - Advanced configurations

[← Set up forecasting experiment with the UI + Configure the AutoML experiment](<01_Set_up_forecasting_experiment_with.md>) · [Run the experiment and monitor the results →](<03_Run_the_experiment_and_monitor_the.md>) · section 2/4 of [Forecasting with AutoML (classic compute)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use AutoML to automatically finding the best forecasting algorithm and hyperparameter configuration to predict values based on time-series data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Open the **Advanced Configuration (optional)** section to access these parameters.

- The evaluation metric is the [primary metric](<../automl_api_reference/_index.md>) used to score the runs.
- In Databricks Runtime 10.4 LTS ML and above, you can exclude training frameworks from consideration. By default, AutoML trains models using frameworks listed under [AutoML algorithms](<../automl.md#automl-algorithm>).
- You can edit the stopping conditions. Default stopping conditions are:
  - For forecasting experiments, stop after 120 minutes.
  - In Databricks Runtime 10.4 LTS ML and below, for classification and regression experiments, stop after 60 minutes or after completing 200 trials, whichever happens first. For Databricks Runtime 11.0 ML and above, the number of trials is not used as a stopping condition.
  - In Databricks Runtime 10.4 LTS ML and above, for classification and regression experiments, AutoML incorporates early stopping; it stops training and tuning models if the validation metric is no longer improving.
- In Databricks Runtime 10.4 LTS ML and above, you can select a `time column` to split the data for training, validation, and testing in chronological order (applies only to [classification](<../classification_data_prep.md#control-automl-split>) and [regression](<../regression_data_prep.md#control-automl-split>)).
- Databricks recommends leaving the **Data directory** field empty. Not populating this field triggers the default behavior of securely storing the dataset as an MLflow artifact. A [DBFS](<../../06_Data_guides/dbfs.md>) path can be specified, but in this case, the dataset does not inherit the AutoML experiment's access permissions.
