---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing/04_IQP_features_for_SQL_Server_2019"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Intelligent query processing in SQL databases - IQP features for SQL Server 2019

[← IQP features for Azure SQL Managed Instance](<03_IQP_features_for_Azure_SQL_Managed.md>) · [IQP features for SQL Server 2017 →](<05_IQP_features_for_SQL_Server_2017.md>) · section 4/7 of [Intelligent query processing in SQL databases](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Intelligent query processing features to improve query performance in SQL Server, Azure SQL Managed Instance, and Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| IQP feature | Supported in SQL Server 2019 (15.x) | Description |
| --- | --- | --- |
| [Adaptive Joins (Batch Mode)](<../intelligent_query_processing_details/01_Batch_mode_Adaptive_Joins_Interlea.md#batch-mode-adaptive-joins>) | Yes, starting in SQL Server 2017 (14.x) with database compatibility level 140 | Adaptive joins dynamically select a join type during runtime based on actual input rows. |
| [Approximate Count Distinct](<../intelligent_query_processing_details/05_Approximate_query_processing.md#approximate-query-processing>) | Yes | Provide approximate `COUNT DISTINCT` for big data scenarios with the benefit of high performance and a low memory footprint. |
| [Batch Mode on Rowstore](<../intelligent_query_processing_details/06_Batch_mode_on_rowstore.md#batch-mode-on-rowstore>) | Yes, starting with database compatibility level 150 | Provide batch mode for CPU-bound relational DW workloads without requiring columnstore indexes. |
| [Interleaved Execution](<../intelligent_query_processing_details/_index.md>) | Yes, starting with database compatibility level 140 | Use the actual cardinality of the multi-statement table valued function encountered on first compilation instead of a fixed guess. |
| [Memory grant feedback (Batch Mode)](<../intelligent_query_processing_memory_grant_fee/01_Batch_mode_memory_grant_feedback.md#batch-mode-memory-grant-feedback>) | Yes, starting with database compatibility level 140 | If a batch mode query has operations that spill to disk, add more memory for consecutive executions. If a query wastes > 50% of the memory allocated to it, reduce the memory grant size for consecutive executions. |
| [Memory grant feedback (Row Mode)](<../intelligent_query_processing_memory_grant_fee/02_Row_mode_memory_grant_feedback.md#row-mode-memory-grant-feedback>) | Yes, starting with database compatibility level 150 | If a row mode query has operations that spill to disk, add more memory for consecutive executions. If a query wastes > 50% of the memory allocated to it, reduce the memory grant size for consecutive executions. |
| [Scalar UDF Inlining](<../intelligent_query_processing_details/02_Scalar_UDF_inlining.md#scalar-udf-inlining>) | Yes, starting with database compatibility level 150 | Scalar UDFs are transformed into equivalent relational expressions that are "inlined" into the calling query, often resulting in significant performance gains. |
| [Table Variable Deferred Compilation](<../intelligent_query_processing_details/03_Table_variable_deferred_compilatio.md#table-variable-deferred-compilation>) | Yes, starting with database compatibility level 150 | Use the actual cardinality of the table variable encountered on first compilation instead of a fixed guess. |

<a id="sql2019"></a>
