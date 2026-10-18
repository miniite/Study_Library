---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_get_audit_file_transact_sql/05_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_get_audit_file (Transact-SQL) - Examples

[← Permissions](<04_Permissions.md>) · [More information →](<06_More_information.md>) · section 5/7 of [sys.fn_get_audit_file (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - The sys.fn_get_audit_file system function returns information from an audit file created by a server audit in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**SQL Server**

This example reads from a file that is named `\\serverName\Audit\HIPAA_AUDIT.sqlaudit`.

```sql
SELECT *
FROM sys.fn_get_audit_file(
    '\\serverName\Audit\HIPAA_AUDIT.sqlaudit',
    DEFAULT,
    DEFAULT
);
GO
```

For a full example about how to create an audit, see [SQL Server Audit (Database Engine)](https://learn.microsoft.com/en-us/sql/relational-databases/security/auditing/sql-server-audit-database-engine).

**Azure SQL Database**

This example reads from a file that is named `ShiraServer/MayaDB/SqlDbAuditing_Audit/2017-07-14/10_45_22_173_1.xel`:

```sql
SELECT *
FROM sys.fn_get_audit_file(
    'https://mystorage.blob.core.windows.net/sqldbauditlogs/ShiraServer/MayaDB/SqlDbAuditing_Audit/2017-07-14/10_45_22_173_1.xel',
    DEFAULT,
    DEFAULT
);
GO
```

This example reads from the same file as previously shown, but with more T-SQL clauses (`TOP`, `ORDER BY`, and `WHERE` clause for filtering the audit records returned by the function):

```sql
SELECT TOP 10 *
FROM sys.fn_get_audit_file(
    'https://mystorage.blob.core.windows.net/sqldbauditlogs/ShiraServer/MayaDB/SqlDbAuditing_Audit/2017-07-14/10_45_22_173_1.xel',
    DEFAULT,
    DEFAULT
)
WHERE server_principal_name = 'admin1'
ORDER BY event_time;
GO
```

For information on setting up Azure SQL Database auditing, see [Get Started with SQL Database auditing](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-auditing).

**Fabric**

For Fabric Data Warehouse and SQL database in Fabric, `sys.fn_get_audit_file` is supported but [sys.fn_get_audit_file_v2 (Transact-SQL)](<../sys_fn_get_audit_file_v2_transact_sql/_index.md>) is recommended. 

For more information and examples, see:

- [Configure Auditing in Fabric SQL database](https://learn.microsoft.com/en-us/fabric/database/sql/auditing)
- [Configure Auditing in Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/configure-sql-audit-logs)

---

## Limitations

Selecting rows from `sys.fn_get_audit_file` within a Create Table As Select (CTAS) or `INSERT INTO` is a limitation when running on Azure Synapse Analytics. Although the query completes successfully and no error messages appear, there are no rows present in the table created using CTAS or `INSERT INTO`.
