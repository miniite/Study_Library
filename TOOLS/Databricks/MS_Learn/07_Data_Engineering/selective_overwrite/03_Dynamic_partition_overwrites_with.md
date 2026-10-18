---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/selective_overwrite/03_Dynamic_partition_overwrites_with"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Selectively overwrite data with Delta Lake - Dynamic partition overwrites with `partitionOverwriteMode` (legacy)

[← Dynamic data overwrites](<02_Dynamic_data_overwrites.md>) · [overview ↑](<_index.md>) · section 3/3 of [Selectively overwrite data with Delta Lake](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Use dynamic data overwrites, replaceWhere, dynamic partition overwrites for selective overwrites with Delta Lake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite](https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Databricks Runtime 11.3 LTS and above supports dynamic partition overwrites for partitioned tables using overwrite mode: either `INSERT OVERWRITE` in SQL, or a DataFrame write with `df.write.mode("overwrite")`. This type of overwrite is only available for classic compute, not Databricks SQL warehouses or serverless compute.

Warning

When possible, use `INSERT REPLACE USING` instead of partition overwrite `INSERT OVERWRITE PARTITION` and `spark.sql.sources.partitionOverwriteMode=dynamic`. Partition overwrite may use stale data when partitioning changes.

To use dynamic partition overwrite mode, set the Spark session configuration `spark.sql.sources.partitionOverwriteMode` to `dynamic`. Alternatively, you can set the `DataFrameWriter` option `partitionOverwriteMode` to `dynamic`. If present, the query-specific option overrides the mode defined in the session configuration. The default value for `spark.sql.sources.partitionOverwriteMode` is `static`.

The following example uses `partitionOverwriteMode`:

### SQL

```sql
SET spark.sql.sources.partitionOverwriteMode=dynamic;
INSERT OVERWRITE TABLE default.people10m SELECT * FROM morePeople;
```

### Python

```python
(df.write
  .mode("overwrite")
  .option("partitionOverwriteMode", "dynamic")
  .saveAsTable("default.people10m")
)
```

### Scala

```scala
df.write
  .mode("overwrite")
  .option("partitionOverwriteMode", "dynamic")
  .saveAsTable("default.people10m")
```

Keep the following constraints and behaviors in mind for `partitionOverwriteMode`:

- You can't set `overwriteSchema` to `true`.
- You can't specify both `partitionOverwriteMode` and `replaceWhere` in the same `DataFrameWriter` operation.
- If you specify a `replaceWhere` condition using a `DataFrameWriter` option, Delta Lake applies that condition to control which data is overwritten. This option takes precedence over the `partitionOverwriteMode` session-level configuration.
- Always validate that the data written touches only the expected partitions. A single row in the wrong partition can unintentionally overwrite the entire partition.
