---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/35_Query_processing_on_partitioned_ta"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Query processing on partitioned tables and indexes - Best practices

[← Query processing on partitioned tables and indexes - Display partitioning information in query execution plans](<34_Query_processing_on_partitioned_ta.md>) · [Query processing on partitioned tables and indexes - Example →](<36_Query_processing_on_partitioned_ta.md>) · section 35/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 35/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To improve the performance of queries that access a large amount of data from large partitioned tables and indexes, follow these best practices:

- Stripe each partition across many disks. This approach is especially relevant when using spinning disks.

- When possible, use a server with enough main memory to fit frequently accessed partitions, or all partitions in memory, to reduce I/O cost.

- If the data you query doesn't fit in memory, compress the tables and indexes to reduce I/O cost.

- Use a server with fast processors and as many processor cores as you can afford, to take advantage of parallel query processing capability.

- Ensure the server has sufficient I/O controller bandwidth.

- Create a clustered index on every large partitioned table to take advantage of B-tree scanning optimizations.

- When bulk loading data into partitioned tables, follow the best practice recommendations in the white paper, [The Data Loading Performance Guide](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2008/dd425070(v=sql.100)).
