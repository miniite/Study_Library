---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_get_audit_file_transact_sql/04_Permissions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_get_audit_file (Transact-SQL) - Permissions

[← Remarks](<03_Remarks.md>) · [Examples →](<05_Examples.md>) · section 4/7 of [sys.fn_get_audit_file (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - The sys.fn_get_audit_file system function returns information from an audit file created by a server audit in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**SQL Server**

SQL Server 2019 (15.x) and earlier versions require `CONTROL SERVER` permission on the server.

SQL Server 2022 (16.x) and later versions require `VIEW SERVER SECURITY AUDIT` permission on the server.

**Azure SQL Database**

Requires the `CONTROL DATABASE` permission.

- Server admins can access audit logs of all databases on the server.

- Non server admins can only access audit logs from the current database.

- Blobs that don't meet the above criteria are skipped (a list of skipped blobs is displayed in the query output message). The function returns logs only from blobs for which access is allowed.

**Fabric**

### Permissions required in Fabric SQL database

To manage auditing using Fabric workspace roles, users must have membership in the Fabric workspace **Contributor** role or higher permissions. 
To manage auditing with SQL permissions:
 - To configure the database audit, users must have ALTER ANY DATABASE AUDIT permission.
 - To view audit logs using T-SQL, users must have the VIEW DATABASE SECURITY AUDIT permission.

For more information, see [Auditing in Fabric SQL database](https://learn.microsoft.com/en-us/fabric/database/sql/auditing).

### Permissions required in Fabric Data Warehouse

Users must have the Fabric item `Audit` permission. For more information, see [Permissions](https://learn.microsoft.com/en-us/fabric/data-warehouse/sql-audit-logs#permissions).

---
