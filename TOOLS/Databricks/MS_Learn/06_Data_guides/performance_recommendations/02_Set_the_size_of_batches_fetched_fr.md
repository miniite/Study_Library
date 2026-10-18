---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/performance_recommendations/02_Set_the_size_of_batches_fetched_fr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Federation performance recommendations - Set the size of batches fetched from the remote database

[← Combine multiple predicates using the `AND` operator](<01_Combine_multiple_predicates_using.md>) · [Set the partition size parameter (Snowflake) →](<03_Set_the_partition_size_parameter_S.md>) · section 2/5 of [Lakehouse Federation performance recommendations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to improve the performance of Databricks Lakehouse Federation queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations](https://learn.microsoft.com/en-us/azure/databricks/query-federation/performance-recommendations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can configure the following connectors that use the JDBC transfer protocol to control how they fetch data from remote systems.

- Databricks
- Microsoft SQL Server
- Microsoft Azure Synapse
- MySQL
- Oracle
- PostgreSQL
- Salesforce Data 360
- Teradata

The JDBC fetch size determines the number of rows to fetch per round trip. By default, most JDBC connectors fetch data atomically. This might cause the amount of data to exceed the available memory.

To avoid out-of-memory errors, set the `fetchSize` parameter. When `fetchSize` is set to a non-zero value, the connector reads data in batches. The maximum number of rows per batch is equal to the value of `fetchSize`. Databricks recommends specifying a large `fetchSize` value (for example, `100,000`) because the overall query execution time can be prolonged if the number of rows in batches is too small.

This parameter enables the worker nodes to read the data in batches, but not in parallel.

Compute requirements:

- You must use compute on Databricks Runtime 16.1 or above. SQL warehouses must be Pro or Serverless and must use 2024.50.

```sql
SELECT * FROM mySqlCatalog.schema.table WITH ('fetchSize' 100000)
```
