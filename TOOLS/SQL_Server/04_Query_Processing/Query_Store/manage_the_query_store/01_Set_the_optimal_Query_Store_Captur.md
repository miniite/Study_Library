---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/manage_the_query_store/01_Set_the_optimal_Query_Store_Captur"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for managing the Query Store - Set the optimal Query Store Capture Mode

[← overview](<_index.md>) · [Custom capture policies →](<02_Custom_capture_policies.md>) · section 1/7 of [Best practices for managing the Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn best practices for managing the SQL Server Query Store, including version specific details, managing custom capture policies, and other performance features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/manage-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Keep the most relevant data in Query Store. The following table describes typical scenarios for each Query Store Capture Mode:

|Query Store Capture Mode|Scenario|
|------------------------|--------------|
|**All**|Analyze your workload thoroughly in terms of all queries' shapes and their execution frequencies and other statistics.<br /><br />Identify new queries in your workload.<br /><br />Detect if ad hoc queries are used to identify opportunities for user or auto parameterization.<br /><br />Note: This is the default capture mode in SQL Server 2016 (13.x) and SQL Server 2017 (14.x).|
|**Auto**|Focus your attention on relevant and actionable queries. An example is those queries that execute regularly or that have significant resource consumption.<br /><br />Note: In SQL Server 2019 (15.x) and later versions this is the default capture mode.|
|**None**|You've already captured the query set that you want to monitor in runtime and you want to eliminate the distractions that other queries might introduce.<br /><br />None is suitable for testing and benchmarking environments.<br /><br />None is also appropriate for software vendors who ship Query Store configuration configured to monitor their application workload.<br /><br />None should be used with caution because you might miss the opportunity to track and optimize important new queries. Avoid using None unless you have a specific scenario that requires it.|
|**Custom**|SQL Server 2019 (15.x) introduced a custom capture mode under the `ALTER DATABASE ... SET QUERY_STORE` command. While Auto is default and recommended, if there is still any concern about the overhead Query Store might introduce, database administrators can use custom capture policies to further tune the Query Store capture behavior. For more information and recommendations, see [Custom capture policies](#custom-capture-policies) later in this article. For more information on this syntax, see [ALTER DATABASE SET Options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#query_capture_mode--all--auto--custom--none-).|

> **Note**
> Cursors, queries inside stored procedures, and natively compiled queries are always captured when Query Store Capture Mode is set to **All**, **Auto**, or **Custom**. To capture natively compiled queries, enable collection of per-query statistics by using [sys.sp_xtp_control_query_exec_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-xtp-control-query-exec-stats-transact-sql).

## Keep the most relevant data in Query Store

Configure Query Store to contain only the relevant data so that it runs continuously and provides a great troubleshooting experience with a minimal impact on your regular workload.

The following table provides best practices:

|Best practice|Setting|
|-------------------|-------------|
|Limit retained historical data.|Configure time-based policy to activate autocleanup.|
|Filter out nonrelevant queries.|Configure **Query Store Capture Mode** to **Auto**.|
|Delete less relevant queries when the maximum size is reached.|Activate size-based cleanup policy.|
