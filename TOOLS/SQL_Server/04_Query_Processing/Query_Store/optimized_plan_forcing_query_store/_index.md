---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/optimized_plan_forcing_query_store"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-plan-forcing-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized plan forcing with Query Store

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-plan-forcing-query-store)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about optimized plan forcing and optimization replay scripts in Query Store.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-plan-forcing-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-plan-forcing-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Query optimization is a multi-phased process of generating a "good-enough" query execution plan. In some cases, query compilation, a part of query optimization, can represent a large percentage of overall query execution time and consume significant system resources. Optimized plan forcing is part of the [intelligent query processing family of features](<../../Intelligent_Query_Processing/intelligent_query_processing/_index.md>). Optimized plan forcing reduces compilation overhead for repeating *forced* queries and requires the Query Store to be enabled and in "read write" mode. Once the query execution plan is generated, specific compilation steps are stored for reuse as an optimization replay script. An optimization replay script is stored as part of the compressed showplan XML in [Query Store](<../monitoring_performance_by_using_the_query_sto/_index.md>), in a hidden `OptimizationReplay` attribute.

## Sections (read in order)

1. [Optimized plan forcing implementation](<01_Optimized_plan_forcing_implementat.md>)
2. [Considerations](<02_Considerations.md>)
3. [Enable and disable optimized plan forcing](<03_Enable_and_disable_optimized_plan.md>)
4. [Examples](<04_Examples.md>)
