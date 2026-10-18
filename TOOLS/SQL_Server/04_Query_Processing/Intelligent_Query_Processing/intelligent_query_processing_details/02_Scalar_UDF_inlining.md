---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_details/02_Scalar_UDF_inlining"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Intelligent query processing features in detail - Scalar UDF inlining

[← Batch mode Adaptive Joins + Interleaved execution for MSTVFs](<01_Batch_mode_Adaptive_Joins_Interlea.md>) · [Table variable deferred compilation →](<03_Table_variable_deferred_compilatio.md>) · section 2/8 of [Intelligent query processing features in detail](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Intelligent query processing features described in detail.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** SQL Server (Starting with SQL Server 2019 (15.x)), Azure SQL Database

Scalar UDF inlining automatically transforms [scalar UDFs](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/create-user-defined-functions-database-engine#Scalar) into relational expressions. It embeds them in the calling SQL query. This transformation improves the performance of workloads that take advantage of scalar UDFs. Scalar UDF inlining facilitates cost-based optimization of operations inside UDFs. The results are efficient, set-oriented, and parallel instead of inefficient, iterative, serial execution plans. This feature is enabled by default under database compatibility level 150 or higher.

For more information, see [Scalar UDF inlining](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/scalar-udf-inlining).
