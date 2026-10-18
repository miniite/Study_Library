---
id: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology/upgrade_dbcompat_using_qta"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/upgrade-dbcompat-using-qta"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade databases using the Query Tuning Assistant

**Learn page, split into 4 sections** · `upgrade-and-migration-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/upgrade-dbcompat-using-qta)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how the Query Tuning Assistant guides you through the recommended workflow to keep performance stability during upgrades to newer SQL Server versions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/upgrade-dbcompat-using-qta](https://learn.microsoft.com/en-us/sql/relational-databases/performance/upgrade-dbcompat-using-qta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions

When migrating from an older version of SQL Server to SQL Server 2014 (12.x) or later versions, and [upgrading the database compatibility level](https://learn.microsoft.com/en-us/sql/relational-databases/databases/view-or-change-the-compatibility-level-of-a-database) to the latest available, a workload might be exposed to the risk of performance regression. This is also possible to a lesser degree when upgrading between SQL Server 2014 (12.x) and any newer version.

In SQL Server 2014 (12.x) and later versions, all query optimizer changes are gated to the latest database compatibility level, so execution plans aren't changed right at point of upgrade but rather when a user changes the `COMPATIBILITY_LEVEL` database option to the latest available. For more information on query optimizer changes introduced in SQL Server 2014 (12.x), see [Cardinality Estimation (SQL Server)](<../../../03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/_index.md>). For more information about compatibility levels and how they can affect upgrades, see [Compatibility Levels and Database Engine Upgrades](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level#compatibility-levels-and-database-engine-upgrades).

This gating capability provided by the database compatibility level, in combination with Query Store gives you a great level of control over the query performance in the upgrade process if the upgrade follows the recommended workflow seen in the next diagram. For more information on the recommended workflow for upgrading the compatibility level, see [Change the database compatibility level and use the Query Store](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/change-the-database-compatibility-mode-and-use-the-query-store).

![Diagram of Recommended database upgrade workflow using Query Store.](<../../../_media/query_store_usage_5_b54278.png>)

This control over upgrades was further improved with SQL Server 2017 (14.x) where [automatic tuning](<../../Automatic_Tuning/automatic_tuning/_index.md>) was introduced and allows automating the last step in the recommended workflow.

Starting with SQL Server Management Studio v18, the **Query Tuning Assistant (QTA)** feature guides users through the recommended workflow to keep performance stability during upgrades to newer SQL Server versions, as documented in the section *Keep performance stability during the upgrade to newer SQL Server* of [Query Store Usage Scenarios](<../../Query_Store/query_store_usage_scenarios/_index.md>). However, QTA doesn't roll back to a previously known good plan as seen in the last step of the recommended workflow. Instead, QTA tracks any regressions found in the [Query Store **Regressed Queries**](<../../Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>) view, and iterate through possible permutations of applicable optimizer model variations so that a new better plan can be produced.

> **Important**
> QTA doesn't generate user workload. If running QTA in an environment that isn't used by your applications, ensure that you can still execute representative test workload on the targeted SQL Server Database Engine by other means.

## Sections (read in order)

1. [The Query Tuning Assistant workflow](<01_The_Query_Tuning_Assistant_workflo.md>)
2. [Start Query Tuning Assistant for database upgrades](<02_Start_Query_Tuning_Assistant_for_d.md>)
3. [Permissions](<03_Permissions.md>)
4. [Related content](<04_Related_content.md>)
