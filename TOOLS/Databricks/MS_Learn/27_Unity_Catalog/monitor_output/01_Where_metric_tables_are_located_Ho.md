---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/monitor_output/01_Where_metric_tables_are_located_Ho"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/monitor-output"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data profiling metric tables - Where metric tables are located + How profile statistics are computed

[← overview](<_index.md>) · [Column schemas for generated tables →](<02_Column_schemas_for_generated_table.md>) · section 1/2 of [Data profiling metric tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about the metric tables and dashboard created by data profiling.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/monitor-output](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/monitor-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Where metric tables are located

Metric tables are saved to `{output_schema}.{table_name}_profile_metrics` and `{output_schema}.{table_name}_drift_metrics`, where:

- `{output_schema}` is the catalog and schema specified by `output_schema_name`.
- `{table_name}` is the name of the table being profiled.

Each statistic and metric in the metric tables is computed for a specified time interval (called a “window”). For `Snapshot` analysis, the time window is a single point in time corresponding to the time the metric was refreshed. For `TimeSeries` and `InferenceLog` analysis, the time window is based on the granularities specified in `create_monitor` and the values in the `timestamp_col` specified in the `profile_type` argument.

Metrics are always computed for the entire table. In addition, if you provide a slicing expression, metrics are computed for each data slice defined by a value of the expression.

For example:

`slicing_exprs=["col_1", "col_2 > 10"]`

generates the following slices: one for `col_2 > 10`, one for `col_2 <= 10`, and one for each unique value in `col1`.

Slices are identified in the metrics tables by the column names `slice_key` and `slice_value`. In this example, one slice key would be “col\_2 > 10” and the corresponding values would be “true” and “false”. The entire table is equivalent to `slice_key` = NULL and `slice_value` = NULL. Slices are defined by a single slice key.

Metrics are computed for all possible groups defined by the time windows and slice keys and values. In addition, for `InferenceLog` analysis, metrics are computed for each model id. For details, see [Column schemas for generated tables](#output_schema).

### Additional statistics for model accuracy (`InferenceLog` analysis only)

Additional statistics are calculated for `InferenceLog` analysis.

- Model quality is calculated if both `label_col` and `prediction_col` are provided.
- Slices are automatically created based on the distinct values of `model_id_col`.
- For classification models, [fairness and bias statistics](<../fairness_bias.md>) are calculated for slices that have a Boolean value.

## Query analysis and drift metrics tables

You can query the metrics tables directly. The following example is based on `InferenceLog` analysis:

```sql
SELECT
  window.start, column_name, count, num_nulls, distinct_count, frequent_items
FROM census_monitor_db.adult_census_profile_metrics
WHERE model_id = 1    -- Constrain to version 1
  AND slice_key IS NULL    -- look at aggregate metrics over the whole data
  AND column_name = "income_predicted"
ORDER BY window.start
```
