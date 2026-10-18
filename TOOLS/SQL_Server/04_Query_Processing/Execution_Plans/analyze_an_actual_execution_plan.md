---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/analyze_an_actual_execution_plan"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/analyze-an-actual-execution-plan"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze an actual execution plan

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/analyze-an-actual-execution-plan)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to analyze actual graphical execution plans, which contain runtime information, by using SQL Server Management Studio Plan Analysis feature.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/analyze-an-actual-execution-plan](https://learn.microsoft.com/en-us/sql/relational-databases/performance/analyze-an-actual-execution-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article describes how you can analyze actual graphical execution plans by using SQL Server Management Studio Plan Analysis feature. This feature is available starting with SQL Server Management Studio v17.4. Install the latest version of [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/install/install).

## Remarks

Actual execution plans are generated after the Transact-SQL queries or batches execute. Because of this, an actual execution plan contains runtime information, such as actual number of rows, resource usage metrics and runtime warnings (if any). For more information, see [Display an actual execution plan](<display_an_actual_execution_plan.md>).

Query performance troubleshooting requires significant expertise in understanding query processing and execution plans, to actually find and fix root causes. For more information, see [Logical and physical showplan operator reference](<showplan_logical_and_physical_operators_refer/_index.md>), and [Query processing architecture guide](<../Query_Optimizer/query_processing_architecture_guide/_index.md>)

SQL Server Management Studio includes functionality that implements some degree of automation in the task of actual execution plan analysis, especially for large and complex plans. The goal is to make it easier to find scenarios of inaccurate [Cardinality Estimation](<../../03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/_index.md>) and get recommendations on which possible mitigations might be available.

> **Important**
> Ensure proper testing of proposed mitigations before applying them on production environments.

## Analyze an execution plan for a query

1. Open a previously saved query execution plan file (`.sqlplan`) using the **File** menu and selecting on **Open File**, or drag a plan file to Management Studio window. Alternatively, if you just executed a query and chose to display its execution plan, move to the **Execution Plan** tab in the results pane.

1. Right-click in a blank area of the execution plan and select **Analyze Actual Execution Plan**.

   ![Screenshot showing right-click analyze actual execution plan.](<../../_media/plan_analysis_menu_option_e0b6ee.png>)

1. The **Showplan Analysis** window opens on the bottom. The **Multi Statement** tab is useful when analyzing plans with multiple statements, by allowing the right statement to be analyzed.

1. Select the Scenarios tab to see details on the issues found for the actual execution plan. For each listed operator on the left pane, the right pane shows details about the scenario in the *Select here for more information about this scenario* link, and possible reasons to explain that scenario are listed.

![Screenshot of execution plan analysis results.](<../../_media/plananalysis_scenarios_e42f34.png>)

## Related content

- [Query Profiling Infrastructure](<query_profiling_infrastructure/_index.md>)
- [Execution plan overview](<execution_plans.md>)
- [Query processing architecture guide](<../Query_Optimizer/query_processing_architecture_guide/_index.md>)
- [Display an actual execution plan](<display_an_actual_execution_plan.md>)
