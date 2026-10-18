---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/transform/01_Exclude_tables_from_the_target_sch"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/transform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data with pipelines - Exclude tables from the target schema + Combine streaming tables and materialized views in a single pipeline

[← overview](<_index.md>) · [Stream-static joins →](<02_Stream_static_joins.md>) · section 1/4 of [Transform data with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Declare transformations in Lakeflow pipelines with Apache Spark operations, UDFs, and MLflow models, including stream-static joins and incremental aggregations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/transform](https://learn.microsoft.com/en-us/azure/databricks/ldp/transform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Exclude tables from the target schema

If you must calculate intermediate tables not intended for external consumption, you can prevent them from being published to a schema using the `PRIVATE` keyword. Private tables still store and process data according to pipeline semantics but should not be accessed outside the current pipeline. A private table persists for the lifetime of the pipeline that creates it. Use the following syntax to declare private tables:

### SQL

```sql
CREATE PRIVATE STREAMING TABLE private_table
AS SELECT ... ;
```

### Python

```python
@dp.table(
  private=True)
def private_table():
  return ("...")
```

Streaming tables inherit the processing guarantees of Apache Spark Structured Streaming and are configured to process queries from append-only data sources, where new rows are always inserted into the source table rather than modified.

Note

Although, by default, streaming tables require append-only data sources, when a streaming source is another streaming table that requires updates or deletes, you can override this behavior with the [skipChangeCommits flag](<../load/_index.md>)

A common streaming pattern involves ingesting source data to create the initial datasets in a pipeline. These initial datasets are commonly called bronze tables and often perform simple transformations.

By contrast, the final tables in a pipeline, commonly called gold tables, often require complicated aggregations or reading from targets of an `AUTO CDC ... INTO` operation. Because these operations inherently create updates rather than appends, they are not supported as inputs to streaming tables. These transformations are better suited for materialized views.

By mixing streaming tables and materialized views into a single pipeline, you can simplify your pipeline, avoid costly re-ingestion or re-processing of raw data, and have the full power of SQL to compute complex aggregations over an efficiently encoded and filtered dataset. The following example illustrates this type of mixed processing:

Note

These examples use Auto Loader to load files from cloud storage. To load files with Auto Loader in a Unity Catalog enabled pipeline, you must use [external locations](<../../06_Data_guides/cloud_storage/_index.md>). To learn more about using Unity Catalog with pipelines, see [Use Unity Catalog with pipelines](<../unity_catalog/_index.md>).

### Python

```python
@dp.table
def streaming_bronze():
  return (
    # Since this is a streaming source, this table is incremental.
    spark.readStream.format("cloudFiles")
      .option("cloudFiles.format", "json")
      .load("abfss://path/to/raw/data")
  )

@dp.table
def streaming_silver():
  # Since we read the bronze table as a stream, this silver table is also
  # updated incrementally.
  return spark.readStream.table("streaming_bronze").where(...)

@dp.materialized_view
def live_gold():
  # This table will be recomputed completely by reading the whole silver table
  # when it is updated.
  return spark.read.table("streaming_silver").groupBy("user_id").count()
```

### SQL

```sql
CREATE OR REFRESH STREAMING TABLE streaming_bronze
AS SELECT * FROM STREAM read_files(
  "abfss://path/to/raw/data",
  format => "json"
)

CREATE OR REFRESH STREAMING TABLE streaming_silver
AS SELECT * FROM STREAM(streaming_bronze) WHERE...

CREATE OR REFRESH MATERIALIZED VIEW live_gold
AS SELECT count(*) FROM streaming_silver GROUP BY user_id
```

Learn more about using [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) to incrementally ingest JSON files from Azure storage.
