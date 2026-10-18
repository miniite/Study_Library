---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring/view_the_sql_server_error_log_sql_server_mana"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-the-sql-server-error-log-sql-server-management-studio"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View the SQL Server error log in SQL Server Management Studio (SSMS)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-the-sql-server-error-log-sql-server-management-studio)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the SQL Server error log, which contains user-defined events and certain system events you can use for troubleshooting.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-the-sql-server-error-log-sql-server-management-studio](https://learn.microsoft.com/en-us/sql/relational-databases/performance/view-the-sql-server-error-log-sql-server-management-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The SQL Server error log contains user-defined events and certain system events you can use for troubleshooting.

## View the logs

1. In SQL Server Management Studio, select **Object Explorer**. To open **Object Explorer**, select `F8`. Or on the top menu, select **View**, and then select **Object Explorer**:

   ![Screenshot of the Object Explorer in the SSMS menu.](<../../_media/object_explorer_33b1a1.png>)

1. In **Object Explorer**, connect to an instance of SQL Server, and then expand that instance.

1. Find and expand the **Management** section (assuming you have permissions to see it).

1. Right-click **SQL Server Logs**, select **View**, and then choose **SQL Server Log**.

   ![View the SQL Server Log in SSMS.](<../../_media/view_sqlserver_log_ssms_323d35.png>)

1. The **Log File Viewer** appears (it might take a moment) with a list of logs for you to view.

## Related content

- [SQL Server Configuration Manager: Configure SQL Server error logs](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/scm-services-configure-sql-server-error-logs)
- [sys.sp_readerrorlog (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-readerrorlog-transact-sql)
