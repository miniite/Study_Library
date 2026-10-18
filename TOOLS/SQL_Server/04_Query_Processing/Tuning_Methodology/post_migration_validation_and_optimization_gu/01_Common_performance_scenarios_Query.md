---
id: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology/post_migration_validation_and_optimization_gu/01_Common_performance_scenarios_Query"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Post-migration validation and optimization guide - Common performance scenarios + Query regressions due to change in cardinality estimator (CE) version

[← overview](<_index.md>) · [Sensitivity to parameter sniffing →](<02_Sensitivity_to_parameter_sniffing.md>) · section 1/6 of [Post-migration validation and optimization guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn about the post-migration validation and optimization steps in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Common performance scenarios

Following are some of the common performance scenarios encountered after migrating to SQL Server Platform and how to resolve them. These include scenarios that are specific to SQL Server to SQL Server migration (older versions to newer versions), and foreign platform (such as Oracle, DB2, MySQL, and Sybase) to SQL Server migration.

<a id="CEUpgrade"></a>

**Applies to:** SQL Server to SQL Server migration.

When migrating from an older version of SQL Server to SQL Server 2014 (12.x) or later versions, and upgrading the [database compatibility level](https://learn.microsoft.com/en-us/sql/relational-databases/databases/view-or-change-the-compatibility-level-of-a-database) to the latest available, a workload might be exposed to the risk of performance regression.

This is because starting with SQL Server 2014 (12.x), all Query Optimizer changes are tied to the latest [database compatibility level](https://learn.microsoft.com/en-us/sql/relational-databases/databases/view-or-change-the-compatibility-level-of-a-database), so plans aren't changed right at point of upgrade but rather when a user changes the `COMPATIBILITY_LEVEL` database option to the latest one. This capability, in combination with Query Store gives you a great level of control over the query performance in the upgrade process.

For more information on Query Optimizer changes introduced in SQL Server 2014 (12.x), see [Optimizing Your Query Plans with the SQL Server 2014 Cardinality Estimator](https://learn.microsoft.com/en-us/previous-versions/dn673537(v=msdn.10)).

For more information about the CE, see [Cardinality Estimation (SQL Server)](<../../../03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/_index.md>).

### Steps to resolve

Change the [database compatibility level](https://learn.microsoft.com/en-us/sql/relational-databases/databases/view-or-change-the-compatibility-level-of-a-database) to the source version, and follow the recommended upgrade workflow as shown in the following picture:

![Diagram showing the recommended upgrade workflow.](<../../../_media/query_store_usage_5_b54278.png>)

For more information on this article, see [Keep performance stability during the upgrade to newer SQL Server](<../../Query_Store/query_store_usage_scenarios/_index.md>).

<a id="ParameterSniffing"></a>
