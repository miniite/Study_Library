---
id: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity/parameter_sensitive_plan_optimization"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parameter Sensitive Plan optimization

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Parameter Sensitive Plan Optimization in the Query Store.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization](https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Parameter Sensitive Plan (PSP) optimization is part of the [Intelligent query processing](<../../Intelligent_Query_Processing/intelligent_query_processing/_index.md>) family of features. It addresses the scenario where a single cached plan for a parameterized query isn't optimal for all possible incoming parameter values. This is the case with non-uniform data distributions. For more information, see [Parameter Sensitivity](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>) and [Parameters and Execution Plan Reuse](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>).

For more information on existing workarounds for this problem scenario, see:

- [Investigate and resolve parameter-sensitive issues](https://learn.microsoft.com/en-us/troubleshoot/sql/performance/troubleshoot-high-cpu-usage-issues#step-5-investigate-and-resolve-parameter-sensitive-issues)
- [Parameters and Execution Plan Reuse](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>)
- [Queries that have parameter sensitive plan (PSP) problems](https://learn.microsoft.com/en-us/azure/azure-sql/database/identify-query-performance-issues#parameter-sensitivity)

PSP optimization automatically enables multiple, active cached plans for a single parameterized statement. Cached execution plans accommodate different data sizes based on the customer-provided runtime parameter value(s).

## Sections (read in order)

1. [Understand parameterization + PSP optimization implementation](<01_Understand_parameterization_PSP_op.md>)
2. [Remarks](<02_Remarks.md>)
3. [Considerations](<03_Considerations.md>)
4. [Known issues](<04_Known_issues.md>)
5. [Related content](<05_Related_content.md>)
