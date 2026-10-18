---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_details"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Intelligent query processing features in detail

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details)

<!-- explainer:start -->
> **From Microsoft Learn** - Intelligent query processing features described in detail.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article contains in-depth descriptions of various [intelligent query processing (IQP)](<../intelligent_query_processing/_index.md>) features, release notes, and more detail. The intelligent query processing (IQP) feature family includes features with broad impact that improve the performance of existing workloads with minimal implementation effort to adopt.

You can make workloads automatically eligible for intelligent query processing by enabling the applicable database compatibility level for the database. You can set this using Transact-SQL. For example, to set a database's compatibility level to SQL Server 2022 (16.x):

```sql
ALTER DATABASE [WideWorldImportersDW]
    SET COMPATIBILITY_LEVEL = 160;
```

For more information on changes introduced with new versions, see:

- [What's new in SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/what-s-new-in-sql-server-2025)
- [What's new in SQL Server 2022](https://learn.microsoft.com/en-us/sql/sql-server/what-s-new-in-sql-server-2022)
- [What's new in SQL Server 2019](https://learn.microsoft.com/en-us/sql/sql-server/what-s-new-in-sql-server-2019)
- [What's new in SQL Server 2017](https://learn.microsoft.com/en-us/sql/sql-server/what-s-new-in-sql-server-2017)

## Sections (read in order)

1. [Batch mode Adaptive Joins + Interleaved execution for MSTVFs](<01_Batch_mode_Adaptive_Joins_Interlea.md>)
2. [Scalar UDF inlining](<02_Scalar_UDF_inlining.md>)
3. [Table variable deferred compilation](<03_Table_variable_deferred_compilatio.md>)
4. [Parameter Sensitivity Plan Optimization](<04_Parameter_Sensitivity_Plan_Optimiz.md>)
5. [Approximate query processing](<05_Approximate_query_processing.md>)
6. [Batch mode on rowstore](<06_Batch_mode_on_rowstore.md>)
7. [Query processing feedback features](<07_Query_processing_feedback_features.md>)
8. [Related content](<08_Related_content.md>)
