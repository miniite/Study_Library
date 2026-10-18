---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_profiling/02_How_data_profiling_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data profiling - How data profiling works

[← Why use data profiling?](<01_Why_use_data_profiling.md>) · [Limitations →](<03_Limitations.md>) · section 2/4 of [Data profiling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about data profiling, which lets you monitor all of the tables in your account and track the performance of machine learning models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To profile a table, you create a profile attached to the table. To profile the performance of a machine learning model, you attach the profile to an inference table that holds the model's inputs and corresponding predictions.

Data profiling provides the following types of analysis: time series, inference, and snapshot.

| Profile type | Description |
| --- | --- |
| Time series | Use for tables that contain a time series dataset based on a timestamp column. Profiling computes data quality metrics across time-based windows of the time series. |
| Inference | Use for tables that contain the request log for a model. Each row is a request, with columns for the timestamp , the model inputs, the corresponding prediction, and (optional) ground-truth label. Profiling compares model performance and data quality metrics across time-based windows of the request log. |
| Snapshot | Use for all other types of tables. Profiling calculates data quality metrics over all data in the table. The complete table is processed with every refresh. The maximum table size for a snapshot profile is 4TB. For larger tables, use time series profiles instead. |

This section briefly describes the input tables used by data profiling and the metric tables it produces. The diagram shows the relationship between the input tables, the metric tables, the profile, and the dashboard.

![Data profiling diagram](<../../_media/lakehouse_monitoring_c77e8d_4ee7c9.png>)

### Primary table and baseline table

In addition to the table to be profiled, called the “primary table”, you can optionally specify a baseline table to use as a reference for measuring drift, or the change in values over time. A baseline table is useful when you have a sample of what you expect your data to look like. The idea is that drift is then computed relative to expected data values and distributions.

The baseline table should contain a dataset that reflects the expected quality of the input data, in terms of statistical distributions, individual column distributions, missing values, and other characteristics. It should match the schema of the profiled table. The exception is the timestamp column for tables used with time series or inference profiles. If columns are missing in either the primary table or the baseline table, profiling uses best-effort heuristics to compute the output metrics.

For profiles that use a snapshot profile, the baseline table should contain a snapshot of the data where the distribution represents an acceptable quality standard. For example, on grade distribution data, one might set the baseline to a previous class where grades were distributed evenly.

For profiles that use a time series profile, the baseline table should contain data that represents time windows where data distributions represent an acceptable quality standard. For example, on weather data, you might set the baseline to a week, month, or year where the temperature was close to expected normal temperatures.

For profiles that use an inference profile, a good choice for a baseline is the data that was used to train or validate the model being profiled. In this way, users can be alerted when the data has drifted relative to what the model was trained and validated on. This table should contain the same feature columns as the primary table, and additionally should have the same `model_id_col` that was specified for the primary table's InferenceLog so that the data is aggregated consistently. Ideally, the test or validation set used to evaluate the model should be used to ensure comparable model quality metrics.

### Metric tables and dashboard

Profiling creates two metric tables and a dashboard. Metric values are computed for the entire table, and for the time windows and data subsets (or “slices”) that you specify when you create the profile. In addition, for inference analysis, metrics are computed for each model ID. For more details about the metric tables, see [Data profiling metric tables](<../monitor_output/_index.md>).

- The profile metric table contains summary statistics. See the [profile metrics table schema](<../monitor_output/_index.md>).
- The drift metrics table contains statistics related to the data's drift over time. If a baseline table is provided, drift is also profiled relative to the baseline values. See the [drift metrics table schema](<../monitor_output/_index.md>).

The metric tables are Delta tables and are stored in a Unity Catalog schema that you specify. You can view these tables using the Databricks UI, query them using Databricks SQL, and create dashboards and alerts based on them.

For each profile, Databricks automatically creates a dashboard to help you visualize and present the profile results. The dashboard is fully customizable. See [Dashboards](<../../16_Business_intelligence/dashboards.md>).
