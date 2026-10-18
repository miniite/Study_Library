---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring/activity_monitor"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/activity-monitor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Activity Monitor

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/activity-monitor)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Activity Monitor in SQL Server Management Studio to display information about SQL Server processes and how these processes affect the current instance of SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/activity-monitor](https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/activity-monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Activity Monitor in SQL Server Management Studio (SSMS) displays information about SQL Server processes and how these processes affect the current instance of SQL Server. Install the latest version of [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/install/install).
  
Activity Monitor is a tabbed document window with the following expandable and collapsible panes: **Overview**, **Processes**, **Resource Waits**, **Data File I/O**, **Recent Expensive Queries**, and **Active Expensive Queries**. When any pane is expanded, Activity Monitor queries the instance for information. When a pane is collapsed, all querying activity stops for that pane. You can  expand one or more panes at the same time to view different kinds of activity on the instance.  
 
## Customize columns
For columns included in the **Processes**, **Resource Waits**, **Data File I/O**, **Recent Expensive Queries**, and **Active Expensive Queries** panes, customize the display as follows:  
  
1. To rearrange column order, select the column heading and drag it to another location in the heading ribbon.  
  
1. To sort a column, select the column name.  
  
1. To filter on one or more columns, select the dropdown list arrow in the column heading, and then select a value.  

## Related content

- [Open Activity Monitor in SQL Server Management Studio (SSMS)](<open_activity_monitor_sql_server_management_s.md>)
- [Server Performance and Activity Monitoring](<server_performance_and_activity_monitoring/_index.md>)
