---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/06_Feature_View_API_Supported_functio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Feature View API - Supported functions

[← Feature View API - Auto-generated names](<05_Feature_View_API_Auto_generated_na.md>) · [Feature View API - Features with filter conditions →](<07_Feature_View_API_Features_with_fil.md>) · section 6/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### Aggregation functions

Note

Aggregation functions are wrapped in an `AggregationFunction` together with a time window, as described in [time windows](#time-windows). Each function takes an `input` parameter specifying the source column to aggregate.

| Function | Description | Example use case |
| --- | --- | --- |
| `Sum(input="column")` | Total of values | Per user daily app usage in minutes |
| `Avg(input="column")` | Average of values | Mean transaction amount |
| `Count(input="column")` | Number of records | Number of logins per user |
| `Min(input="column")` | Minimum value | Lowest heart rate recorded by a wearable device |
| `Max(input="column")` | Maximum value | Highest transaction amount per session |
| `StddevPop(input="column")` | Population standard deviation | Daily transaction amount variability across all customers |
| `StddevSamp(input="column")` | Sample standard deviation | Variability of ad campaign click-through rates |
| `VarPop(input="column")` | Population variance | Spread of sensor readings for IoT devices in a factory |
| `VarSamp(input="column")` | Sample variance | Spread of movie ratings over a sampled group |
| `ApproxCountDistinct(input="column", relativeSD=0.05)` | Approximate unique count | Distinct count of items purchased |
| `ApproxPercentile(input="column", percentile=0.95, accuracy=100)` | Approximate percentile | p95 response latency |
| `First(input="column")` | First value | First login timestamp |
| `Last(input="column")` | Last value | Most recent purchase amount |
| `FirstN(input="column", n=3)` | First `n` values as an array | First three products viewed in a session |
| `LastN(input="column", n=3)` | Last `n` values as an array | Three most recent support case statuses |
| `FirstDistinct(input="column", n=3)` | First `n` distinct values as an array | First three distinct product categories viewed |
| `LastDistinct(input="column", n=3)` | Last `n` distinct values as an array | Three most recent distinct merchant categories |

Note

`First`, `Last`, `FirstN`, `LastN`, `FirstDistinct`, and `LastDistinct` include null values by default. To skip nulls, add a `filter_condition` that explicitly excludes input columns that are null.

`FirstN`, `LastN`, `FirstDistinct`, and `LastDistinct` use the feature's `timeseries_column` to order input rows and return an array containing up to `n` values. The `n` parameter must be a positive integer. `FirstN` and `FirstDistinct` select values from earliest to latest. `LastN` and `LastDistinct` select values from latest to earliest, and then return the selected values in timestamp order. `FirstDistinct` and `LastDistinct` remove duplicate values while selecting values in that direction.

For example, if the source rows for an entity are ordered by `event_time` as `["A", "A", "B", "C", "B", "B"]`, the following functions return:

| Function | Result |
| --- | --- |
| `FirstN(input="event_type", n=3)` | `["A", "A", "B"]` |
| `LastN(input="event_type", n=3)` | `["C", "B", "B"]` |
| `FirstDistinct(input="event_type", n=3)` | `["A", "B", "C"]` |
| `LastDistinct(input="event_type", n=3)` | `["A", "C", "B"]` |

`FirstN`, `LastN`, `FirstDistinct`, and `LastDistinct` require `databricks-feature-engineering` version 0.17.0 or later.

#### CustomUDF

`CustomUDF` applies a registered Unity Catalog Python user-defined function (UDF) to each row. Use it to transform request inputs or combine feature values. It does not aggregate rows or define a time window.

```python
CustomUDF(
    function_name="main.ecommerce.log_amount_udf",
    input_bindings={"amount": "transaction_amount"},
)
```

`input_bindings` maps each UDF parameter name to an input. For `RequestSource`, the input is a source column name. For `FeatureViewSource`, it is an upstream feature reference. Bind every UDF parameter, including parameters with defaults. Input types must match the UDF parameter types exactly, without implicit numeric casts. Use scalar input and return types.

| Source | Behavior |
| --- | --- |
| `RequestSource` | Transforms columns from the training DataFrame or inference request. |
| `FeatureViewSource` | Combines upstream feature values. See [FeatureViewSource](#featureviewsource). |

Delta-backed `CustomUDF` features cannot be materialized or served online. To transform table-backed feature values for training and serving, define a Delta-backed aggregation or column-selection feature and reference it through `FeatureViewSource`.

`CustomUDF` is not supported with `StreamSource`. To transform a streaming feature's output, reference that feature through `FeatureViewSource`.

`CustomUDF` with `RequestSource` requires `databricks-feature-engineering` version 0.17.0 or later.

To use a `CustomUDF`, you need the [`EXECUTE`](<../../27_Unity_Catalog/privileges_reference/_index.md>) privilege on the UDF, the [`USE CATALOG`](<../../27_Unity_Catalog/privileges_reference/_index.md>) privilege on its parent catalog, and the [`USE SCHEMA`](<../../27_Unity_Catalog/privileges_reference/_index.md>) privilege on its parent schema.

The following example uses NumPy to compute `log(1 + amount)`, reducing the scale of large transaction amounts. Run it on serverless compute with [custom UDF dependencies](<../../23_Developers/unity_catalog/_index.md>) enabled. The `main.ecommerce` schema must exist.

```python
spark.sql("""
CREATE OR REPLACE FUNCTION main.ecommerce.log_amount_udf(amount DOUBLE)
RETURNS DOUBLE
LANGUAGE PYTHON
ENVIRONMENT (
  dependencies = '["numpy==1.26.4"]',
  environment_version = '5'
)
AS $$
import numpy as np

if amount is None or not np.isfinite(amount) or amount < 0:
    return None
return float(np.log1p(amount))
$$
""")
```

Register a feature that binds the request column `transaction_amount` to the UDF parameter `amount`:

```python
from databricks.feature_engineering import FeatureEngineeringClient
from databricks.feature_engineering.entities import (
    CustomUDF, FieldDefinition, RequestSource, ScalarDataType,
)

fe = FeatureEngineeringClient()

log_transaction_amount = fe.create_feature(
    source=RequestSource(
        schema=[
            FieldDefinition(name="transaction_amount", data_type=ScalarDataType.DOUBLE),
        ]
    ),
    function=CustomUDF(
        function_name="main.ecommerce.log_amount_udf",
        input_bindings={"amount": "transaction_amount"},
    ),
    catalog_name="main",
    schema_name="ecommerce",
    name="log_transaction_amount",
)
```

The UDF's `ENVIRONMENT` configures dependencies for offline computation. For online serving, also declare the packages in `create_feature_spec(extra_pip_requirements=...)` or `log_model(extra_pip_requirements=...)`. They are not copied from the UDF automatically. See [Feature Serving dependencies](<../feature_function_serving/_index.md>) and [model dependencies](<../train_with_declarative_features/05_Custom_UDF_dependencies.md#custom-udf-dependencies>).

`CustomUDF` features cannot be materialized. Request-backed and feature-backed UDFs run on demand during training and serving. Each UDF in a dependency chain adds computation, so keep functions and chains small. UDFs must handle missing inputs, which can be `None` offline or `NaN` online.

For guidance on handling missing values, see [How to handle missing feature values](<../on_demand_features/02_Create_a_Python_UDF.md#how-to-handle-missing-feature-values>).

#### `ColumnSelection` (pass-through)

`ColumnSelection` selects a single column from a source without applying any aggregation. It is wrapped directly in the `function` parameter (not inside `AggregationFunction`). The return type is inferred from the source schema.

| Function | Description | Example use case |
| --- | --- | --- |
| `ColumnSelection("col")` | Latest value of a column (no aggregation) | Most recent vendor category, pass-through of a request field |

`ColumnSelection` supports the following data sources:

- **`DeltaTableSource`**: Returns the latest value per entity key via a point-in-time join (no lookback window aggregation).
- **`StreamSource`**: Returns the latest value per entity key from the Stream (no lookback window aggregation).
- **`RequestSource`**: Passes through the value provided at inference time (or extracted from the labeled DataFrame at training time).

For a `DeltaTableSource`, `ColumnSelection` features support `filter_condition` and `transformation_sql`, applied before the latest-value selection, the same as aggregation features.

```python
from databricks.feature_engineering.entities import (
    ColumnSelection, DeltaTableSource, Feature, FieldDefinition,
    RequestSource, ScalarDataType,
)

delta_source = DeltaTableSource(
    catalog_name="main", schema_name="feature_store", table_name="transactions",
)

request_source = RequestSource(
    schema=[
        FieldDefinition(name="session_duration", data_type=ScalarDataType.DOUBLE),
    ]
)

# ColumnSelection from a Delta table
latest_amount = Feature(
    source=delta_source,
    function=ColumnSelection("amount"),
    entity=["user_id"],
    timeseries_column="transaction_time",
    name="latest_transaction_amount",
)

# ColumnSelection from a RequestSource
session_feature = Feature(
    source=request_source,
    function=ColumnSelection("session_duration"),
    name="session_duration",
)
```

#### Example: aggregation and column selection features

The following example shows features defined over the same data source.

```python
from databricks.feature_engineering.entities import (
    AggregationFunction, Feature, Sum, Avg, ApproxCountDistinct,
    ColumnSelection, RollingWindow,
)
from datetime import timedelta

window = RollingWindow(window_duration=timedelta(days=7))

sum_feature = Feature(
    source=source,
    entity=["user_id"],
    timeseries_column="event_time",
    function=AggregationFunction(Sum(input="amount"), window),
)

avg_feature = Feature(
    source=source,
    entity=["user_id"],
    timeseries_column="event_time",
    function=AggregationFunction(Avg(input="amount"), window),
)

distinct_count = Feature(
    source=source,
    entity=["user_id"],
    timeseries_column="event_time",
    function=AggregationFunction(ApproxCountDistinct(input="product_id", relativeSD=0.01), window),
)

# Column selection (no aggregation, no time window)
latest_amount = Feature(
    source=source,
    function=ColumnSelection("amount"),
    entity=["user_id"],
    timeseries_column="event_time",
    name="latest_amount",
)
```
