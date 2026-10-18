---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_memory_grant_fee"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory grant feedback

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Memory grant feedback, part of the Intelligent Query Processing (IQP) feature set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2017 (14.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Sometimes a query executes with a memory grant that is too large or too small. If the memory grant is too large, we inhibit parallelism on the server. If it's too small, we might spill to disk, which is a costly operation. Memory grant feedback attempts to remember the memory needs of a prior execution (with percentile feedback, multiple past executions). Based on this historical query information, memory grant feedback adjusts the grant given to the query accordingly for subsequent executions.

This feature has been released in three waves. Batch mode memory grant feedback, followed by row mode memory grant feedback, and SQL Server 2022 (16.x) introduced memory grant feedback on-disk persistence using the Query Store, and an improved algorithm known as percentile grant.

> **Note**
> For other query feedback features, see [Cardinality estimation (CE) feedback](<../../../03_Statistics_and_Cardinality/Cardinality_Estimator/intelligent_query_processing_cardinality_esti/_index.md>) and [Degree of parallelism (DOP) feedback](<../intelligent_query_processing_degree_paralleli.md>).

## Sections (read in order)

1. [Batch mode memory grant feedback](<01_Batch_mode_memory_grant_feedback.md>)
2. [Row mode memory grant feedback](<02_Row_mode_memory_grant_feedback.md>)
3. [Percentile and persistence mode memory grant feedback](<03_Percentile_and_persistence_mode_me.md>)
4. [Enable and disable memory grant feedback features](<04_Enable_and_disable_memory_grant_fe.md>)
5. [Considerations for memory grant feedback](<05_Considerations_for_memory_grant_fe.md>)
