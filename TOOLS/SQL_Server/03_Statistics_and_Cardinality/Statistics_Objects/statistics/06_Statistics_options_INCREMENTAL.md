---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects/statistics/06_Statistics_options_INCREMENTAL"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statistics - Statistics options - INCREMENTAL

[← Statistics options - AUTO_DROP option](<05_Statistics_options_AUTO_DROP_optio.md>) · [When to create statistics →](<07_When_to_create_statistics.md>) · section 6/11 of [Statistics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - The Query Optimizer uses statistics to create query plans that improve query performance. Learn about concepts and guidelines for using query optimization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to**: SQL Server 2014 (12.x) and later versions.

When you set the `INCREMENTAL` option of `CREATE STATISTICS` to `ON`, you create per partition statistics. When you set it to `OFF`, the database drops the statistics tree and recomputes the statistics. The default is `OFF`. This setting overrides the database level `INCREMENTAL` property. 

- For more information about creating incremental statistics, see [CREATE STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-statistics-transact-sql). 
- For more information about creating per partition statistics automatically, see [Database Properties (Options Page)](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-properties-options-page#automatic) and [ALTER DATABASE SET options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options).

When you add new partitions to a large table, you should update statistics to include the new partitions. However, the time required to scan the entire table (`FULLSCAN` or `SAMPLE` options) can be long. Also, scanning the entire table isn't necessary because only the statistics on the new partitions might be needed. The incremental option creates and stores statistics on a per partition basis, and when updated, only refreshes statistics on those partitions that need new statistics.

If per partition statistics aren't supported, the database ignores the option and generates a warning. Incremental stats aren't supported for the following statistics types:

- Statistics created with indexes that aren't partition-aligned with the base table.
- Statistics created on Always On readable secondary databases.
- Statistics created on read-only databases.
- Statistics created on filtered indexes.
- Statistics created on views.
- Statistics created on internal tables.
- Statistics created with spatial indexes or XML indexes.

<a id="CreateStatistics"></a>
