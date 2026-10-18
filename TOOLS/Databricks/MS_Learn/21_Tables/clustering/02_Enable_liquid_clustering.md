---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clustering/02_Enable_liquid_clustering"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/clustering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use liquid clustering for tables - Enable liquid clustering

[← When to use liquid clustering](<01_When_to_use_liquid_clustering.md>) · [Choose clustering keys →](<03_Choose_clustering_keys.md>) · section 2/11 of [Use liquid clustering for tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Liquid clustering replaces partitioning and Z-order for Delta Lake and managed Apache Iceberg tables, simplifying data layout and optimizing query performance. You can redefine clustering keys without rewriting existing data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/clustering](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can enable liquid clustering on an existing unpartitioned table or during table creation. Clustering is not compatible with partitioning or `ZORDER`. Databricks recommends allowing the platform to manage all layout and optimization operations for data in your table. After enabling liquid clustering, run `OPTIMIZE` jobs to incrementally cluster data. See [How to trigger clustering](#optimize).

### Create tables with clustering

To enable liquid clustering, add the `CLUSTER BY` phrase to a table creation statement, as in the examples below. In Databricks Runtime 14.3 LTS and above, you can use DataFrame APIs and DeltaTable API in Python or Scala to enable liquid clustering for Delta Lake tables.

#### SQL

To create an empty table with clustering:

```sql
CREATE TABLE table1 (col0 INT, col1 STRING) CLUSTER BY (col0);
```

To create a table from existing data with clustering, `CLUSTER BY` must appear after the table name, not in the `SELECT` clause:

```sql
CREATE TABLE table2 CLUSTER BY (col0)
AS SELECT * FROM table1;
```

To copy a table structure including its clustering configuration:

```sql
CREATE TABLE table3 LIKE table1;
```

#### Python

To create an empty table with clustering using the `DeltaTable` API:

```python
(DeltaTable.create()
  .tableName("table1")
  .addColumn("col0", dataType = "INT")
  .addColumn("col1", dataType = "STRING")
  .clusterBy("col0")
  .execute())
```

To create a table from an existing DataFrame:

```python
df = spark.read.table("table1")
df.write.clusterBy("col0").saveAsTable("table2")
```

To create a table using the `DataFrameWriterV2` API (available in Databricks Runtime 14.2 and above):

```python
df = spark.read.table("table1")
df.writeTo("table1").using("delta").clusterBy("col0").create()
```

#### Scala

To create an empty table with clustering using the `DeltaTable` API:

```scala
DeltaTable.create()
  .tableName("table1")
  .addColumn("col0", dataType = "INT")
  .addColumn("col1", dataType = "STRING")
  .clusterBy("col0")
  .execute()
```

To create a table from an existing DataFrame:

```scala
val df = spark.read.table("table1")
df.write.clusterBy("col0").saveAsTable("table2")
```

To create a table using the `DataFrameWriterV2` API (available in Databricks Runtime 14.2 and above):

```scala
val df = spark.read.table("table1")
df.writeTo("table1").using("delta").clusterBy("col0").create()
```

Important

When using DataFrame APIs to set clustering keys, you can only specify clustering columns during table creation or when using `overwrite` mode (such as with `CREATE OR REPLACE TABLE` operations). You cannot change clustering keys when using `append` mode.

To change clustering keys on an existing table while appending data, use SQL `ALTER TABLE` commands to modify the clustering configuration separately from your data write operations. See [Change clustering keys](#change-clustering-keys).

In Databricks Runtime 16.4 LTS and above, you can create tables with liquid clustering enabled using Structured Streaming writes, as in the following examples:

#### SQL

```sql
CREATE TABLE table1 (
  col0 STRING,
  col1 DATE,
  col2 BIGINT
)
CLUSTER BY (col0, col1);
```

#### Python

```python
(spark.readStream.table("source_table")
  .writeStream
  .clusterBy("column_name")
  .option("checkpointLocation", checkpointPath)
  .toTable("target_table")
)
```

#### Scala

```scala
spark.readStream.table("source_table")
  .writeStream
  .clusterBy("column_name")
  .option("checkpointLocation", checkpointPath)
  .toTable("target_table")
```

Warning

Delta Lake tables with liquid clustering enabled use Delta writer version 7 and reader version 3. Delta clients that don't support these protocols cannot read these tables. You can't downgrade table protocol versions. See [Delta Lake feature compatibility and protocols](<../feature_compatibility/_index.md>).

To override default feature enablement, such as deletion vectors, see [Override default feature enablement (optional)](#override).

### Enable on existing tables

To enable liquid clustering on an existing unpartitioned Delta Lake table, do the following:

```sql
ALTER TABLE <table_name>
CLUSTER BY (<clustering_columns>)
```

For managed Apache Iceberg tables, consider the following:

- For tables with the v2 spec, you must explicitly turn off deletion vectors and row tracking when enabling liquid clustering on an existing table.
- For tables with the v3 spec, turning off these features is not required because deletion vectors and row tracking are supported. See [Use Apache Iceberg v3 features](<../iceberg_v3.md>).

Note

The default behavior does not apply clustering to previously written data. To force reclustering, use `OPTIMIZE <table_name> FULL` or `OPTIMIZE <table_name> FULL WHERE <predicate>`. See [Force reclustering](#optimize-full).

### Convert a partitioned table to liquid clustering

In Databricks Runtime 18.1 and above, to convert an existing partitioned Delta Lake table to liquid clustering, use `REPLACE PARTITIONED BY WITH CLUSTER BY` in an `ALTER TABLE` statement. Conversion minimizes reader and writer downtime and supports both external and managed tables. After conversion, the table supports reads with Databricks Runtime 13.3 LTS and above.

Note

For managed Iceberg tables, conversion is not necessary because these tables use partition definitions as liquid clustering keys. Running the conversion command raises an error.

The benefits of converting partitioned tables to liquid clustering include:

- Performance improvements for tables that suffer from poor data-skipping or over-partitioning.
- Automatic performance improvements, using `CLUSTER BY AUTO`, for tables with frequently changing query patterns.
- Clustering columns are flexible and simple to alter, whereas partitioning is rigid and difficult to alter.
- Reduced write conflicts because tables with liquid clustering allow for row-level concurrency. See [Row-level concurrency](<../row_level_concurrency/_index.md>).

#### Syntax

```sql
ALTER TABLE <table_name>
REPLACE PARTITIONED BY WITH CLUSTER BY [( <clustering_columns> ) | AUTO]
```

The `CLUSTER BY` clause supports the following options:

- **`( <clustering_columns> )`**: Specifies new clustering columns. Databricks recommends keeping the new clustering columns similar to the original partition columns. Using very different columns triggers a large reclustering operation on the first `OPTIMIZE` run.
- **`AUTO`**: Uses the current partition columns as the initial clustering columns and lets predictive optimization adapt over time. Only available for Unity Catalog managed tables. See [Automatic liquid clustering](#auto-liquid).
- **No options specified**: Uses the current partition columns as the new clustering columns.

For guidance on choosing clustering keys when migrating from partitioned tables, see [Migrating from partitioning or Z-order](#migrating-from-partitioning-or-z-order).

#### Examples

To cluster on different columns than the original partitions, such as for a table partitioned on `(year, month, day)`, do the following:

```sql
ALTER TABLE t1 REPLACE PARTITIONED BY WITH CLUSTER BY (day, id);
OPTIMIZE t1;
```

Note

To benefit from altering clustering columns, you must run `OPTIMIZE`.

To use automatic liquid clustering and start with the current partition columns, do the following:

```sql
ALTER TABLE t2 REPLACE PARTITIONED BY WITH CLUSTER BY AUTO;
```

To keep the current partition columns as clustering columns, do the following:

```sql
ALTER TABLE t3 REPLACE PARTITIONED BY WITH CLUSTER BY;
```

#### Handle concurrent reads and writes during conversion

After conversion, Databricks Runtime 13.3 LTS and above is supported for reads and writes. Azure Databricks recommends Databricks Runtime 15.4 LTS and above for workloads that read or write to the table during conversion.

See the following table for how to handle concurrent read and write workloads during conversion:

| Workload type | Reads during conversion | Writes during conversion |
| --- | --- | --- |
| Batch | No downtime. All Databricks Runtime versions can read the table during conversion. | No downtime on Databricks Runtime 15.4 and above. For Databricks Runtime 15.3 and below, Databricks recommends that you pause workloads before converting and then restart workloads after the conversion completes. |
| Streaming | **With schema tracking**: Restart the stream to resume without losing any commits. The stream might need a couple of restarts. **Without schema tracking**: The stream raises an exception. Restart with a new checkpoint location and start version. Commits aren't lost. If the table had column mapping enabled before conversion, the stream treats the conversion as a schema change. | Restart the stream without losing any commits. |

#### Verify or revert a conversion

To verify that a conversion was successful, run `DESCRIBE EXTENDED` to see the new clustering columns. Run `DESCRIBE HISTORY` to see a series of `REORG` operations, an `UPGRADE PROTOCOL` operation, and a `REPLACE PARTITIONED BY WITH CLUSTER BY` operation.

To revert changes, either recreate the table with CTAS, or restore the table using table versions.

**Recreate the table with CTAS**

Recreate the table with CTAS to preserve data changes made after conversion. This approach rewrites the entire table and doesn't preserve all table metadata. To recreate the table, use a `CREATE TABLE AS SELECT` (CTAS) statement:

```sql
ALTER TABLE my_table UNSET TBLPROPERTIES ('delta.liquid.hierarchicalClusteringColumns');
ALTER TABLE my_table CLUSTER BY NONE;
CREATE OR REPLACE TABLE my_table PARTITIONED BY (<partition_columns>) AS SELECT * FROM my_table;
```

**Restore the table**

Restore the table to preserve its state before the conversion to liquid clustering and avoid a full rewrite. This approach discards all data and metadata changes made after the version you restore. To restore, follow these steps:

1. Use `DESCRIBE HISTORY` to identify the version to restore to.

   ```sql
   DESCRIBE HISTORY my_table
   ```
2. Verify that the version is readable and its data files have not been removed by `VACUUM`:

   ```sql
   SELECT * FROM my_table VERSION AS OF <version_before_conversion> LIMIT 10;
   ```
3. To revert the conversion, run the following:

   ```sql
   ALTER TABLE my_table UNSET TBLPROPERTIES ('delta.liquid.hierarchicalClusteringColumns');
   ALTER TABLE my_table CLUSTER BY NONE;
   TRUNCATE TABLE my_table;
   RESTORE TABLE my_table TO VERSION AS OF <version_before_conversion>;
   ```

   Warning

   This approach restores the full table state and discards all later changes, including writes, schema changes, table properties, and protocol changes. Preserve writes and plan to reapply metadata changes. Stop writes before rollback and keep them stopped until the restore finishes. Run `RESTORE` immediately after `TRUNCATE` so that the truncated files are not removed by `VACUUM`. Downstream streaming workloads might experience poor performance after the restore.

#### Convert a table partitioned by a timestamp column

To convert a table (`t1`) that is partitioned by a timestamp column (`timestamp_col`) and use the timestamp column as a clustering key, you must set additional configurations:

```sql
SET spark.databricks.delta.liquidConversion.statsGeneration.enabled = false;
ALTER TABLE t1 REPLACE PARTITIONED BY WITH CLUSTER BY (timestamp_col, id);
ANALYZE TABLE t1 COMPUTE DELTA STATISTICS;
```

If you try to convert a timestamp partition column to a clustering column without these configurations, the command raises an error:

```text
ALTER TABLE REPLACE PARTITIONED BY WITH CLUSTER BY cannot auto-generate stats on table with column event_ts due to unsupported type: timestamp. Disable stats auto-generation by setting 'spark.databricks.delta.liquidConversion.statsGeneration.enabled' to 'false' and retry the command again. SQLSTATE: 42000
```

#### Conversion limitations

The following limitations apply to the `REPLACE PARTITIONED BY WITH CLUSTER BY` conversion command:

- Streaming tables and materialized views created in Lakeflow pipelines are not supported. To use liquid clustering, you must update the pipeline definition to use `CLUSTER BY` instead of `PARTITIONED BY`.
- Tables that use Delta Sharing with partition filtering are not supported. For information on partition filtering for Delta Sharing, see [Specify table partitions to share](<../../10_Data_sharing/create_share/_index.md>).

### Remove clustering keys

To remove clustering keys, use the following syntax:

```sql
ALTER TABLE table_name CLUSTER BY NONE;
```
