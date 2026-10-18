---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/compare_execution_plans"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/compare-execution-plans"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compare execution plans

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/compare-execution-plans)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to compare similarities and differences between actual graphical execution plans by using SQL Server Management Studio Plan Comparison feature.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/compare-execution-plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/compare-execution-plans); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article describes how to compare similarities and differences between actual graphical execution plans by using SQL Server Management Studio Plan Comparison feature. This feature is available starting with SQL Server Management Studio v16.

> **Note**
> Actual execution plans are generated after the Transact-SQL queries or batches execute. Because of this, an actual execution plan contains runtime information, such as actual number of rows, resource usage metrics, and runtime warnings (if any). For more information, see [Display an actual execution plan](<display_an_actual_execution_plan.md>).

The ability to compare plans is something that database professionals might have to do for troubleshooting reasons:

- Find why a query or batch suddenly slowed down.
- Understand the effect of a query rewrite.
- Observe how a specific performance-enhancing change introduced to the schema design (like a new index) has effectively changed the execution plan.

The **Plan Comparison** menu option allows side-by-side comparison of two different execution plans, for easier identification of similarities and changes that explain the different behaviors for all the reasons stated previously. This option can compare between:

- Two previously saved execution plan files (*.sqlplan* extension).
- One active execution plan and one previously saved query execution plan.
- Two selected query plans in [Query Store](<../Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>).

> **Tip**
> Plan Comparison works with any *.sqlplan* files, even from older versions of SQL Server. Also, this option enables an offline compare, so there's no need to be connected to a SQL Server instance.

When two execution plans are compared, regions of the plan that **do essentially the same** are highlighted in the same color and pattern. Selecting a colored region in one plan will center the other plan on the matching node in that plan. You can still compare unmatched operators and nodes of the execution plans, but in that case you must manually select the operators to compare.

> **Important**
> Only nodes considered to change the shape of the plan are used to check for similarities. Therefore, there might be a node that isn't colored, in the middle of two nodes that are in the same subsection of the plan. The lack of color in this case implies that the nodes weren't considered when checking if the sections are equal.

## Compare execution plans

1. Open a previously saved query execution plan file (`.sqlplan`) using the **File** menu and selecting on **Open File**, or drag a plan file to Management Studio window. Alternatively, if you just executed a query and chose to display its execution plan, move to the **Execution Plan** tab in the results pane.

1. Right-click in a blank area of the execution plan and select **Compare Showplan**.

   ![Screenshot of Right-click Compare Showplan.](<../../_media/plancomparisonmenuoption_17ed9d.png>)

1. Choose the second query plan file that you would like to compare with. The second file opens so that you can compare the plans.

1. The compared plans open a new window, by default with one on top and one on the bottom. The default selection is the first occurrence of an operator or node that is common in the compared plans, but showing differences between plans. All highlighted operators and nodes exist in both compared plans. Selecting a highlighted operator in the top or left plans automatically selects the corresponding operator in the bottom or right plans. Selecting the root node operator in any of the compared plans (the `SELECT` node in the following image) also selects the respective root node operator in the other compared plan.

   ![Screenshot of Plan comparison of two saved plan files.](<../../_media/plancomparison_plans_a424fa.png>)

   > **Tip**
   > You can toggle the display of the execution plan comparison to side-by-side, by right-clicking a blank area of the execution plan and selecting **Toggle Splitter Orientation**.

   All zooming and navigation options available for execution plans work in plan comparison mode. For more information, see [Display an actual execution plan](<display_an_actual_execution_plan.md>).

1. A dual properties window also opens on the right side, in the scope of the default selection. Properties that exist in both compared operators but have differences, are preceded by the *not equal* sign (&ne;) for easier identification.

   ![Screenshot of Dual properties window.](<../../_media/plancomparison_properties_b3eb30.png>)

1. The **Showplan Analysis** comparison navigation window also opens on the bottom. Three tabs are available:

   1. In the **Statement Options** tab, the default selection is *Highlight similar operations* and the same highlighted operator or node in compared plans share the same color and line pattern. Navigate between similar areas in compared plans by selecting on a lime pattern. You can also choose to highlight differences in plans rather similarities, by selecting *Highlight operations not matching similar segments*.

      > **Note**
      > By default, database names are ignored when comparing plans to allow comparison of plans captured for databases that have different names, but share the same schema. For example, when comparing plans from databases `ProdDB` and `TestDB`. This behavior can be changed with the *Ignore database name when comparing operators* option.

      ![Screenshot of Showplan Analysis window.](<../../_media/plancomparison_analysis_6eea2a.png>)

   1. The **Multi Statement** tab is useful when comparing plans with multiple statements, by allowing the right statement pair to be compared.

      ![Screenshot of Multiple statements in compared plan.](<../../_media/plancomparison_multiple_80eb0b.png>)

   1. In the **Scenarios** tab, you can find an automated analysis of some of the most relevant aspects to look at in what relates to [Cardinality Estimation (SQL Server)](<../../03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/_index.md>) differences in compared plans. For each listed operator on the left pane, the right pane shows details about the scenario in the *Select here for more information about this scenario* link, and possible reasons to explain that scenario are listed.

      ![Screenshot of Different estimated rows.](<../../_media/plancomparison_scenarios_094181.png>)

   If this window is closed, right-click on a blank area of a compared plan, and select **Showplan Compare Options** to reopen.

   ![Screenshot of Plan compare options.](<../../_media/plancomparison_options_4fd40e.png>)

## Compare execution plans in Query Store

1. In Query Store, identify a query that has more than one execution plan. For more information on Query Store scenarios, see [Query Store Usage Scenarios](<../Query_Store/query_store_usage_scenarios/02_Identify_and_tune_top_resource_con.md#identify-and-tune-top-resource-consuming-queries>).

1. Use a combination of the **Shift** key and your mouse to select two plans for the same query.

   ![Screenshot of Select two plans in Query Store.](<../../_media/plancomparison_querystore_e41f6c.png>)

1. Use the button **Compare the plans for the select query in a separate window** to start plan comparison. Then steps 4 through 6 of *To compare execution plans* are applicable.

   ![Screenshot of Compare Showplan in Query Store.](<../../_media/plancomparison_querystoreoption_f09287.png>)
