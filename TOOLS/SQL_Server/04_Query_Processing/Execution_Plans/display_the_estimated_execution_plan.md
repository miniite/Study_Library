---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/display_the_estimated_execution_plan"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-the-estimated-execution-plan"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Display the Estimated Execution Plan

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-the-estimated-execution-plan)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to generate graphical estimated execution plans by using SQL Server Management Studio. An estimated execution plan contains no runtime information.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-the-estimated-execution-plan](https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-the-estimated-execution-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics (dedicated SQL pool only)](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article describes how to generate graphical estimated execution plans by using SQL Server Management Studio (SSMS). When estimated execution plans are generated, the T-SQL queries or batches do not execute. Because of this, an estimated execution plan does not contain any runtime information, such as actual resource usage metrics or runtime warnings. Instead, the execution plan that is generated displays the query execution plan that SQL Server Database Engine would most probably use if the queries were actually executed, and displays the estimated rows flowing through the several operators in the plan.

 To use this feature, users must have the appropriate permissions to execute the T-SQL query for which a graphical execution plan is being generated, and they must be granted the SHOWPLAN permission for all databases referenced by the query.  

 Estimated execution plans through SSMS, [EXPLAIN](https://learn.microsoft.com/en-us/sql/t-sql/queries/explain-transact-sql), and [SET SHOWPLAN_XML](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-showplan-xml-transact-sql) are available for dedicated SQL pools (formerly SQL DW) and dedicated SQL pools in Azure Synapse Analytics.

## Display the estimated execution plan for a query

1. On the toolbar, select **Database Engine Query**. You can also open an existing query and display the estimated execution plan by selecting the **Open File** toolbar button and locating the existing query.  

1. Enter the query for which you would like to display the estimated execution plan.  

1. On the **Query** menu, select **Display Estimated Execution Plan** or select the **Display Estimated Execution Plan** toolbar button. The estimated execution plan is displayed on the **Execution Plan** tab in the results pane. 

    ![A screenshot from SQL Server Management Studio showing the estimated execution plan button on the toolbar.](<../../_media/estimatedexecplantoolbar_b06e02.png>)

    To view additional information, pause the mouse over the logical and physical operator icons and view the description and properties of the operator in the displayed ToolTip. Alternatively, you can view operator properties in the Properties window. If Properties is not visible, right-click an operator and select **Properties**. Select an operator to view its properties.  

    ![A screenshot from SQL Server Management Studio indicating where to right-click the Properties in a plan operator.](<../../_media/plan_properties_d5a8a3.png>)

1. To alter the display of the execution plan, right-click the execution plan and select **Zoom In**, **Zoom Out**, **Custom Zoom**, or **Zoom to Fit**. **Zoom In** and **Zoom Out** allow you to magnify or reduce the execution plan by fixed amounts. **Custom Zoom** allows you to define your own display magnification, such as zooming at 80 percent. **Zoom to Fit** magnifies the execution plan to fit the result pane. Alternatively, use a combination of the CTRL key and your mouse wheel to activate **dynamic zoom**.  

1. To navigate the display of the execution plan, use the vertical and horizontal scroll bars, or **select and hold on any blank area** of the execution plan, and **drag your mouse**. Alternatively, select and hold the plus (+) sign in the right lower corner of the execution plan window, to display a miniature map of the entire execution plan.

> **Note**
> Alternatively, use [SET SHOWPLAN_XML](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-showplan-xml-transact-sql) to return execution plan information for each statement without executing it. If used in SQL Server Management Studio, the *Results* tab will have a link to open the execution plan in graphical format.   

## Related content

- [Execution plan overview](<execution_plans.md>)
- [Query processing architecture guide](<../Query_Optimizer/query_processing_architecture_guide/_index.md>)
- [Display an actual execution plan](<display_an_actual_execution_plan.md>)
