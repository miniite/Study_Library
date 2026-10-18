---
id: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology/upgrade_dbcompat_using_qta/01_The_Query_Tuning_Assistant_workflo"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/upgrade-dbcompat-using-qta"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade databases using the Query Tuning Assistant - The Query Tuning Assistant workflow

[← overview](<_index.md>) · [Start Query Tuning Assistant for database upgrades →](<02_Start_Query_Tuning_Assistant_for_d.md>) · section 1/4 of [Upgrade databases using the Query Tuning Assistant](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how the Query Tuning Assistant guides you through the recommended workflow to keep performance stability during upgrades to newer SQL Server versions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/upgrade-dbcompat-using-qta](https://learn.microsoft.com/en-us/sql/relational-databases/performance/upgrade-dbcompat-using-qta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The starting point of QTA assumes that a database from a previous version of SQL Server is moved (through [Attach a Database](https://learn.microsoft.com/en-us/sql/relational-databases/databases/attach-a-database) or [RESTORE Statements](<../../../08_Operations/Backup_and_Restore/restore_statements_transact_sql/_index.md>)) to a newer version of the SQL Server Database Engine, and the before-upgrade database compatibility level isn't changed immediately. QTA guides through the following steps:

1. Configure Query Store according to recommended settings for the workload duration (in days) set by the user. Think about the workload duration that matches your typical business cycle.

1. Request to start the required workload, so that Query Store can collect a baseline of workload data (if none available yet).

1. Upgrade to the target database compatibility level chosen by the user.

1. Request that a second pass of workload data is collected for comparison and regression detection.

1. Iterate through any regressions found based on [Query Store **Regressed Queries**](<../../Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>) view, experiment by collecting runtime statistics on possible permutations of applicable optimizer model variations, and measure the outcome.

1. Report on the measured improvements, and optionally allow those changes to be persisted using [plan guides](<../../Plan_Guides/plan_guides/_index.md>).

For more information on attaching a database, see [Database Detach and Attach](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-detach-and-attach-sql-server#AttachDb).

The following diagram shows how QTA only changes the last steps of the recommended workflow for upgrading the compatibility level using Query Store seen previously. Instead of choosing between the currently inefficient execution plan and the last known good execution plan, QTA presents tuning options that are specific for the selected regressed queries, to create a new improved state with tuned execution plans.

![Diagram of recommended database upgrade workflow using QTA.](<../../../_media/qta_usage_941b3e.png>)

### QTA Tuning internal search space

QTA targets only `SELECT` queries that can be executed from Query Store. Parameterized queries are eligible if the compiled parameter is known. Queries that depend on runtime constructs such as temporary tables or table variables aren't eligible at this time.

QTA targets known possible patterns of query regressions due to changes in [Cardinality Estimation (SQL Server)](<../../../03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/_index.md>) versions. For example, when upgrading a database from SQL Server 2012 (11.x) and database compatibility level 110, to SQL Server 2017 (14.x) and database compatibility level 140, some queries might regress because they were designed specifically to work with the CE version that existed in SQL Server 2012 (11.x) (CE 70). This doesn't mean that reverting from CE 140 to CE 70 is the only option. If only a specific change in the newer version is introducing the regression, then it's possible to hint that query to use just the relevant part of the previous CE version that was working better for the specific query, while still using all other improvements of newer CE versions. And also allow other queries in the workload that haven't regressed to benefit from newer CE improvements.

The CE patterns searched by QTA are:

- **Independence vs. correlation**: If independence assumption provides better estimations for the specific query, then the query hint `USE HINT ('ASSUME_MIN_SELECTIVITY_FOR_FILTER_ESTIMATES')` causes SQL Server to generate an execution plan by using minimum selectivity when estimating `AND` predicates for filters to account for correlation. For more information, see [USE HINT query hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query#use_hint) and [Versions of the CE](<../../../03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/01_Versions_of_the_CE.md#versions-of-the-ce>).

- **Simple containment vs. Base containment**: If a different join containment provides better estimations for the specific query, then the query hint `USE HINT ('ASSUME_JOIN_PREDICATE_DEPENDS_ON_FILTERS')` causes SQL Server to generate an execution plan by using the Simple Containment assumption instead of the default Base Containment assumption. For more information, see [USE HINT query hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query#use_hint) and [Versions of the CE](<../../../03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/01_Versions_of_the_CE.md#versions-of-the-ce>).

- **Multi-statement table-valued function (MSTVF) fixed cardinality guess** of 100 rows vs. 1 row: If the default fixed estimation for TVFs of 100 rows doesn't result in a more efficient plan than using the fixed estimation for TVFs of 1 row (corresponding to the default under the query optimizer CE model of SQL Server 2008 R2 (10.50.x) and earlier versions), then the query hint `QUERYTRACEON 9488` is used to generate an execution plan. For more information on MSTVFs, see [Create User-defined Functions (Database Engine)](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/create-user-defined-functions-database-engine#TVF).

As a last resort, if the narrow scoped hints aren't yielding good enough results for the eligible query patterns, then full use of CE 70 is also considered, by using the query hint `USE HINT ('FORCE_LEGACY_CARDINALITY_ESTIMATION')` to generate an execution plan.

> **Important**
> Any hint forces certain behaviors that might be addressed in future SQL Server updates. We recommend you only apply hints when no other option exists, and plan to revisit hinted code with every new upgrade. By forcing behaviors, you might be precluding your workload from benefiting of enhancements introduced in newer versions of SQL Server.
