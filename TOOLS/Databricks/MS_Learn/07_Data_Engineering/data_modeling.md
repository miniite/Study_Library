---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/data_modeling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transform/data-modeling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data modeling

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/transform/data-modeling)

<!-- explainer:start -->
> **From Microsoft Learn** - Data modeling on Azure Databricks: how transactions, keys, joins, and normalization affect query performance, compute, and storage costs for Delta tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transform/data-modeling](https://learn.microsoft.com/en-us/azure/databricks/transform/data-modeling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data modeling decisions depend on how your organization and workloads use tables, and the model you choose affects query performance, compute costs, and storage costs. This page covers the Azure Databricks behaviors that influence data modeling, for users setting up new tables or authoring ETL workloads.

Important

This article exclusively applies to tables backed by Delta Lake, which includes all Unity Catalog managed tables.

You can use Azure Databricks to query other external data sources, including tables registered with Lakehouse Federation. Each external data source has different limitations, semantics, and transactional guarantees. See [Query data](<../06_Data_guides/query/_index.md>).

## Database management concepts

A lakehouse built with Azure Databricks shares many components and concepts with other enterprise data warehousing systems. Consider the following concepts and features while designing your data model.

### Transactions on Azure Databricks

By default, Azure Databricks scopes transactions to individual tables. For data modeling workloads, this translates to having to perform multiple independent transactions when ingesting a source record requires inserting or updating rows into two or more tables. Each of these transactions can succeed or fail independent of other transactions, and downstream queries need to be tolerant of state mismatch due to failed or delayed transactions.

Tables with [catalog commits](<../21_Tables/catalog_commits.md>) enabled can participate in transactions that span multiple statements and multiple tables. See [Transactions](<../21_Tables/transactions/_index.md>).

### Primary and foreign keys on Azure Databricks

Primary and foreign keys are informational and not enforced. This model is common in many enterprise cloud-based database systems, but differs from many traditional relational database systems. See [Constraints on Azure Databricks](<../21_Tables/constraints.md>).

### Joins on Azure Databricks

Joins can introduce processing bottlenecks in any database design. When processing data on Azure Databricks, the query optimizer seeks to optimize the plan for joins, but can struggle when an individual query must join results from many tables. The optimizer can also fail to skip records in a table when filter parameters are on a field in another table, which can result in a full table scan.

See [Work with joins on Azure Databricks](<join.md>).

Note

You can use materialized views to incrementally compute the results for some join operations, but other joins are not compatible with materialized views. See [Materialized views](<materialized_views.md>).

### Working with nested and complex data types

Azure Databricks supports working with semi-structured data sources including JSON, Avro, and Protobuf, and storing
complex data as structs, JSON strings, and maps and arrays. See [Model semi-structured data](<../06_Data_guides/semi_structured.md>).

### Normalized data models

Azure Databricks can work well with any data model. If you have an existing data model that you need to query from or migrate to Azure Databricks, you should evaluate performance before rearchitecting your data.

If you are architecting a new lakehouse or adding datasets to an existing environment, Azure Databricks recommends against using a heavily normalized model such as third normal form (3NF).

Models like the star schema or snowflake schema perform well on Azure Databricks, as there are fewer joins present in standard queries and fewer keys to keep in sync. In addition, having more data fields in a single table allows the query optimizer to skip large amounts of data using file-level statistics. For more on data skipping, see [Data skipping](<../21_Tables/data_skipping.md>).
