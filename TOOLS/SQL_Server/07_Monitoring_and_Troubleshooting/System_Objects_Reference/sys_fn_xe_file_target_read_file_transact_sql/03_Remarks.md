---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_xe_file_target_read_file_transact_sql/03_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-xe-file-target-read-file-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_xe_file_target_read_file (Transact-SQL) - Remarks

[← Table returned](<02_Table_returned.md>) · [Examples →](<04_Examples.md>) · section 3/5 of [sys.fn_xe_file_target_read_file (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - The sys.fn_xe_file_target_read_file system function reads files created by the Extended Events asynchronous file target.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-xe-file-target-read-file-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-xe-file-target-read-file-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reading large result sets by executing `sys.fn_xe_file_target_read_file` in Management Studio might result in an error. Use the **Results to File** mode (in SQL Server Management Studio, **Ctrl+Shift+F**) to export large result sets to a human-readable file, to read the file with another tool instead.

SQL Server 2008 (10.0.x) and SQL Server 2008 R2 (10.50.x) accept trace results generated in XEL and XEM format. SQL Server 2012 (11.x) Extended Events only support trace results in XEL format. We recommend that you use Management Studio to read trace results in XEL format.

### Azure SQL

In Azure SQL Managed Instance or Azure SQL Database, the files created by the `event_file` target are always stored as blobs in an Azure Storage container.

You can use `sys.fn_xe_file_target_read_file` to read data from these blobs if a credential allowing access to the Azure Storage container exists. For a walkthrough, review [Create an event session with an event_file target in Azure Storage](https://learn.microsoft.com/en-us/azure/azure-sql/database/xevent-code-event-file).

You can specify a local file name to read the `system_health` session in Azure SQL Managed Instance without creating a credential. For more information, see the last example in [A. Retrieve data from files in the local file system](#a-retrieve-data-from-files-in-the-local-file-system).

In all other cases, if you specify a local file system path, you receive an error message similar to:

```output
Msg 40538, Level 16, State 3, Line 15
A valid URL beginning with 'https://' is required as value for any filepath specified.
```

## Permissions

In SQL Server 2019 (15.x) and previous versions, requires `VIEW SERVER STATE` permission on the server.

In SQL Server 2022 (16.x) and later versions, requires `VIEW SERVER PERFORMANCE STATE` permission on the server, or `VIEW DATABASE PERFORMANCE STATE` permission on the database.
