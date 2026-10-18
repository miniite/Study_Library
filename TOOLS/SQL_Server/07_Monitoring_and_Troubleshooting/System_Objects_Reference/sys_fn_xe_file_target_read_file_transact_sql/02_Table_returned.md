---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_xe_file_target_read_file_transact_sql/02_Table_returned"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-xe-file-target-read-file-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_xe_file_target_read_file (Transact-SQL) - Table returned

[← Syntax + Arguments](<01_Syntax_Arguments.md>) · [Remarks →](<03_Remarks.md>) · section 2/5 of [sys.fn_xe_file_target_read_file (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - The sys.fn_xe_file_target_read_file system function reads files created by the Extended Events asynchronous file target.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-xe-file-target-read-file-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-xe-file-target-read-file-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Column name | Data type | Description |
| --- | --- | --- |
| `module_guid` | **uniqueidentifier** | The event module GUID. Not nullable. |
| `package_guid` | **uniqueidentifier** | The event package GUID. Not nullable. |
| `object_name` | **nvarchar(256)** | The name of the event. Not nullable. |
| `event_data` | **nvarchar(max)** | The event contents, in XML format. Not nullable. |
| `file_name` | **nvarchar(260)** | The name of the file that contains the event. Not nullable. |
| `file_offset` | **bigint** | The offset of the buffer in the file that contains the event. Not nullable. |
| `timestamp_utc` | **datetime2(7)** | The date and time (UTC timezone) of the event. Not nullable.<br /><br />**Applies to**: SQL Server 2017 (14.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance. |
