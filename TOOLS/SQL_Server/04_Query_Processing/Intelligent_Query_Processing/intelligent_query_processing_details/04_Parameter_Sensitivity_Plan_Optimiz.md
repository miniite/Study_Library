---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_details/04_Parameter_Sensitivity_Plan_Optimiz"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Intelligent query processing features in detail - Parameter Sensitivity Plan Optimization

[← Table variable deferred compilation](<03_Table_variable_deferred_compilatio.md>) · [Approximate query processing →](<05_Approximate_query_processing.md>) · section 4/8 of [Intelligent query processing features in detail](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Intelligent query processing features described in detail.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Parameter Sensitivity Plan (PSP) optimization is part of the Intelligent query processing family of features. It addresses the scenario where a single cached plan for a parameterized query isn't optimal for all possible incoming parameter values. This is the case with nonuniform data distributions.

- For more information on PSP optimization, see [Parameter Sensitive Plan optimization](<../../Parameter_Sensitivity/parameter_sensitive_plan_optimization/_index.md>).
- For more information on parameterization and parameter sensitivity, see [Parameter Sensitivity](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>) and [Parameters and Execution Plan Reuse](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>).
