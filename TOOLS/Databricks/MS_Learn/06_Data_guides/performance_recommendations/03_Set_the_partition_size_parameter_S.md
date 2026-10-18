---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/performance_recommendations/03_Set_the_partition_size_parameter_S"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Federation performance recommendations - Set the partition size parameter (Snowflake)

[← Set the size of batches fetched from the remote database](<02_Set_the_size_of_batches_fetched_fr.md>) · [Enable parallel reads for JDBC connectors →](<04_Enable_parallel_reads_for_JDBC_con.md>) · section 3/5 of [Lakehouse Federation performance recommendations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to improve the performance of Databricks Lakehouse Federation queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations](https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Snowflake allows fetching data in multiple partitions, which enables engagement of multiple executors and parallel processing.
Choose an appropriate partition size by setting the `partition_size_in_mb` parameter.
This parameter specifies the recommended uncompressed size for each partition. To reduce the number of partitions, specify a larger value.
The default value is `100` (MB).

The `partition_size_in_mb` parameter sets a recommended size; the actual size of partitions might vary.

Compute requirements:

- You must use compute on Databricks Runtime 16.1 or above. SQL warehouses must be Pro or Serverless and must use 2024.50.

### SQL

```sql
SELECT * FROM snowflakeCatalog.schema.table WITH ('partition_size_in_mb' 1000)
```

### Python

```python
df = spark.read.option("partition_size_in_mb", "1000").table("snowflakeCatalog.schema.table")
```
