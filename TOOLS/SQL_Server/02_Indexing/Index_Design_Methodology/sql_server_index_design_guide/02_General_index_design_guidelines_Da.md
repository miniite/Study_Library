---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/02_General_index_design_guidelines_Da"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - General index design guidelines - Database considerations

[← Index basics](<01_Index_basics.md>) · [General index design guidelines - Query considerations →](<03_General_index_design_guidelines_Qu.md>) · section 2/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you design an index, consider the following database guidelines:

- A large number of indexes on a table affect the performance of `INSERT`, `UPDATE`, `DELETE`, and `MERGE` statements because data in indexes might have to change as data in the table changes. For example, if a column is used in several indexes and you execute an `UPDATE` statement that modifies that column's data, each index that contains that column must be updated as well.

  - Avoid over-indexing heavily updated tables and keep indexes narrow, that is, with as few columns as possible.

  - You can have more indexes on tables that have few data modifications but large volumes of data. For such tables, a variety of indexes can help query performance while the index update overhead remains acceptable. However, don't create indexes speculatively. Monitor index usage, and remove unused indexes over time.

- Indexing small tables might not be optimal because it can take the Database Engine longer to traverse the index searching for data than to perform a base table scan. Therefore, indexes on small tables might never be used, but must still be updated as the data in the table is updated.

- Indexes on views can provide significant performance gains when the view contains aggregations and/or joins. For more information, see [Create indexed views](https://learn.microsoft.com/en-us/sql/relational-databases/views/create-indexed-views).

- Databases on primary replicas in Azure SQL Database automatically generate [database advisor performance recommendations](https://learn.microsoft.com/en-us/azure/azure-sql/database/database-advisor-implement-performance-recommendations) for indexes. You can optionally [enable automatic index tuning](https://learn.microsoft.com/en-us/azure/azure-sql/database/automatic-tuning-enable).

- [Query Store helps identify queries with suboptimal performance](<../../../04_Query_Processing/Query_Store/best_practice_with_the_query_store/02_Start_with_query_performance_troub.md#start-with-query-performance-troubleshooting>) and provides a history of [query execution plans](<../../../04_Query_Processing/Execution_Plans/execution_plans.md>) that let you see the indexes selected by the optimizer. You can use this data to make your index tuning changes most impactful by focusing on the most frequent and resource consuming queries.
