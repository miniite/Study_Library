---
id: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity/optional_parameter_optimization"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optional parameter plan optimization (OPPO)

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization)

<!-- explainer:start -->
> **From Microsoft Learn** - Optional parameter plan optimization improvement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2025 (17.x) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Optional parameter plan optimization (OPPO) improves query plan quality for queries that include optional parameters. In these queries, the optimal execution plan depends on whether a parameter value is `NULL` at execution time. The term *optional parameters* refers to a specific variation of the [parameter-sensitive plan](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>) (PSP) problem, in which the parameter value at execution time determines whether the query requires a seek or a scan.

## Sections (read in order)

1. [Overview](<01_Overview.md>)
2. [Terminology and how it works](<02_Terminology_and_how_it_works.md>)
3. [Use optional parameter plan optimization](<03_Use_optional_parameter_plan_optimi.md>)
4. [Remarks](<04_Remarks.md>)
5. [Related content](<05_Related_content.md>)
