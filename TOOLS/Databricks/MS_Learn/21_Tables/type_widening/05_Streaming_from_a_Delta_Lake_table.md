---
id: "TOOLS/Databricks/MS_Learn/21_Tables/type_widening/05_Streaming_from_a_Delta_Lake_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Type widening - Streaming from a Delta Lake table

[← Disable the type widening table feature](<04_Disable_the_type_widening_table_fe.md>) · [Lakeflow pipelines →](<06_Lakeflow_pipelines.md>) · section 5/8 of [Type widening](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Delta Lake type widening on Azure Databricks allows you to change column data types to a wider type without rewriting data files, supporting manual and schema-evolution-driven type changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening](https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Support for type widening in Structured Streaming is available in Databricks Runtime 16.4 LTS and above.

When streaming from a Delta Lake table with type widening enabled, you can configure automatic type widening for streaming queries by enabling schema evolution with the `mergeSchema` option on the target table. The target table must have type widening enabled. See [Enable type widening](#enable-type-widening).

### Python

```python
(spark.readStream
  .table("delta_source_table")
  .writeStream
  .option("checkpointLocation", "/path/to/checkpointLocation")
  .option("mergeSchema", "true")
  .toTable("output_table")
)
```

### Scala

```scala
spark.readStream
  .table("delta_source_table")
  .writeStream
  .option("checkpointLocation", "/path/to/checkpointLocation")
  .option("mergeSchema", "true")
  .toTable("output_table")
```

When `mergeSchema` is enabled and the target table has type widening enabled:

- Type changes are applied automatically to the downstream table without requiring manual intervention.
- New columns are added automatically to the downstream table schema.

Without `mergeSchema` enabled, values are handled according to the `spark.sql.storeAssignmentPolicy` configuration, which by default downcasts values to match the target column type. For more information about assignment policy behavior, see [Store assignment](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-ansi-compliance#store-assignment).

### Handle type changes in a stream

When streaming from a Delta Lake table, you can provide a schema tracking location to track non-additive schema changes including type changes. Providing a schema tracking location is required in Databricks Runtime 18.0 and below, and it is optional in Databricks Runtime 18.1 and above.

You can't set a `schemaTrackingLocation` using SQL. See [Unsupported features](#other-limits).

`schemaTrackingLocation` must be set to a location within the same path as your streaming checkpoint. For example:

#### Python

```python
checkpoint_path = "/path/to/checkpointLocation"

(spark.readStream
  .option("schemaTrackingLocation", checkpoint_path)
  .table("delta_source_table")
  .writeStream
  .option("checkpointLocation", checkpoint_path)
  .toTable("output_table")
)
```

#### Scala

```scala
val checkpointPath = "/path/to/checkpointLocation"

spark.readStream
  .option("schemaTrackingLocation", checkpointPath)
  .table("delta_source_table")
  .writeStream
  .option("checkpointLocation", checkpointPath)
  .toTable("output_table")
```

After setting a schema tracking location, the stream evolves its tracked schema when it detects a type change and then stops. At that time, you must handle the type change, such as enabling type widening on the downstream table or updating the streaming query.

To resume processing, set the Spark configuration `spark.databricks.delta.streaming.allowSourceColumnTypeChange` or the `DataFrame` reader option `allowSourceColumnTypeChange`, as in the following example:

#### Python

```python
checkpoint_path = "/path/to/checkpointLocation"

(spark.readStream
  .option("schemaTrackingLocation", checkpoint_path)
  .option("allowSourceColumnTypeChange", "<delta_source_table_version>")
  # alternatively to allow all future type changes for this stream:
  # .option("allowSourceColumnTypeChange", "always")
  .table("delta_source_table")
  .writeStream
  .option("checkpointLocation", checkpoint_path)
  .toTable("output_table")
)
```

#### Scala

```scala
val checkpointPath = "/path/to/checkpointLocation"

spark.readStream
  .option("schemaTrackingLocation", checkpointPath)
  .option("allowSourceColumnTypeChange", "<delta_source_table_version>")
  // alternatively to allow all future type changes for this stream:
  // .option("allowSourceColumnTypeChange", "always")
  .table("delta_source_table")
  .writeStream
  .option("checkpointLocation", checkpointPath)
  .toTable("output_table")
```

#### SQL

```sql
  -- To unblock for this particular stream just for this series of schema change(s):
  SET spark.databricks.delta.streaming.allowSourceColumnTypeChange.ckpt_<checkpoint_id> = "<delta_source_table_version>"
  -- To unblock for this particular stream:
  SET spark.databricks.delta.streaming.allowSourceColumnTypeChange = "<delta_source_table_version>"
  -- To unblock for all streams:
  SET spark.databricks.delta.streaming.allowSourceColumnTypeChange = "always"
```

When the stream stops, an error message displays the checkpoint ID `<checkpoint_id>` and Delta Lake source table version `<delta_source_table_version>`.

For a complete list of streaming Delta Lake options, see [Delta Lake](<../../22_Apache_Spark/api_options/_index.md>).
