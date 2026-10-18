---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/train_with_declarative_features/04_Train_with_FeatureViewSource_featu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train models with Feature Views - Train with FeatureViewSource features

[← Training with RequestSource features](<03_Training_with_RequestSource_featur.md>) · [Custom UDF dependencies →](<05_Custom_UDF_dependencies.md>) · section 4/6 of [Train models with Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Train machine learning models with Databricks Feature Views, using create\_training\_set for point-in-time correct feature computation and automatic lookup.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/train-with-declarative-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[`FeatureViewSource`](<../feature_views_api_reference/_index.md>) lets a `CustomUDF` consume other feature outputs, including derived features. Pass the outputs you want to `create_training_set`. You do not need to list their intermediate dependencies.

For each input row, Azure Databricks resolves the full dependency graph:

1. Computes table-backed upstream features using their entity keys, timestamps, and window definitions. It uses compatible offline materializations when available.
2. Reads required request columns from the input DataFrame and evaluates request-backed features.
3. Evaluates derived features in dependency order, so each UDF receives its upstream results.

The derived feature does not introduce another time window or point-in-time lookup. Its upstream features retain their own time semantics. The DataFrame must contain the entity, timestamp, and request columns needed by those upstreams, even when only the final derived feature is requested.

For example, use the registered [margin feature](<../feature_views_api_reference/_index.md>), which combines `revenue_sum_7d` and `cost_sum_7d`:

```python
from databricks.feature_engineering import FeatureEngineeringClient

fe = FeatureEngineeringClient()
margin = fe.get_feature(full_name="main.ecommerce.margin")

# labeled_df contains customer_id, event_time, and label.
training_set = fe.create_training_set(
    df=labeled_df,
    features=[margin],
    label="label",
    exclude_columns=["customer_id", "event_time"],
)
training_df = training_set.load_df()
```

The result contains `label` and `margin`. The revenue and cost features are computed but are not returned as extra columns. To include revenue in the training data, retrieve it with `revenue = fe.get_feature(full_name="main.ecommerce.revenue_sum_7d")` and pass `features=[margin, revenue]`. This also applies to multi-level chains: requesting the final feature does not return each intermediate output.

You can combine request-backed, table-backed, and derived features in the same `features` list. To combine their values inside one UDF, represent the request values as features and reference them alongside table-backed features in a `FeatureViewSource`.

For experimentation, construct local `Feature` objects, including their upstream graph, without registering them. Use `create_training_set`, optionally with `label=None`, to inspect the results. `compute_features` does not support `RequestSource` or `FeatureViewSource`.

Note

The [limit of five Unity Catalog UDF calls per query](<../../23_Developers/unity_catalog/_index.md>) also applies to training queries. Count the UDF calls needed by the full dependency graph, not only the features requested as outputs. This query limit is separate from the graph's depth limit.
