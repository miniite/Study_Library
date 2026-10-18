---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_hints_best_practices"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints-best-practices"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store hints best practices

**Learn page, split into 2 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints-best-practices)

<!-- explainer:start -->
> **From Microsoft Learn** - Best practices for the Query Store hints feature, which helps you to shape query plans without changing application code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints-best-practices](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article details best practices for using [Query Store hints](<../query_store_hints/_index.md>). Query Store hints enable shaping query plan shapes without modifying application code.

- For more information on configuring and administering with the Query Store, see [Monitor performance by using the Query Store](<../monitoring_performance_by_using_the_query_sto/_index.md>).
- For information on discovering actionable information and tune performance with the Query Store, see [Tune performance with the Query Store](<../tune_performance_with_the_query_store.md>).
- For general best practices on the Query Store, see [Best practices for monitoring workloads with Query Store](<../best_practice_with_the_query_store/_index.md>).

## Sections (read in order)

1. [Use cases for Query Store hints](<01_Use_cases_for_Query_Store_hints.md>)
2. [Query Store hints considerations](<02_Query_Store_hints_considerations.md>)
