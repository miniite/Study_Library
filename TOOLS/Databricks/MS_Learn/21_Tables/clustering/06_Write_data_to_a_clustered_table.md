---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clustering/06_Write_data_to_a_clustered_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/clustering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use liquid clustering for tables - Write data to a clustered table

[← Automatic liquid clustering](<05_Automatic_liquid_clustering.md>) · [How to trigger clustering →](<07_How_to_trigger_clustering.md>) · section 6/11 of [Use liquid clustering for tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Liquid clustering replaces partitioning and Z-order for Delta Lake and managed Apache Iceberg tables, simplifying data layout and optimizing query performance. You can redefine clustering keys without rewriting existing data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/clustering](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To write to a clustered Delta Lake table, you must use a Delta writer client that supports all Delta write protocol table features used by liquid clustering. To write to a clustered Iceberg table, you can use Unity Catalog's Iceberg REST Catalog API. On Azure Databricks, you must use Databricks Runtime 13.3 LTS and above.

### Operations that support clustering on write

Operations that cluster on write include the following:

- `INSERT INTO` operations
- `CTAS` and `RTAS` statements
- `COPY INTO` from Parquet format
- `spark.write.mode("append")`

### Size thresholds for clustering

Clustering on write only triggers when data in the transaction meets a size threshold. These thresholds vary by the number of clustering columns and are lower for Unity Catalog managed tables than other Delta Lake tables.

| Number of clustering columns | Threshold size for Unity Catalog managed tables | Threshold size for other Delta Lake tables |
| --- | --- | --- |
| 1 | 64 MB | 256 MB |
| 2 | 256 MB | 1 GB |
| 3 | 512 MB | 2 GB |
| 4 | 1 GB | 4 GB |

Because not all operations apply liquid clustering, Databricks recommends frequently running `OPTIMIZE` to ensure that all data is efficiently clustered.

### Streaming workloads

Structured Streaming workloads support clustering on write when you set the Spark config `spark.databricks.delta.liquid.eagerClustering.streaming.enabled` to `true`. Clustering for these workloads only triggers if at least one of the last five streaming updates exceeds a size threshold from the table above.
