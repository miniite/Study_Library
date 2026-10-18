---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring/open_activity_monitor_sql_server_management_s"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/open-activity-monitor-sql-server-management-studio"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Open Activity Monitor in SQL Server Management Studio (SSMS)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/open-activity-monitor-sql-server-management-studio)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to open Activity Monitor in SQL Server Management Studio (SSMS). Activity Monitor queries the monitored instance to obtain information to display.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/open-activity-monitor-sql-server-management-studio](https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/open-activity-monitor-sql-server-management-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

[Activity Monitor](<activity_monitor.md>) runs queries on the monitored instance to obtain information for the Activity Monitor display panes. When the refresh interval is set to less than 10 seconds, the time that is used to run these queries can affect server performance. Install the latest version of [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/install/install)

<a id="Permissions"></a>

## Permissions

To view actual activity, you must have `VIEW SERVER STATE` permission. To view the Data File I/O section of Activity Monitor, you must have `CREATE DATABASE`, `ALTER ANY DATABASE`, or `VIEW ANY DEFINITION` permission in addition to `VIEW SERVER STATE`.

To `KILL` a process, a user must be a member of the `sysadmin` or `processadmin` fixed server roles.

## Open Activity Monitor

### Object Explorer

Right-click on the top-level object for a SQL Server connection, and select **Activity Monitor**.

### Toolbar

From the Standard toolbar, select the **Activity Monitor** icon. It's in the middle, just to the right of the undo/redo buttons. To aid in finding it, hover over each icon until you find the **Activity Monitor**.

Complete the **Connect to Server** dialog box if you aren't already connected to an instance of SQL Server you want to monitor.

## Launch Activity Monitor and Object Explorer on startup

1. From the **Tools** menu, select **Options**.

1. In the **Options** dialog box, expand **Environment**, and then select **Startup**.

1. From the **At startup** dropdown list, select **Open Object Explorer and Activity Monitor**.

1. Select **OK**.

   ![Screenshot of the SQL Server Management Studio Options, showing the Startup page.](<../../_media/open_object_explorer_0be3a0.png>)

## Set the Activity Monitor refresh interval

1. Open the Activity Monitor.

1. Right-click **Overview**, select **Refresh Interval**, and then select the interval in which Activity Monitor should obtain new instance information.

## Related content

- [Activity Monitor](<activity_monitor.md>)
