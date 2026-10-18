---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views/06_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views - Limitations

[← Common patterns](<05_Common_patterns.md>) · [overview ↑](<_index.md>) · section 6/6 of [Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Define and compute features using Databricks Feature Views with time-windowed aggregations, column selections, and request-time data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Names of entity and timeseries columns must match between the training (labeled) dataset and the feature definitions when used in the `create_training_set` API.
- The column name used as the `label` column in the training dataset should not exist in the source tables used for defining `Feature`s.
- A limited list of functions (UDAFs) is supported in the `create_feature` API. See [Supported functions](<../feature_views_api_reference/_index.md>).
- Entity columns cannot be of type `DATE` or `TIMESTAMP`.
- `RequestSource` supports only scalar data types defined in `ScalarDataType` (`INTEGER`, `FLOAT`, `BOOLEAN`, `STRING`, `DOUBLE`, `LONG`, `TIMESTAMP`, `DATE`, `SHORT`). Complex types such as arrays, maps, and structs are not supported.
- `RequestSource` does not support aggregation functions or time windows. Only `ColumnSelection` functions can be used.
- The set of entity column names, timeseries column names, and request feature column names must be globally unique across all sources in a training set or serving endpoint.

- `score_batch` might not succeed on serverless compute. Work around this by using a [classic compute](<../../18_Compute/use_compute.md>) cluster running Databricks Runtime 17.0 ML or above.

For materialization-specific limitations, see [Limitations](<../materialized_features/08_Limitations.md#limitations>).
