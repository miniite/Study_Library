---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_hints"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store hints

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the Query Store hints feature, which can be used to shape query plans without changing application code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article outlines how to apply query hints using the Query Store. Query Store hints provide an easy-to-use method for shaping query plans without changing application code.

- For more information on configuring and administering with the Query Store, see [Monitor performance by using the Query Store](<../monitoring_performance_by_using_the_query_sto/_index.md>).
- For information on discovering actionable information and tune performance with the Query Store, see [Tune performance with the Query Store](<../tune_performance_with_the_query_store.md>).
- For information about operating the Query Store in Azure SQL Database, see [Operating the Query Store in Azure SQL Database](<../best_practice_with_the_query_store/_index.md>).

> **Caution**
> Because the SQL Server Query Optimizer typically selects the best execution plan for a query, we recommend only using hints as a last resort for experienced developers and database administrators. For more information, see [Query hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query).

Watch this video for an overview of Query Store hints:

> [!VIDEO https://channel9.msdn.com/Shows/Data-Exposed/Query-Store-Hints-in-Azure-SQL-Database/player?WT.mc_id=dataexposed-c9-niner]

## Sections (read in order)

1. [Overview](<01_Overview.md>)
2. [When to use Query Store hints](<02_When_to_use_Query_Store_hints.md>)
3. [Query Store hints system stored procedures](<03_Query_Store_hints_system_stored_pr.md>)
4. [Execution Plan XML attributes](<04_Execution_Plan_XML_attributes.md>)
5. [Query Store hints and feature interoperability](<05_Query_Store_hints_and_feature_inte.md>)
6. [Examples](<06_Examples.md>)
7. [Related content](<07_Related_content.md>)
