---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring/view_the_windows_application_log_windows_10"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-the-windows-application-log-windows-10"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View the Windows application log

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-the-windows-application-log-windows-10)

<!-- explainer:start -->
> **From Microsoft Learn** - When SQL Server is configured to use the Windows application log, each session writes events to that log. Learn how to view the Windows application log.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-the-windows-application-log-windows-10](https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-the-windows-application-log-windows-10); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  SQL Server is configured to use the Windows application log, each SQL Server session writes new events to that log. Unlike the SQL Server error log, a new application log is not created each time you start an instance of SQL Server.

  This article covers Windows 10 operating systems and later.

## To view the Windows application log

1. On the **Search bar**, type **Event Viewer**, and then select the **Event Viewer** desktop app.

1. In **Event Viewer**, expand the **Windows Logs** folder, and select the **Application** event log.

1. SQL Server events are identified by the entry **MSSQLSERVER** (named instances are identified with **MSSQL$**_<instance_name>_) in the **Source** column. SQL Server Agent events are identified by the entry SQLSERVERAGENT (for named instances of SQL Server, SQL Server Agent events are identified with **SQLAgent$**\<*instance_name*>). Microsoft Search service events are identified by the entry **Microsoft Search**.

1. To view the log of a different computer, right-click **Event Viewer (local)**. Select **Connect to another computer**, and fill in the fields to complete the **Select Computer** dialog box.

1. Optionally, to display only SQL Server events, on the **View** menu, select **Filter**. In the **Event source** list, select **MSSQLSERVER**. To view only SQL Server Agent events, instead select **SQLSERVERAGENT** in the **Event source** list.

1. To view more information about an event, double-click the event.

## Related content

- [View the SQL Server error log in SQL Server Management Studio (SSMS)](<view_the_sql_server_error_log_sql_server_mana.md>)
