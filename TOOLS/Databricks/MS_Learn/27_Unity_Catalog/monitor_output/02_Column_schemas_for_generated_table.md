---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/monitor_output/02_Column_schemas_for_generated_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/monitor-output"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data profiling metric tables - Column schemas for generated tables

[← Where metric tables are located + How profile statistics are computed](<01_Where_metric_tables_are_located_Ho.md>) · [overview ↑](<_index.md>) · section 2/2 of [Data profiling metric tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn about the metric tables and dashboard created by data profiling.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/monitor-output](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/monitor-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For each column in the primary table, the metrics tables contain one row for each combination of grouping columns. The column associated with each row is shown in the column `column_name`.

For metrics based on more than one column such as model accuracy metrics, `column_name` is set to `:table`.

For profile metrics, the following grouping columns are used:

- time window
- granularity (`TimeSeries` and `InferenceLog` analysis only)
- log type - input table or baseline table
- slice key and value
- model id (`InferenceLog` analysis only)

For drift metrics, the following additional grouping columns are used:

- comparison time window
- drift type (comparison to previous window or comparison to baseline table)

The schemas of the metric tables are shown below, and are also shown in the [data profiling API reference documentation](https://api-docs.databricks.com/python/lakehouse-monitoring/latest/index.html).

### Profile metrics table schema

The following table shows the schema of the profile metrics table. Where a metric is not applicable to a row, the corresponding cell is null.

| Column name | Type | Description |
| --- | --- | --- |
| **Grouping columns** |  |  |
| window | Struct. See [1] below. | Time window. |
| granularity | string | Window duration, set by `granularities` parameter. [2] |
| model\_id\_col | string | Optional. Only used for `InferenceLog` analysis type. |
| log\_type | string | Table used to calculate metrics. BASELINE or INPUT. |
| slice\_key | string | Slice expression. NULL for default, which is all data. |
| slice\_value | string | Value of the slicing expression. |
| column\_name | string | Name of column in primary table. `:table` is a special name for metrics that apply to the whole table, such as model accuracy. |
| data\_type | string | Spark data type of `column_name`. |
| logging\_table\_commit\_version | int | Ignore. |
| monitor\_version | bigint | Version of the profile configuration used to calculate the metrics in the row. See [3] below for details. |
| **Metrics columns - summary statistics** |  |  |
| count | bigint | Number of non-null values. |
| num\_nulls | bigint | Number of null values in `column_name`. |
| avg | double | Arithmetic mean of the column, ignoring nulls. |
| quantiles | `array<double>` | Array of 1000 quantiles. See [4] below. |
| distinct\_count | bigint | Approximate number of distinct values in `column_name`. This uses the `approx_count_distinct` function, so the result may not be exact. |
| min | double | Minimum value in `column_name`. |
| max | double | Maximum value in `column_name`. |
| stddev | double | Standard deviation of `column_name`. |
| num\_zeros | bigint | Number of zeros in `column_name`. |
| num\_nan | bigint | Number of NaN values in `column_name`. |
| min\_size | double | Minimum size of arrays or structures in `column_name`. |
| max\_size | double | Maximum size of arrays or structures in `column_name`. |
| avg\_size | double | Average size of arrays or structures in `column_name`. |
| min\_len | double | Minimum length of string and binary values in `column_name`. |
| max\_len | double | Maximum length of string and binary values in `column_name`. |
| avg\_len | double | Average length of string and binary values in `column_name`. |
| frequent\_items | Struct. See [1] below. | Top 100 most frequently occurring items. |
| non\_null\_columns | `array<string>` | List of columns with at least one non-null value. |
| median | double | Median value of `column_name`. |
| percent\_null | double | Percent of null values in `column_name`. |
| percent\_zeros | double | Percent of values that are zero in `column_name`. |
| percent\_distinct | double | Percent of values that are distinct in `column_name`. |
| **Metrics columns - classification model accuracy** [5] |  |  |
| accuracy\_score | double | Accuracy of model, calculated as: Accuracy equation. Null values are ignored. |
| log\_loss | double | Log loss for classification problems, calculated as: Log loss equation. Requires `prediction_proba_col`. Predictions or labels that are NULL are ignored. |
| roc\_auc\_score | Struct. See [1] below. | ROC AUC score for binary and multi-class classification. Requires `prediction_proba_col`. Returns one-vs-one weighted and macro averaged scores. Labels or predictions that are NULL are ignored. |
| confusion\_matrix | Struct. See [1] below. |  |
| precision | Struct. See [1] below. |  |
| recall | Struct. See [1] below. |  |
| f1\_score | Struct. See [1] below. |  |
| **Metrics columns - regression model accuracy** [5] |  |  |
| mean\_squared\_error | double | Mean squared error between `prediction_col` and `label_col`. |
| root\_mean\_squared\_error | double | Root mean squared error between `prediction_col` and `label_col`. |
| mean\_average\_error | double | Mean average error between `prediction_col` and `label_col`. |
| mean\_absolute\_percentage\_error | double | Mean absolute percentage error between `prediction_col` and `label_col`. |
| r2\_score | double | R-squared score between `prediction_col` and `label_col`. |
| **Metrics columns - fairness and bias** [6] |  |  |
| predictive\_parity | double | Measures whether the two groups have equal precision across all predicted classes. `label_col` is required. |
| predictive\_equality | double | Measures whether the two groups have equal false positive rate across all predicted classes. `label_col` is required. |
| equal\_opportunity | double | Measures whether the two groups have equal recall across all predicted classes. `label_col` is required. |
| statistical\_parity | double | Measures whether the two groups have equal acceptance rate. Acceptance rate here is defined as the empirical probability to be predicted as a certain class, across all predicted classes. |

[1] Format of struct for `confusion_matrix`, `precision`, `recall`, `f1_score`, and `roc_auc_score`:

| Column name | Type |
| --- | --- |
| window | `struct<start: timestamp, end: timestamp>` |
| frequent\_items | `array<struct<item: string, count: bigint>>` |
| confusion\_matrix | `struct<prediction: string, label: string, count: bigint>` |
| precision | `struct<one_vs_all: map<string,double>, macro: double, weighted: double>` |
| recall | `struct<one_vs_all: map<string,double>, macro: double, weighted: double>` |
| f1\_score | `struct<one_vs_all: map<string,double>, macro: double, weighted: double>` |
| roc\_auc\_score | `struct<one_vs_one: struct<weighted: double, macro: double>>` |

[2] For time series or inference profiles, the profile looks back 30 days from the time the profile is created. Due to this cutoff, the first analysis might include a partial window. For example, the 30 day limit might fall in the middle of a week or month, in which case the full week or month is not included in the calculation. This issue affects only the first window.

[3] The version shown in this column is the version that was used to calculate the statistics in the row and might not be the current version of the profile. Each time you refresh the metrics, the profile attempts to recompute previously calculated metrics using the current profile configuration. The current profile version appears in the profile information returned by the API and Python Client.

[4] Sample code to retrieve the 50th percentile: `SELECT element_at(quantiles, int((size(quantiles)+1)/2)) AS p50 ...` or `SELECT quantiles[500] ...` .

[5] Only shown if the profile has `InferenceLog` analysis type and both `label_col` and `prediction_col` are provided.

[6] Only shown if the profile has `InferenceLog` analysis type and `problem_type` is `classification`.

### Drift metrics table schema

The following table shows the schema of the drift metrics table. The drift table is only generated if a baseline table is provided, or if a consecutive time window exists after aggregation according to the specified granularities. Where a metric is not applicable to a row, the corresponding cell is null.

| Column name | Type | Description |
| --- | --- | --- |
| **Grouping columns** |  |  |
| window | `struct<start: timestamp, end: timestamp>` | Time window. |
| window\_cmp | `struct<start: timestamp, end: timestamp>` | Comparison window for drift\_type `CONSECUTIVE`. |
| drift\_type | string | BASELINE or CONSECUTIVE. Whether the drift metrics compare to the previous time window or to the baseline table. |
| granularity | string | Window duration, set by `granularities` parameter. [7] |
| model\_id\_col | string | Optional. Only used for `InferenceLog` analysis type. |
| slice\_key | string | Slice expression. NULL for default, which is all data. |
| slice\_value | string | Value of the slicing expression. |
| column\_name | string | Name of column in primary table. `:table` is a special name for metrics that apply to the whole table, such as model accuracy. |
| data\_type | string | Spark data type of `column_name`. |
| monitor\_version | bigint | Version of the monitor configuration used to calculate the metrics in the row. See [8] below for details. |
| **Metrics columns - drift** |  | Differences are calculated as current window - comparison window. |
| count\_delta | double | Difference in `count`. |
| avg\_delta | double | Difference in `avg`. |
| percent\_null\_delta | double | Difference in `percent_null`. |
| percent\_zeros\_delta | double | Difference in `percent_zeros`. |
| percent\_distinct\_delta | double | Difference in `percent_distinct`. |
| non\_null\_columns\_delta | `struct<added: int, missing: int>` | Number of columns with any increase or decrease in non-null values. |
| chi\_squared\_test | `struct<statistic: double, pvalue: double>` | Chi-square test for drift in distribution. Calculated for categorical columns only. `null` for numeric columns. |
| ks\_test | `struct<statistic: double, pvalue: double>` | KS test for drift in distribution. Calculated for numeric columns only. `null` for categorical columns. |
| tv\_distance | double | Total variation distance for drift in distribution. Calculated for categorical columns only. `null` for numeric columns. |
| l\_infinity\_distance | double | L-infinity distance for drift in distribution. Calculated for categorical columns only. `null` for numeric columns. |
| js\_distance | double | Jensen–Shannon distance for drift in distribution. Calculated for categorical columns only. `null` for numeric columns. |
| wasserstein\_distance | double | Drift between two numeric distributions using the Wasserstein distance metric. Calculated for numeric columns only. `null` for categorical columns. |
| population\_stability\_index | double | Metric for comparing the drift between two numeric distributions using the population stability index metric. See [9] below for details. Calculated for numeric columns only. `null` for categorical columns. |

[7] For time series or inference profiles, the profile looks back 30 days from the time the profile is created. Due to this cutoff, the first analysis might include a partial window. For example, the 30 day limit might fall in the middle of a week or month, in which case the full week or month is not included in the calculation. This issue affects only the first window.

[8] The version shown in this column is the version that was used to calculate the statistics in the row and might not be the current version of the profile. Each time you refresh the metrics, the profile attempts to recompute previously calculated metrics using the current profile configuration. The current profile version appears in the profile information returned by the API and Python Client.

[9] The output of the population stability index is a numeric value that represents how different two distributions are. The range is [0, inf). PSI < 0.1 means no significant population change. PSI < 0.2 indicates moderate population change. PSI >= 0.2 indicates significant population change.
