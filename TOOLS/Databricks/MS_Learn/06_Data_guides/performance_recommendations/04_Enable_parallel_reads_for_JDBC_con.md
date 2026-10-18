---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/performance_recommendations/04_Enable_parallel_reads_for_JDBC_con"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Federation performance recommendations - Enable parallel reads for JDBC connectors

[← Set the partition size parameter (Snowflake)](<03_Set_the_partition_size_parameter_S.md>) · [Join pushdown in Lakehouse Federation →](<05_Join_pushdown_in_Lakehouse_Federat.md>) · section 4/5 of [Lakehouse Federation performance recommendations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to improve the performance of Databricks Lakehouse Federation queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations](https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Connectors that support the JDBC transfer protocol can read data in parallel by partitioning the query. You can configure parallel reads for the following connectors:

- Databricks
- Microsoft SQL Server
- Microsoft Azure Synapse
- MySQL
- Oracle
- PostgreSQL
- Redshift
- Salesforce Data 360
- Teradata

This allows multiple executors to fetch data concurrently, significantly improving performance for large tables.

To enable parallel reads, specify these parameters:

- `numPartitions`: The number of partitions to be used for parallelism
- `partitionColumn`: The name of a numeric column used to partition the query
- `lowerBound`: The minimum value of `partitionColumn` used to decide partition stride
- `upperBound`: The maximum value of `partitionColumn` used to decide partition stride

Important

The `lowerBound` and `upperBound` values are used only to decide the partition stride, not for filtering the rows in the table. All rows in the table are partitioned and returned.

The partition column should be:

- A numeric column
- Evenly distributed across the range
- An indexed column for better performance

Compute requirements:

- You must use compute on Databricks Runtime 17.1 or above. SQL warehouses must be Pro or Serverless and must use 2025.25.

In the following example, the query is split into 4 parallel partitions based on the `id` column, with each partition processing a range of approximately 250 IDs (assuming that there is a single record for each `id` between `1` and `1000`).

```sql
SELECT * FROM mySqlCatalog.schema.table WITH (
  'numPartitions' 4,
  'partitionColumn' 'id',
  'lowerBound' 1,
  'upperBound' 1000
)
```

### Use a source database view with parallel reads

Note

Parallel reads are not supported when querying a Databricks-created view that references a federated table. Create the view in the source database instead.

To use parallel reads with a view, create the view in the source database rather than in Databricks.

In the source database:

```sql
CREATE VIEW my_source_database_view AS SELECT * FROM source_database_schema.table;
```

Then from Databricks, query the view using parallel read parameters:

```sql
SELECT * FROM myfederated_catalog.schema.my_source_database_view WITH (
  'numPartitions' 4,
  'partitionColumn' 'id',
  'lowerBound' 1,
  'upperBound' 1000
)
```
