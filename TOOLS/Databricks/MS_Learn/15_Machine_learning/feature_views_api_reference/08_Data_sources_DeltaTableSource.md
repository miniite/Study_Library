---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/08_Data_sources_DeltaTableSource"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Data sources - `DeltaTableSource`

[← Feature View API - Features with filter conditions](<07_Feature_View_API_Features_with_fil.md>) · [Data sources - `StreamSource` →](<09_Data_sources_StreamSource.md>) · section 8/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`DeltaTableSource` is an ephemeral Python object used to define how features are computed from a source table. It does not create a new table. It specifies the configuration for reading data and aggregating features.

```python
DeltaTableSource(
    catalog_name: str,                              # Required: Catalog name
    schema_name: str,                               # Required: Schema name
    table_name: str,                                # Required: Table name
    filter_condition: Optional[str] = None,         # Optional: SQL WHERE clause to filter source data
    transformation_sql: Optional[str] = None,       # Optional: SQL SELECT expression for column transformations
    dataframe_schema: Optional[str] = None,         # Required if transformation_sql is set: schema of the resulting DataFrame
    lateness: Optional[SourceLateness] = None,       # Optional: Expected source settling time
)
```

**Parameters:**

- `catalog_name`, `schema_name`, `table_name`: Identify the source Delta table in Unity Catalog.
- `filter_condition`: A SQL `WHERE` clause applied before aggregation or column selection. Example: `"status = 'completed'"`.
- `transformation_sql`: A SQL `SELECT` expression applied to the source table. Use this to rename columns, cast types, or compute derived columns before aggregation or column selection. If omitted, all columns are selected (`*`). Example: `"user_id, CAST(amount AS DOUBLE) AS amount, event_time"`.
- `dataframe_schema`: The schema of the resulting DataFrame after transformations, in Spark StructType JSON format (from `df.schema.json()`). **Required if `transformation_sql` is provided.** This tells the system the column names and types that result from your transformation.
- `lateness`: A `SourceLateness` object that describes how long the source normally takes to become complete in event time. If omitted, the source is considered complete immediately.

When both `filter_condition` and `transformation_sql` are set, the resulting query is: `SELECT {transformation_sql} FROM {table} WHERE {filter_condition}`.

`SourceLateness.settling_delay` is the recommended way to simulate during training a consistent ETL delay that affects online materialization. Azure Databricks shifts the eligible training evaluation time backward by this duration so that a training example does not use data that would still have been in transit online. During materialization, Azure Databricks waits for the same duration before publishing a completed window and serves the last completed window during the intervening period.

For example, suppose a daily ETL job completes 8 hours after midnight in a local time zone where midnight corresponds to 07:00 UTC. Use a settling delay of 8 hours and a window offset of 7 hours:

```python
from datetime import timedelta
from databricks.feature_engineering.entities import (
    DeltaTableSource,
    SourceLateness,
    TumblingWindow,
)

source = DeltaTableSource(
    catalog_name="main",
    schema_name="analytics",
    table_name="events",
    lateness=SourceLateness(settling_delay=timedelta(hours=8)),
)

window = TumblingWindow(
    window_duration=timedelta(days=1),
    offset=timedelta(hours=7),
)
```

Note

The `timeseries_column` must be of type `TimestampType` or `TimestampNTZType`. `DateType` is not supported for timeseries; cast the column to `TimestampType` first (for example, with `transformation_sql`).

**Example: Using `transformation_sql` for column transformations**

```python
source = DeltaTableSource(
    catalog_name="main",
    schema_name="analytics",
    table_name="raw_events",
    transformation_sql="user_id, CAST(price_cents AS DOUBLE) / 100 AS price, event_time",
    filter_condition="event_type = 'purchase'",
    dataframe_schema=spark.sql(
        "SELECT user_id, CAST(price_cents AS DOUBLE) / 100 AS price, event_time FROM main.analytics.raw_events LIMIT 0"
    ).schema.json(),
)
```

**Example: Deriving `transformation_sql` and `dataframe_schema` from a PySpark DataFrame**

You can write your transformation as a PySpark query, then extract the schema from the resulting DataFrame:

```python
df = spark.sql(f"""
  SELECT user_id, CAST(amount AS DOUBLE) / 100 AS amount_dollars, event_time
  FROM main.analytics.events
  WHERE event_date >= date_sub(current_date(), 7)
  LIMIT 0
""")

# Use df.schema.json() as the dataframe_schema
source = DeltaTableSource(
    catalog_name="main",
    schema_name="analytics",
    table_name="events",
    transformation_sql="user_id, CAST(amount AS DOUBLE) / 100 AS amount_dollars, event_time",
    filter_condition="event_date >= date_sub(current_date(), 7)",
    dataframe_schema=df.schema.json(),
)
```

#### Supported `transformation_sql` expressions

The same rules apply to `transformation_sql` on `DeltaTableSource` and `StreamSource`.

`transformation_sql` supports any row-wise expressions; operations evaluated independently for each row. They do not change the number of rows or the one-to-one correspondence with the source. Row-wise expressions include column renames, casts, arithmetic operations, and more.

Operations that change the shape or row count are not supported, such as aggregations like `SUM()` or `COUNT()`. Use `AggregationFunction` on the feature definition instead.

#### `DeltaTableSource.from_sql()`

As a convenience, you can create a `DeltaTableSource` from a SQL query. The method parses the query to automatically extract the table name, `transformation_sql`, and `filter_condition`.

```python
DeltaTableSource.from_sql(
    sql: str,                           # Required: SQL SELECT query
    spark: SparkSession,                # Required: active SparkSession (for schema inference)
) -> DeltaTableSource
```

Only simple `SELECT ... FROM ... [WHERE ...]` queries are supported. Complex SQL (JOINs, subqueries, CTEs, UNIONs) is rejected. For complex queries, construct `DeltaTableSource` directly with `transformation_sql` and `filter_condition`.

```python
from databricks.feature_engineering.entities import (
    AggregationFunction,
    DeltaTableSource,
    Feature,
    Sum,
    TumblingWindow,
)

source = DeltaTableSource.from_sql(
    spark=spark,
    sql=f"SELECT customer_id, event_ts, amount * 2 AS doubled_amount, amount FROM {CATALOG}.{SCHEMA}.{TABLE}",
)

feature = Feature(
    source=source,
    function=AggregationFunction(Sum(input="doubled_amount"), time_window=TumblingWindow(window_duration=timedelta(days=7))),
    entity=["customer_id"], timeseries_column="event_ts",
)
```

#### Iterate with `to_dataframe()`

Use `source.to_dataframe()` to preview the data that will be used for feature computation. This is useful for iterating on `filter_condition` and `transformation_sql` until they produce the expected results.

```python
source = DeltaTableSource(
    catalog_name="main",
    schema_name="analytics",
    table_name="events",
    filter_condition="event_type = 'purchase'",
)

# Preview the filtered source data
source.to_dataframe().display()
```

#### Understanding entities

Entity columns define the level of aggregation for your features. They are specified on the `Feature` definition, not on `DeltaTableSource`. Entities determine:

- **How data is grouped**: Features are aggregated per unique combination of entity values (similar to `GROUP BY` in SQL)
- **The primary key structure**: Each unique entity combination results in one row of computed features

**Example: Customer-level features**

The following code aggregates features at the customer level (one row per customer):

```python
from databricks.feature_engineering.entities import DeltaTableSource

source = DeltaTableSource(
    catalog_name="main",
    schema_name="analytics",
    table_name="user_events",
)

Feature(
    source=source,
    entity=["user_id"],                # Features aggregated per user
    timeseries_column="event_time",    # Timestamp for time windows
    function=AggregationFunction(Sum(input="amount"), RollingWindow(window_duration=timedelta(days=7))),
)
```

**Example: Customer-Store-level features**

To aggregate features at a more detailed level (one row per customer-store combination), use multiple entity columns:

```python
source = DeltaTableSource(
    catalog_name="main",
    schema_name="retail",
    table_name="transactions",
)

Feature(
    source=source,
    entity=["user_id", "store_id"],  # Features aggregated per user-store pair
    timeseries_column="transaction_time",
    function=AggregationFunction(Sum(input="amount"), RollingWindow(window_duration=timedelta(days=7))),
)
```

When you need features at different levels of aggregation (for example, customer-level and customer-store-level), use different `entity` values in your feature definitions. The same `DeltaTableSource` can be shared across features with different entity configurations.
