---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/forecasting/01_Set_up_forecasting_experiment_with"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Forecasting with AutoML (classic compute) - Set up forecasting experiment with the UI + Configure the AutoML experiment

[← overview](<_index.md>) · [Advanced configurations →](<02_Advanced_configurations.md>) · section 1/4 of [Forecasting with AutoML (classic compute)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use AutoML to automatically finding the best forecasting algorithm and hyperparameter configuration to predict values based on time-series data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/forecasting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Set up forecasting experiment with the UI

You can set up a forecasting problem using the AutoML UI with the following steps:

1. In the sidebar, select **Experiments**.
2. In the **Forecasting** card, select **Start training**.

The forecasting UI defaults to [serverless forecasting](<../serverless_forecasting.md>). To access forecasting with your own compute, select **revert back to the old experience**.

1. The **Configure AutoML experiment page** displays. On this page, you configure the AutoML process, specifying the dataset, problem type, target or label column to predict, metric to use to evaluate and score the experiment runs, and stopping conditions.
2. In the **Compute** field, select a cluster running Databricks Runtime 10.0 ML or above.
3. Under **Dataset**, click **Browse**. Navigate to the table you want to use and click **Select**. The table schema appears.
4. Click in the **Prediction target** field. A dropdown menu appears, listing the columns shown in the schema. Select the column you want the model to predict.
5. Click in the **Time column** field. A drop-down appears showing the dataset columns that are of type `timestamp` or `date`. Select the column containing the time periods for the time series.
6. For multi-series forecasting, select the column(s) that identify the individual time series from the **Time series identifiers** drop-down. AutoML groups the data by these columns as different time series and trains a model for each series independently. If you leave this field blank, AutoML assumes that the dataset contains a single time series.
7. In the **Forecast horizon and frequency** fields, specify the number of time periods into the future for which AutoML should calculate forecasted values. In the left box, enter the integer number of periods to forecast. In the right box, select the units.

   Note

   To use Auto-ARIMA, the time series must have a regular frequency where the interval between any two points must be the same throughout the time series. The frequency must match the frequency unit specified in the API call or in the AutoML UI. AutoML handles missing time steps by filling in those values with the previous value.
8. In Databricks Runtime 11.3 LTS ML and above, you can save prediction results. To do so, specify a database in the **Output Database** field. Click **Browse** and select a database from the dialog. AutoML writes the prediction results to a table in this database.
9. The **Experiment name** field shows the default name. To change it, type the new name in the field.

You can also:

- Specify [additional configuration options](#advanced-config).
- Use [existing feature tables in Feature Store to augment the original input dataset](<../feature_store_integration.md>).
