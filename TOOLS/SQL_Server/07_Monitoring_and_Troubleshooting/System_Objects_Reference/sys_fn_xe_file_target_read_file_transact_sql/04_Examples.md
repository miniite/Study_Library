---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_xe_file_target_read_file_transact_sql/04_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-xe-file-target-read-file-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_xe_file_target_read_file (Transact-SQL) - Examples

[← Remarks](<03_Remarks.md>) · [Related content →](<05_Related_content.md>) · section 4/5 of [sys.fn_xe_file_target_read_file (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - The sys.fn_xe_file_target_read_file system function reads files created by the Extended Events asynchronous file target.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-xe-file-target-read-file-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-xe-file-target-read-file-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. Retrieve data from files in the local file system

For SQL Server 2014 (12.x) and previous versions, the following example gets all the rows from all the files, including both the `.xel` and `.xem` file. In this example, the file targets and metafiles are located in the trace folder in the `C:\traces\` folder.

```sql
SELECT *
FROM sys.fn_xe_file_target_read_file('C:\traces\*.xel', 'C:\traces\metafile.xem', NULL, NULL);
```

In SQL Server 2016 (13.x) and later versions, the following example retrieves events inside all `.xel` files in the default folder. The default location is `\MSSQL\Log` within the installation folder of the instance.

```sql
SELECT *
FROM sys.fn_xe_file_target_read_file('*.xel', NULL, NULL, NULL);
```

In SQL Server 2017 (14.x) and later versions, the following example retrieves only data from the last day, from the built-in `system_health` session. The `system_health` session is an Extended Events session that is included by default with SQL Server. For more information, see [Use the system_health session](<../../Extended_Events/use_the_system_health_session.md>).

```sql
SELECT *
FROM sys.fn_xe_file_target_read_file('system_health*.xel', NULL, NULL, NULL)
WHERE CAST (timestamp_utc AS DATETIME2 (7)) > DATEADD(DAY, -1, GETUTCDATE());
```

### B. Retrieve data from blobs in an Azure Storage container

Read data from all blobs in the container with names starting with `xe_session_`.

```sql
SELECT *
FROM sys.fn_xe_file_target_read_file(
    'https://<storage-account-name>.blob.core.windows.net/<container-name>/xe_session_',
    NULL,
    NULL,
    NULL
);
```

Read data from the `xe_session_0_133614763336380000.xel` blob.

```sql
SELECT *
FROM sys.fn_xe_file_target_read_file(
    'https://<storage-account-name>.blob.core.windows.net/<container-name>/xe_session_0_133614763336380000.xel',
    NULL,
    NULL,
    NULL
);
```

Read data from the `xe_session_0_133614763336380000.xel` blob starting with offset 33280.

```sql
SELECT *
FROM sys.fn_xe_file_target_read_file(
    'https://<storage-account-name>.blob.core.windows.net/<container-name>/xe_session_',
    NULL,
    'https://<storage-account-name>.blob.core.windows.net/<container-name>/xe_session_0_133614763336380000.xel',
    33280
);
```
