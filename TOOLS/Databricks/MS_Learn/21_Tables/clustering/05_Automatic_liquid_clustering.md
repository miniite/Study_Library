---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clustering/05_Automatic_liquid_clustering"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/clustering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use liquid clustering for tables - Automatic liquid clustering

[← Prioritize clustering keys with hierarchical clustering](<04_Prioritize_clustering_keys_with_hi.md>) · [Write data to a clustered table →](<06_Write_data_to_a_clustered_table.md>) · section 5/11 of [Use liquid clustering for tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Liquid clustering replaces partitioning and Z-order for Delta Lake and managed Apache Iceberg tables, simplifying data layout and optimizing query performance. You can redefine clustering keys without rewriting existing data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/clustering](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Databricks Runtime 15.4 LTS and above, you can enable automatic liquid clustering for Unity Catalog managed Delta Lake tables. For Unity Catalog managed Apache Iceberg v3 tables, automatic liquid clustering requires Databricks Runtime 18.0 and above. Automatic liquid clustering allows Azure Databricks to intelligently choose clustering keys to optimize query performance, using the `CLUSTER BY AUTO` clause.

Note

Automatic liquid clustering is also supported for materialized views and streaming tables, including Lakeflow pipelines and standalone pipelines. Specify `CLUSTER BY AUTO` in your pipeline or SQL definition.

### How automatic liquid clustering works

Automatic liquid clustering requires predictive optimization for automatic key selection and clustering operations, and runs asynchronously. See [Predictive optimization for Unity Catalog managed tables](<../predictive_optimization/_index.md>).

Automatic liquid clustering applies intelligent optimizations based on your usage patterns:

- **Analyzes query workload**: Azure Databricks analyzes the table's historical query workload and identifies the best candidate columns for clustering.
- **Adapts to changes**: If your query patterns or data distributions change over time, automatic liquid clustering selects new keys to optimize performance.
- **Cost-aware selection**: Azure Databricks changes clustering keys only when the predicted cost savings from data skipping improvements outweigh the data clustering cost.

Automatic liquid clustering might not select keys for the following reasons:

- The table is too small to benefit from liquid clustering.
- The table already has an effective clustering scheme, either from previous manual keys or natural insertion order that matches query patterns.
- The table doesn't have frequent queries.
- You aren't using Databricks Runtime 15.4 LTS or above.

Tip

To see why predictive optimization skipped clustering key selection for a specific table, check the **History** tab in Catalog Explorer. To view the skip reason, click the `AUTO LIQUID` row with the *Not applied* label in the **Operation** column. See [Use the history tab in Catalog Explorer](<../predictive_optimization/03_Check_why_predictive_optimization.md#use-the-history-tab-in-catalog-explorer>).

You can apply automatic liquid clustering for all Unity Catalog managed tables, regardless of data and query characteristics. The heuristics decide whether it's cost-beneficial to select clustering keys.

### Databricks Runtime version compatibility

You can read or write tables with automatic clustering enabled from all Databricks Runtime versions that support liquid clustering. However, intelligent key selection relies on metadata introduced in Databricks Runtime 15.4 LTS.

Use Databricks Runtime 15.4 LTS or above to ensure that automatically selected keys benefit all of your workloads and that these workloads are considered when selecting new keys.

### Enable or turn off automatic liquid clustering

#### SQL

To create a table with automatic liquid clustering:

```sql
CREATE OR REPLACE TABLE table1 (column01 int, column02 string) CLUSTER BY AUTO;
```

To enable automatic liquid clustering on an existing table, including tables with manually specified keys:

```sql
ALTER TABLE table1 CLUSTER BY AUTO;
```

To set initial clustering column hints for key selection, set the clustering keys and then turn on automatic clustering:

```sql
ALTER TABLE table1 CLUSTER BY (c1, c2);
ALTER TABLE table1 CLUSTER BY AUTO;
```

Alternatively, use the Python API to set hints in a single operation.

To turn off automatic liquid clustering:

```sql
ALTER TABLE table1 CLUSTER BY NONE;
```

To turn off automatic liquid clustering and specify clustering columns:

```sql
ALTER TABLE table1 CLUSTER BY (column01, column02);
```

If an existing table has automatic liquid clustering enabled, running `CREATE OR REPLACE table_name` without `CLUSTER BY AUTO` turns off automatic clustering and does not preserve clustering columns. To preserve automatic liquid clustering and any previously selected columns, include `CLUSTER BY AUTO` in the replace statement. With `CLUSTER BY AUTO`, predictive optimization uses the historical query workload for the table to identify the best clustering keys.

#### Python

The Python API is available in Databricks Runtime 16.4 and above. You can use Python only when creating or replacing a table. Use SQL to change the `clusterByAuto` status of an existing table.

To create a table with automatic liquid clustering using `DataFrameWriter`:

```python
df = spark.read.table("table1")
df.write
  .format("delta")
  .option("clusterByAuto", "true")
  .saveAsTable(...)
```

To set initial clustering column hints for key selection using `DataFrameWriter`:

```python
df.write
  .format("delta")
  .clusterBy("clusteringColumn1", "clusteringColumn2")
  .option("clusterByAuto", "true")
  .saveAsTable(...)
```

To create a table with automatic liquid clustering using `DataFrameWriterV2`:

```python
df.writeTo(...).using("delta")
  .option("clusterByAuto", "true")
  .create()
```

To set initial clustering column hints for key selection using `DataFrameWriterV2`:

```python
df.writeTo(...).using("delta")
  .clusterBy("clusteringColumn1", "clusteringColumn2")
  .option("clusterByAuto", "true")
  .create()
```

To create a streaming table with automatic liquid clustering:

```python
spark.readStream.table("source_table")
  .writeStream
  .option("clusterByAuto", "true")
  .option("checkpointLocation", checkpointPath)
  .toTable("target_table")
```

To set initial clustering column hints for key selection in a streaming table:

```python
spark.readStream.table("source_table")
  .writeStream
  .clusterBy("column1", "column2")
  .option("clusterByAuto", "true")
  .option("checkpointLocation", checkpointPath)
  .toTable("target_table")
```

When you use `.clusterBy` for cluster key selection hints together with `.option('clusterByAuto', 'true')`, the behavior is as follows:

- If this sets automatic liquid clustering for the first time, the clustering columns are set to the specified columns in `.clusterBy`.
- If this is an existing table with automatic liquid clustering enabled, a `.clusterBy` hint is accepted only once. For example, the columns specified by `.clusterBy` are only set if the table doesn't have clustering columns set.

Important

When using DataFrame APIs, the `clusterByAuto` option can only be set when using `overwrite` mode. You cannot set `clusterByAuto` when using `append` mode. This restriction is the same as when setting clustering columns manually. You can only configure clustering settings during table creation or replacement operations using `overwrite` mode.

As a workaround, if you want to change the `clusterByAuto` status on an existing table while appending data, use SQL `ALTER TABLE` commands to modify the clustering configuration separately from your data write operations.

### Check if automatic clustering is enabled

To check if a table has automatic liquid clustering enabled, use [`DESCRIBE TABLE`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-table) or [`SHOW TBLPROPERTIES`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-tblproperties).

If automatic liquid clustering is enabled, the `clusterByAuto` property is set to `true`. The `clusteringColumns` property shows the current clustering columns that were automatically or manually selected.

### Limitations

Automatic liquid clustering isn't available for managed Apache Iceberg v2 tables. It is supported for managed Apache Iceberg v3 tables in Databricks Runtime 18.0 and above.
