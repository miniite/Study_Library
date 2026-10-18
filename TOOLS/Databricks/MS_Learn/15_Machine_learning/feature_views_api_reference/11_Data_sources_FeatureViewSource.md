---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/11_Data_sources_FeatureViewSource"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Data sources - `FeatureViewSource`

[← Data sources - `RequestSource`](<10_Data_sources_RequestSource.md>) · [Training and inference API →](<12_Training_and_inference_API.md>) · section 11/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`FeatureViewSource` uses the outputs of other Feature Views as inputs to a `CustomUDF`. Chaining features creates a directed acyclic graph (DAG). For example, a margin feature can combine revenue and cost aggregates, and another feature can transform the margin.

Use `databricks-feature-engineering` version 0.18.0 or later for `FeatureViewSource`.

Pass a list of `Feature` objects to `features`, not feature-name strings. Retrieve registered features with `get_feature`. In `input_bindings`, use each registered feature's `full_name`. For a local, unregistered feature, use its `name` instead.

The following example assumes two registered features, `revenue_sum_7d` and `cost_sum_7d`, that return `DOUBLE` values by `customer_id` and use `event_time` for point-in-time computation:

```python
from databricks.feature_engineering import FeatureEngineeringClient
from databricks.feature_engineering.entities import CustomUDF, FeatureViewSource

fe = FeatureEngineeringClient()
revenue = fe.get_feature(full_name="main.ecommerce.revenue_sum_7d")
cost = fe.get_feature(full_name="main.ecommerce.cost_sum_7d")

spark.sql("""
CREATE OR REPLACE FUNCTION main.ecommerce.margin_udf(revenue DOUBLE, cost DOUBLE)
RETURNS DOUBLE
LANGUAGE PYTHON
AS $$
import math

if revenue is None or cost is None:
    return None
if not math.isfinite(revenue) or not math.isfinite(cost) or revenue <= 0:
    return None
return (revenue - cost) / revenue
$$
""")

margin = fe.create_feature(
    source=FeatureViewSource(features=[revenue, cost]),
    function=CustomUDF(
        function_name="main.ecommerce.margin_udf",
        input_bindings={"revenue": revenue.full_name, "cost": cost.full_name},
    ),
    catalog_name="main",
    schema_name="ecommerce",
    name="margin",
)
```

The following restrictions apply:

- Only `CustomUDF` is supported as the function. Upstream features can be aggregations, column selections, or other `CustomUDF` features.
- Omit `entity` and `timeseries_column` on the derived feature. Each upstream feature retains its own entity, timestamp, and window definition.
- A feature has one source. To combine a request value with a table-backed feature, define a `RequestSource` feature and reference both through `FeatureViewSource`.
- Every declared upstream feature must be used in `input_bindings`. Cycles are not allowed.
- Register upstream features before registering the derived feature. Local, unregistered graphs can be used with `create_training_set` for experimentation.
- For training or serving, you need the [`READ FEATURE` or `MANAGE`](#access-control) privilege on the derived feature and its transitive upstream features. Use distinct feature names across the graph for registration and serving, even across catalogs or schemas.
- A feature may reference up to 20 direct upstream features. Registered graphs support a maximum depth of five features along a dependency path, including the base feature.
- `FeatureViewSource` features cannot be materialized or evaluated with `compute_features`. Use `create_training_set` to evaluate them offline. For online serving, materialize the supported table-backed upstream features instead.

For dependency evaluation and output selection, see [Train with FeatureViewSource features](<../train_with_declarative_features/_index.md>). For deployment, see [Serve derived features](<../serve_declarative_features/_index.md>).
