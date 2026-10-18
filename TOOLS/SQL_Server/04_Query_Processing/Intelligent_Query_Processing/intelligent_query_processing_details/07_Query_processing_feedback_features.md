---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_details/07_Query_processing_feedback_features"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Intelligent query processing features in detail - Query processing feedback features

[← Batch mode on rowstore](<06_Batch_mode_on_rowstore.md>) · [Related content →](<08_Related_content.md>) · section 7/8 of [Intelligent query processing features in detail](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Intelligent query processing features described in detail.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-details); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The query processing feedback features are part of the Intelligent query processing family of features.

Query processing feedback is a process by which the query processor in SQL Server, Azure SQL Database, and Azure SQL Managed Instance uses historical data about a query's execution to decide if the query might receive help from one or more changes to the way it's compiled and executed. The performance data is collected in the [Query Store](<../../Query_Store/tune_performance_with_the_query_store.md>), with various suggestions to improve query execution. If successful, we persist these modifications to disk in memory and/or in the Query Store for future use. If the suggestions don't yield sufficient improvement, they're discarded, and the query continues to execute without that feedback.

For information on which query processing feedback features are available in different releases of SQL Server, or in Azure SQL Database or Azure SQL Managed Instance, see [Intelligent query processing in SQL databases](<../intelligent_query_processing/_index.md>) or the following articles for each feedback feature.

### Memory grant feedback

Memory grant feedback has been introduced in waves over the past major releases of SQL Server.

#### Batch mode memory grant feedback

For information about Batch mode memory grant feedback, visit [Batch mode memory grant feedback](<../intelligent_query_processing_memory_grant_fee/01_Batch_mode_memory_grant_feedback.md#batch-mode-memory-grant-feedback>).

#### Row mode memory grant feedback

For information about row mode memory grant feedback, visit [Row mode memory grant feedback](<../intelligent_query_processing_memory_grant_fee/02_Row_mode_memory_grant_feedback.md#row-mode-memory-grant-feedback>).

#### Percentile and persistence mode memory grant feedback

For information about percentile and persistence mode memory grant feedback, visit [Percentile and persistence mode memory grant feedback](<../intelligent_query_processing_memory_grant_fee/03_Percentile_and_persistence_mode_me.md#percentile-and-persistence-mode-memory-grant-feedback>).

<a id="dop-feedback"></a>

### Degree of parallelism (DOP) feedback

For information about DOP feedback, visit [Degree of parallelism (DOP) feedback](<../intelligent_query_processing_degree_paralleli.md#degree-of-parallelism-dop-feedback>).

### Cardinality estimation (CE) feedback

For information about CE feedback, visit [Cardinality estimation (CE) feedback](<../../../03_Statistics_and_Cardinality/Cardinality_Estimator/intelligent_query_processing_cardinality_esti/_index.md>).

## Optimized plan forcing with Query Store

For information about optimized plan forcing with Query Store, visit [Optimized plan forcing with Query Store](<../../Query_Store/optimized_plan_forcing_query_store/_index.md>).
