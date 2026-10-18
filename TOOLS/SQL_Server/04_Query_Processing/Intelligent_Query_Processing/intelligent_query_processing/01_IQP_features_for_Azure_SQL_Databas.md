---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing/01_IQP_features_for_Azure_SQL_Databas"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Intelligent query processing in SQL databases - IQP features for Azure SQL Database and SQL Server 2025

[← overview](<_index.md>) · [IQP features for Azure SQL Database and SQL Server 2022 →](<02_IQP_features_for_Azure_SQL_Databas.md>) · section 1/7 of [Intelligent query processing in SQL databases](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Intelligent query processing features to improve query performance in SQL Server, Azure SQL Managed Instance, and Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| IQP Feature | Supported in Azure SQL Database | Supported in SQL Server 2025 (17.x) | Description |
| --- | --- | --- | --- |
| [Optional parameter plan optimization (OPPO)](<../../Parameter_Sensitivity/optional_parameter_optimization/_index.md>) | Yes, starting with database compatibility level 170 | Yes, starting with SQL Server 2025 (17.x) with database compatibility level 170 | Leverages the adaptive plan optimization (Multiplan) infrastructure that was introduced with the Parameter Sensitive Plan Optimization (PSPO) improvement, which generates multiple plans from a single statement. The feature can choose a more optimal plan at runtime based on whether a parameter is `NULL OR NOT NULL`, which improves performance for queries that could otherwise default to suboptimal performance for such query patterns. |
| [Cardinality estimation (CE) feedback for expressions](<../intelligent_query_processing_ce_feedback_for/_index.md>) | Yes, starting with database compatibility level 170 | Yes, starting with SQL Server 2025 (17.x) with database compatibility level 160 | Extends CE feedback to improve cardinality estimates for repeating expressions across queries by learning from previous executions and automatically applying appropriate CE model choices to future executions of those expressions. |
| [OPTIMIZED_SP_EXECUTESQL](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-executesql-transact-sql#optimized_sp_executesql) | Yes | Yes, starting with SQL Server 2025 (17.x) | Effectively reduces the impact of compilation storms. A compilation storm is a situation where a large number of queries is being compiled simultaneously, leading to performance issues and resource contention. Enable this feature to allow invocations of `sp_executesql` to behave like objects such as stored procedures and triggers from a compilation perspective. |

<a id="sql2022"></a>
