---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing/06_Query_Store_requirement"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Intelligent query processing in SQL databases - Query Store requirement

[← IQP features for SQL Server 2017](<05_IQP_features_for_SQL_Server_2017.md>) · [Related content →](<07_Related_content.md>) · section 6/7 of [Intelligent query processing in SQL databases](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Intelligent query processing features to improve query performance in SQL Server, Azure SQL Managed Instance, and Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Several of the suite of [intelligent query processing features](<_index.md>) require the [Query Store](<../../Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>) to be enabled in order to benefit the user database. To enable the Query Store, see [Enable the Query Store](<../../Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>).

| IQP feature | Requires Query Store to be enabled and `READ_WRITE` |
| --- | --- |
| [Adaptive Joins (Batch Mode)](<../intelligent_query_processing_details/01_Batch_mode_Adaptive_Joins_Interlea.md#batch-mode-adaptive-joins>) | No |
| [Approximate Count Distinct](<../intelligent_query_processing_details/05_Approximate_query_processing.md#approximate-query-processing>) | No |
| [Approximate Percentile](<../intelligent_query_processing_details/05_Approximate_query_processing.md#approximate-query-processing>) | No |
| [Batch Mode on Rowstore](<../intelligent_query_processing_details/06_Batch_mode_on_rowstore.md#batch-mode-on-rowstore>) | No |
| [Cardinality estimation (CE) feedback](<../../../03_Statistics_and_Cardinality/Cardinality_Estimator/intelligent_query_processing_cardinality_esti/_index.md>) | Yes |
| [Degree of parallelism (DOP) feedback](<../intelligent_query_processing_degree_paralleli.md>) | Yes |
| [Interleaved Execution](<../intelligent_query_processing_details/_index.md>) | No |
| [Memory grant feedback (Batch Mode)](<../intelligent_query_processing_memory_grant_fee/01_Batch_mode_memory_grant_feedback.md#batch-mode-memory-grant-feedback>) | No |
| [Memory grant feedback (Row Mode)](<../intelligent_query_processing_memory_grant_fee/02_Row_mode_memory_grant_feedback.md#row-mode-memory-grant-feedback>) | No |
| [Memory grant feedback (Percentile and Persistence mode)](<../intelligent_query_processing_memory_grant_fee/03_Percentile_and_persistence_mode_me.md#percentile-and-persistence-mode-memory-grant-feedback>) | Yes |
| [Optimized plan forcing with Query Store](<../../Query_Store/optimized_plan_forcing_query_store/_index.md>) | Yes |
| [Scalar UDF Inlining](<../intelligent_query_processing_details/02_Scalar_UDF_inlining.md#scalar-udf-inlining>) | No |
| [Parameter Sensitive Plan optimization](<../../Parameter_Sensitivity/parameter_sensitive_plan_optimization/_index.md>) | No, but recommended |
| [Table Variable Deferred Compilation](<../intelligent_query_processing_details/03_Table_variable_deferred_compilatio.md#table-variable-deferred-compilation>) | No |
