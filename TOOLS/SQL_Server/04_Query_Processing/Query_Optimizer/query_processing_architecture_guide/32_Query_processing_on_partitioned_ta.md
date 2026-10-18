---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/32_Query_processing_on_partitioned_ta"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Query processing on partitioned tables and indexes

[← Distributed query architecture](<31_Distributed_query_architecture.md>) · [Query processing on partitioned tables and indexes - New partition-aware seek operation →](<33_Query_processing_on_partitioned_ta.md>) · section 32/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 32/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Engine supports partition-aware query processing for partitioned tables and indexes. This section describes how the query processor handles partitioned objects, how to interpret execution plans that involve partitioning, and best practices for improving query performance on partitioned objects.

> **Note**
> Partitioned tables and indexes are supported in SQL Server Standard edition, starting with SQL Server 2016 (13.x) with Service Pack 1.
