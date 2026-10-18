---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/04_Steps_to_assess_the_CE_version"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality Estimation (SQL Server) - Steps to assess the CE version

[← Use extended events to assess the CE version](<03_Use_extended_events_to_assess_the.md>) · [How to activate the best query plan →](<05_How_to_activate_the_best_query_pla.md>) · section 4/8 of [Cardinality Estimation (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - The SQL Server Query Optimizer selects query plans that have the lowest estimated processing cost, which it determines based on rows processed and a cost model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Next are steps you can use to assess whether any of your most important queries perform worse under the latest CE. Some of the steps are performed by running a code sample presented in a preceding section.

1. Open SQL Server Management Studio (SSMS). Ensure your SQL Server database is set to the highest available compatibility level.

1. Perform the following preliminary steps:

   1. Open SQL Server Management Studio (SSMS).

   1. Run the Transact-SQL to ensure that your SQL Server database is set to the highest available compatibility level.

   1. Ensure that your database has its `LEGACY_CARDINALITY_ESTIMATION` configuration turned `OFF`.

   1. Clear your Query Store. In your database, ensure that [Query Store is ON](<../../../04_Query_Processing/Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>).

   1. Run the statement: `SET NOCOUNT OFF;`

1. Run the statement: `SET STATISTICS XML ON;`

1. Run your important query.

1. In the results pane, on the **Messages** tab, note the actual number of rows affected.

1. In the results pane on the **Results** tab, double-click the cell that contains the statistics in XML format. A graphic query plan is displayed.

1. Right-click the first box in the graphic query plan, and then select **Properties**.

1. For later comparison with a different configuration, note the values for the following properties:

   - **CardinalityEstimationModelVersion**.

   - **Estimated Number of Rows**.

   - **Estimated I/O Cost**, and several similar *Estimated* properties that involve actual performance rather than row count predictions.

   - **Logical Operation** and **Physical Operation**. *Parallelism* is a good value.

   - **Actual Execution Mode**. *Batch* is a good value, better than *Row*.

1. Compare the estimated number of rows to the actual number of rows. Is the CE inaccurate by 1% (high or low), or by 10%?

1. Run: `SET STATISTICS XML OFF;`

1. Run the Transact-SQL to decrease the compatibility level of your database by one level (such as from 130 down to 120).

1. Rerun all the non-preliminary steps.

1. Compare the CE property values from the two runs.

   - Is the inaccuracy percentage under the newest CE less than under the older CE?

1. Finally, compare the various performance property values from the two runs.

   - Did your query use a different plan under the two differing CE estimations?

   - Did your query run slower under the latest CE?

   - Unless your query runs better and with a different plan under the older CE, you almost certainly want the latest CE.

   - However, if your query runs with a faster plan under the older CE, consider forcing the system to use the faster plan and to ignore the CE. This way you can have the latest CE on for everything, while keeping the faster plan in the one odd case.
