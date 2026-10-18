---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects/statistics"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statistics

**Learn page, split into 11 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics)

<!-- explainer:start -->
> **From Microsoft Learn** - The Query Optimizer uses statistics to create query plans that improve query performance. Learn about concepts and guidelines for using query optimization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The Query Optimizer uses statistics to create query plans that improve query performance. For most queries, the Query Optimizer already generates the necessary statistics for a high-quality query plan. In some cases, you need to create extra statistics or modify the query design for best results. This article discusses statistics concepts and provides guidelines for using query optimization statistics effectively.

<a id="DefinitionQOStatistics"></a>

## Sections (read in order)

1. [Components and concepts](<01_Components_and_concepts.md>)
2. [Statistics options - AUTO_CREATE_STATISTICS option](<02_Statistics_options_AUTO_CREATE_STA.md>)
3. [Statistics options - AUTO_UPDATE_STATISTICS option](<03_Statistics_options_AUTO_UPDATE_STA.md>)
4. [Statistics options - AUTO_UPDATE_STATISTICS_ASYNC](<04_Statistics_options_AUTO_UPDATE_STA.md>)
5. [Statistics options - AUTO_DROP option](<05_Statistics_options_AUTO_DROP_optio.md>)
6. [Statistics options - INCREMENTAL](<06_Statistics_options_INCREMENTAL.md>)
7. [When to create statistics](<07_When_to_create_statistics.md>)
8. [When to update statistics](<08_When_to_update_statistics.md>)
9. [Determine which statistics the Query Optimizer used](<09_Determine_which_statistics_the_Que.md>)
10. [Queries that use statistics effectively](<10_Queries_that_use_statistics_effect.md>)
11. [Related content](<11_Related_content.md>)
