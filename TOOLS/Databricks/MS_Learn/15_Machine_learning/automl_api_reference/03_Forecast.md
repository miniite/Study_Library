---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/automl_api_reference/03_Forecast"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AutoML Python API reference - Forecast

[← Regress](<02_Regress.md>) · [Import notebook →](<04_Import_notebook.md>) · section 3/6 of [AutoML Python API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to create AutoML runs using the AutoML API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `databricks.automl.forecast` method configures an AutoML run for training a forecasting model. This method returns an [AutoMLSummary](#automlsummary).
To use Auto-ARIMA, the time series must have a regular frequency (that is, the interval between any two points must be the same throughout the time series). The frequency must match the frequency unit specified in the API call. AutoML handles missing time steps by filling in those values with the previous value.

```python
databricks.automl.forecast(
  dataset: Union[pyspark.sql.DataFrame, pandas.DataFrame, pyspark.pandas.DataFrame, str],
  *,
  target_col: str,
  time_col: str,
  primary_metric: str = "smape",
  country_code: str = "US",                                         # :re[DBR] 12.0 ML and above
  frequency: str = "D",
  horizon: int = 1,
  data_dir: Optional[str] = None,
  experiment_dir: Optional[str] = None,
  experiment_name: Optional[str] = None,                            # :re[DBR] 12.1 ML and above
  exclude_frameworks: Optional[List[str]] = None,
  feature_store_lookups: Optional[List[Dict]] = None,               # :re[DBR] 12.2 LTS ML and above
  identity_col: Optional[Union[str, List[str]]] = None,
  sample_weight_col: Optional[str] = None,                          # :re[DBR] 16.0 ML and above
  output_database: Optional[str] = None,                            # :re[DBR] 10.5 ML and above
  timeout_minutes: Optional[int] = None,
) -> AutoMLSummary
```

### Forecasting parameters

| Parameter name | Type | Description |
| --- | --- | --- |
| `dataset` | `str`, `pandas.DataFrame`, `pyspark.DataFrame`, `pyspark.sql.DataFrame` | Input table name or DataFrame that contains training features and target. Table name can be in format “..” or “.” for non Unity Catalog tables |
| `target_col` | `str` | Column name for the target label. |
| `time_col` | `str` | Name of the time column for forecasting. |
| `primary_metric` | `str` | Metric used to evaluate and rank model performance. Supported metrics: “smape” (default), “mse”, “rmse”, “mae”, or “mdape”. |
| `country_code` | `str` | Available in Databricks Runtime 12.0 ML and above. Only supported by the Prophet forecasting model. Optional. Two-letter country code that indicates which country's holidays the forecasting model should use. To ignore holidays, set this parameter to an empty string (“”). [Supported countries](https://pypi.org/project/holidays/). Default: US (United States holidays). |
| `frequency` | `str` | Frequency of the time series for forecasting. This is the period with which events are expected to occur. The default setting is “D” or daily data. Be sure to change the setting if your data has a different frequency. Possible values: “W” (weeks) “D” / “days” / “day” “hours” / “hour” / “hr” / “h” “m” / “minute” / “min” / “minutes” / “T” “S” / “seconds” / “sec” / “second” The following are only available with Databricks Runtime 12.0 ML and above: “M” / “month” / “months” “Q” / “quarter” / “quarters” “Y” / “year” / “years” Default: “D” |
| `horizon` | `int` | Number of periods into the future for which forecasts should be returned. The units are the time series frequency. Default: 1 |
| `data_dir` | `str` of format `dbfs:/<folder-name>` | Optional. [DBFS](<../../06_Data_guides/dbfs.md>) path used to store the training dataset. This path is visible to both driver and worker nodes. Databricks recommends leaving this field empty, so AutoML can save the training dataset as an MLflow artifact. If a custom path is specified, the dataset does not inherit the AutoML experiment's access permissions. |
| `experiment_dir` | `str` | Optional. Path to the directory in the workspace to save the generated notebooks and experiments. Default: `/Users/<username>/databricks_automl/` |
| `experiment_name` | `str` | Optional. Name for the MLflow experiment that AutoML creates. Default: Name is automatically generated. |
| `exclude_frameworks` | `List[str]` | Optional. List of algorithm frameworks that AutoML should not consider as it develops models. Possible values: empty list, or one or more of “prophet”, “arima”. Default: [] (all frameworks are considered) |
| `feature_store_lookups` | `List[Dict]` | Optional. List of dictionaries that represent features from Feature Store for [covariate data augmentation](<../automl_covariate_forecast.md>). Valid keys in each dictionary are:   - `table_name` (str): Required. Name of the feature table. - `lookup_key` (list or str): Required. Column name(s) to use as key when joining the feature table with the data passed in the `dataset` param. The order of the column names must match the order of the primary keys of the feature table. - `timestamp_lookup_key` (str): Required if the specified table is a [time series feature table](<../time_series/_index.md>). The column name to use when performing point-in-time lookup on the feature table with the data passed in the `dataset` param.   Default: [] |
| `identity_col` | `Union[str, list]` | Optional. Column(s) that identify the time series for multi-series forecasting. AutoML groups by these column(s) and the time column for forecasting. |
| `sample_weight_col` | `str` | Available in Databricks Runtime 16.0 ML and above. Only for multi-time-series workflows. Optional. Specifies the column in the dataset that contains sample weights. These weights indicate the relative importance of each time series during model training and evaluation. Time series with higher weights have a greater influence on the model. If not provided, all time series are treated with equal weight. All rows belonging to the same time series must have the same weight. Weights must be non-negative values, either decimals or integers, and be between 0 and 10,000. |
| `output_database` | `str` | Optional. If provided, AutoML saves predictions of the best model to a new table in the specified database. Default: Predictions are not saved. |
| `timeout_minutes` | `int` | Optional. Maximum time to wait for AutoML trials to complete. Longer timeouts allow AutoML to run more trials and identify a model with better accuracy. Default: 120 minutes Minimum value: 5 minutes An error is reported if the timeout is too short to allow at least one trial to complete. |
