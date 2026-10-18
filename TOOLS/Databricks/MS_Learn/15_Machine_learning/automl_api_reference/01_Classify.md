---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/automl_api_reference/01_Classify"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AutoML Python API reference - Classify

[← overview](<_index.md>) · [Regress →](<02_Regress.md>) · section 1/6 of [AutoML Python API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to create AutoML runs using the AutoML API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `databricks.automl.classify` method configures an AutoML run to train a classification model.

Note

The `max_trials` parameter is deprecated in Databricks Runtime 10.4 ML and is not supported in Databricks Runtime 11.0 ML and above. Use `timeout_minutes` to control the duration of an AutoML run.

```python
databricks.automl.classify(
  dataset: Union[pyspark.sql.DataFrame, pandas.DataFrame, pyspark.pandas.DataFrame, str],
  *,
  target_col: str,
  primary_metric: str = "f1",
  data_dir: Optional[str] = None,
  experiment_dir: Optional[str] = None,                             # :re[DBR] 10.4 LTS ML and above
  experiment_name: Optional[str] = None,                            # :re[DBR] 12.1 ML and above
  exclude_cols: Optional[List[str]] = None,                         # :re[DBR] 10.3 ML and above
  exclude_frameworks: Optional[List[str]] = None,                   # :re[DBR] 10.3 ML and above
  feature_store_lookups: Optional[List[Dict]] = None,               # :re[DBR] 11.3 LTS ML and above
  imputers: Optional[Dict[str, Union[str, Dict[str, Any]]]] = None, # :re[DBR] 10.4 LTS ML and above
  pos_label: Optional[Union[int, bool, str]] = None,                 # :re[DBR] 11.1 ML and above
  time_col: Optional[str] = None,
  split_col: Optional[str] = None,                                  # :re[DBR] 15.3 ML and above
  sample_weight_col: Optional[str] = None                           # :re[DBR] 15.4 ML and above
  max_trials: Optional[int] = None,                                 # :re[DBR] 10.5 ML and below
  timeout_minutes: Optional[int] = None,
) -> AutoMLSummary
```

### Classify parameters

| Parameter name | Type | Description |
| --- | --- | --- |
| `dataset` | `str`, `pandas.DataFrame`, `pyspark.DataFrame`, `pyspark.sql.DataFrame` | Input table name or DataFrame that contains training features and target. Table name can be in format “<database\_name>.<table\_name>” or “<schema\_name>.<table\_name>” for non Unity Catalog tables. |
| `target_col` | `str` | Column name for the target label. |
| `primary_metric` | `str` | Metric used to evaluate and rank model performance. Supported metrics for regression: “r2” (default), “mae”, “rmse”, “mse” Supported metrics for classification: “f1” (default), “log\_loss”, “precision”, “accuracy”, “roc\_auc” |
| `data_dir` | `str` of format `dbfs:/<folder-name>` | Optional. [DBFS](<../../06_Data_guides/dbfs.md>) path used to store the training dataset. This path is visible to both driver and worker nodes. Databricks recommends leaving this field empty, so AutoML can save the training dataset as an MLflow artifact. If a custom path is specified, the dataset does not inherit the AutoML experiment's access permissions. |
| `experiment_dir` | `str` | Optional. Path to the directory in the workspace to save the generated notebooks and experiments. If you are using a compute resource assigned to a group, set this to a folder that the group has permission to write to. Default: `/Users/<username>/databricks_automl/` |
| `experiment_name` | `str` | Optional. Name for the MLflow experiment that AutoML creates. Default: Name is automatically generated. |
| `exclude_cols` | `List[str]` | Optional. List of columns to ignore during AutoML calculations. Default: [] |
| `exclude_frameworks` | `List[str]` | Optional. List of algorithm frameworks that AutoML should not consider as it develops models. Possible values: empty list, or one or more of “sklearn”, “lightgbm”, “xgboost”. Default: [] (all frameworks are considered) |
| `feature_store_lookups` | `List[Dict]` | Optional. List of dictionaries that represent features from Feature Store for data augmentation. Valid keys in each dictionary are:   - `table_name` (str): Required. Name of the feature table. - `lookup_key` (list or str): Required. Column name(s) to use as key when joining the feature table with the data passed in the `dataset` param. The order of the column names must match the order of the primary keys of the feature table. - `timestamp_lookup_key` (str): Required if the specified table is a [time series feature table](<../time_series/_index.md>). The column name to use when performing point-in-time lookup on the feature table with the data passed in the `dataset` param.   Default: [] |
| `imputers` | `Dict[str, Union[str, Dict[str, Any]]]` | Optional. Dictionary where each key is a column name, and each value is a string or dictionary describing the imputation strategy. If specified as a string, the value must be one of “mean”, “median”, or “most\_frequent”. To impute with a known value, specify the value as a dictionary `{"strategy": "constant", "fill_value": <desired value>}`. You can also specify string options as dictionaries, for example `{"strategy": "mean"}`. If no imputation strategy is provided for a column, AutoML selects a default strategy based on column type and content. If you specify a non-default imputation method, AutoML does not perform semantic type detection. Default: {} |
| `pos_label` | `Union[int, bool, str]` | (Classification only) The positive class. This is useful for calculating metrics such as precision and recall. Should only be specified for binary classification problems. |
| `time_col` | `str` | Available in Databricks Runtime 10.1 ML and above. Optional. Column name for a time column. If provided, AutoML tries to split the dataset into training, validation, and test sets chronologically, using the earliest points as training data and the latest points as a test set. Accepted column types are timestamp and integer. With Databricks Runtime 10.2 ML and above, string columns are also supported. If column type is string, AutoML tries to convert it to timestamp using semantic detection. If the conversion fails, the AutoML run fails. |
| `split_col` | `str` | Optional. Column name for a split column. Only available in Databricks Runtime 15.3 ML and above for API workflows. If provided, AutoML tries to split train/validate/test sets by user-specified values, and this column is automatically excluded from training features. Accepted column type is string. The value of each entry in this column must be one of the following: “train”, “validate”, or “test”. |
| `sample_weight_col` | `str` | Available in Databricks Runtime 15.4 ML and above for classification API workflows. Optional. Column name in the dataset that contains the sample weights for each row. Classification supports per-class sample weights. These weights adjust the importance of each class during model training. Each sample within a class must have the same sample weight and weights must be non-negative decimal or integer values, ranging from 0 to 10,000. Classes with higher sample weights are considered more important, and have a greater influence on the learning algorithm. If this column is not specified, all classes are assumed to have equal weight. |
| `max_trials` | `int` | Optional. Maximum number of trials to run. This parameter is available in Databricks Runtime 10.5 ML and below, but is deprecated starting in Databricks Runtime 10.3 ML. In Databricks Runtime 11.0 ML and above, this parameter is not supported. Default: 20 If timeout\_minutes=None, AutoML runs the maximum number of trials. |
| `timeout_minutes` | `int` | Optional. Maximum time to wait for AutoML trials to complete. Longer timeouts allow AutoML to run more trials and identify a model with better accuracy. Default: 120 minutes Minimum value: 5 minutes An error is reported if the timeout is too short to allow at least one trial to complete. |
