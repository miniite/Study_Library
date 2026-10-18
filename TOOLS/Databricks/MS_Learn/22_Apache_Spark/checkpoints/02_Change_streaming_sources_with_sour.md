---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/checkpoints/02_Change_streaming_sources_with_sour"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/checkpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Structured Streaming checkpoints - Change streaming sources with source evolution

[← Enable checkpointing for Structured Streaming queries + Recover after changes in a Structured Streaming query](<01_Enable_checkpointing_for_Structure.md>) · [overview ↑](<_index.md>) · section 2/2 of [Structured Streaming checkpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - This article provides an overview of Structured Streaming checkpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/checkpoints](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/checkpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, Structured Streaming identifies sources by their position in the query plan, such as `0`, `1`, `2`, etc. Any change to either the number or order of input sources breaks checkpoint compatibility and requires a fresh checkpoint. Source evolution enables you to assign stable, user-defined names to each streaming source so that you can reorder, add, or remove sources from a query without losing checkpoint state.

Source evolution requires Databricks Runtime 18.2 and above.

### Required configuration

To enable source evolution, set the following Spark configuration:

- `spark.sql.streaming.queryEvolution.enableSourceEvolution`: When `true`, all streaming sources in the query must be explicitly named using the `.name()` API. Default is `false`.

Set the configuration before defining the streaming query:

```python
spark.conf.set("spark.sql.streaming.queryEvolution.enableSourceEvolution", "true")
```

### Naming rules

- Names must contain only alphanumeric characters and underscores (`[a-zA-Z0-9_]+`).
- Each source name must be unique within a query.
- When source evolution is enabled, every streaming source must have a name. Unnamed sources cause an `UNNAMED_STREAMING_SOURCES_WITH_ENFORCEMENT` error.

### Reorder, add, and remove sources

The following changes are safe across query restarts with the same checkpoint:

- **Reorder sources**: Restart the query with a different order of sources. Each source resumes from its last committed offset based on its name and doesn't change checkpoint state.
- **Add new sources**: Restart the query with a new source. The new source processes from the beginning and existing sources continue from their last offsets.
- **Remove sources**: Restart the query without the source. The source is permanently removed from the checkpoint. A removed source can't be added again with the same name.

### Example

Use `.name()` on `DataStreamReader` before calling `.load()` or `.table()`:

#### Python

```python
orders_us = (spark.readStream
  .name("orders_us")
  .table("catalog.schema.orders_us")
)

orders_eu = (spark.readStream
  .name("orders_eu")
  .table("catalog.schema.orders_eu")
)

all_orders = orders_us.union(orders_eu)
```

#### Scala

```scala
val ordersUS = spark.readStream
  .name("orders_us")
  .table("catalog.schema.orders_us")

val ordersEU = spark.readStream
  .name("orders_eu")
  .table("catalog.schema.orders_eu")

val allOrders = ordersUS.union(ordersEU)
```

### Limitations

- Source naming requires a fresh checkpoint. You can't enable source evolution on an existing checkpoint that was created without it.
- Source evolution is an irreversible change for checkpoints. After you turn on source evolution for a query, you can't turn off source evolution and reuse the same checkpoint.
- Source names are permanent. To rename a source, remove it then add it with a new name. The renamed source processes from the beginning.
