---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/09_Data_sources_StreamSource"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Data sources - `StreamSource`

[← Data sources - `DeltaTableSource`](<08_Data_sources_DeltaTableSource.md>) · [Data sources - `RequestSource` →](<10_Data_sources_RequestSource.md>) · section 9/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`StreamSource` references a [Stream](<../streams/_index.md>). The Stream contains connection, authentication, schema, and ingestion configuration for the streaming source. For Kafka, column references in feature definitions must be prefixed with `value.` or `key.` to indicate which part of the message to read.

```python
StreamSource(
    full_name: str,                       # Required: Three-part Stream name (catalog.schema.stream)
    filter_condition: Optional[str] = None,      # Optional: SQL WHERE clause applied before aggregation
    transformation_sql: Optional[str] = None,    # Optional: SQL SELECT expression for column transformations
    dataframe_schema: Optional[str] = None,      # Required if transformation_sql is set: schema of the resulting DataFrame
    lateness: Optional[SourceLateness] = None,    # Optional: Expected source settling time
)
```

**Parameters:**

- `full_name`: The full three-part name of a Stream (for example, `"my_catalog.my_schema.my_stream"`).
- `filter_condition` (optional): A SQL `WHERE` clause applied to stream data before aggregation, using dot-prefixed column references (for example, `"value.event_type = 'purchase'"`).
- `transformation_sql` (optional): A SQL `SELECT` expression applied before aggregation or column selection, using dot-prefixed references to the `key` and `value` structs. Supports the same [row-wise expressions](#transformation-sql-expressions) as `DeltaTableSource`. If omitted, the source uses all columns (`*`).
- `dataframe_schema`: The Spark `StructType` JSON schema of the projected output. Required if you set `transformation_sql`.
- `lateness`: A `SourceLateness` object that describes how long the stream normally takes to become complete in event time. See [`SourceLateness.settling_delay`](#deltatablesource).

```python
from databricks.feature_engineering.entities import StreamSource

stream_source = StreamSource(
    full_name="my_catalog.my_schema.my_stream",
    filter_condition="value.event_type = 'purchase'",
)
```

Derive `dataframe_schema` by running the projection against the Stream's [ingestion table](<../streams/06_Ingestion_and_backfill.md#ingestion-table-schema>), which exposes the `key` and `value` structs.

```python
transformation_sql = (
    "value.amount * value.conversion_rate AS converted_amount, "
    "struct(value.user_id AS user_id, value.event_time AS time) AS event"
)

ingestion_table = "my_catalog.my_schema.events_ingestion"
dataframe_schema = spark.sql(
    f"SELECT {transformation_sql} FROM {ingestion_table} LIMIT 0"
).schema.json()

stream_source = StreamSource(
    full_name="my_catalog.my_schema.my_stream",
    transformation_sql=transformation_sql,
    dataframe_schema=dataframe_schema,
)
```
