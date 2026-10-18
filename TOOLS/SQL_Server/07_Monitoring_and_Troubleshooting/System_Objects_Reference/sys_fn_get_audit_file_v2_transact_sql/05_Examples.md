---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_get_audit_file_v2_transact_sql/05_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_get_audit_file_v2 (Transact-SQL) - Examples

[← Permissions](<04_Permissions.md>) · [More information →](<06_More_information.md>) · section 5/7 of [sys.fn_get_audit_file_v2 (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - The sys.fn_get_audit_file_v2 system function replaces sys.fn_get_audit_file, and returns information from an audit file created by a server audit.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. View SQL audit logs for Azure SQL Database

This example retrieves audit logs from a specific Azure Blob Storage location, filtering records between `2023-11-17T08:40:40Z` and `2023-11-17T09:10:40Z`.

```sql
SELECT *
FROM sys.fn_get_audit_file_v2(
    'https://<storage_account>.blob.core.windows.net/sqldbauditlogs/server_name/database_name/SqlDbAuditing_ServerAudit/',
    DEFAULT,
    DEFAULT,
    '2023-11-17T08:40:40Z',
    '2023-11-17T09:10:40Z')
```

### B. View SQL audit logs for Fabric Data Warehouse

This example retrieves audit logs from OneLake folder aligned with the current workspace and warehouse, filtering records between `2023-11-17T08:40:40Z` and `2023-11-17T09:10:40Z`.

In the Fabric portal, retrieve your `workspaceID` and `warehouseID`:
- `<workspaceID>`: Visit your workspace in the Fabric portal. Find the workspace GUID in the URL after the `/groups/` section, or by running `SELECT @@SERVERNAME` in an existing warehouse. If your `/groups/` URL is followed by `/me/`, you're using the default workspace, and currently SQL Audit for Fabric Data Warehouse is not supported in the default workspace. 
- `<warehouseID>`: Visit your warehouse in the Fabric portal. Find the warehouse ID in the URL after the `/warehouses/` section. 

```sql
SELECT *
FROM sys. fn_get_audit_file_v2(
    'https://onelake.blob.fabric.microsoft.com/{workspaceId}/{warehouseId}/Audit/sqldbauditlogs/',
    DEFAULT,
    DEFAULT,
    '2023-11-17T08:40:40Z',
    '2023-11-17T09:10:40Z')
```

### C. View SQL audit logs for SQL database in Microsoft Fabric

This example retrieves audit logs from OneLake in Microsoft Fabric, between `2025-11-17T08:40:40Z` and `2025-11-17T09:10:40Z`.

In the following script, you need to provide your Microsoft Fabric workspace ID and database ID. Both can be found in the URL from the Fabric portal. For example: `https://fabric.microsoft.com/groups/<fabric workspace id>/sqldatabases/<fabric sql database id>`. The first unique identifier string in the URL is the Fabric workspace ID, and the second unique identifier string is the SQL database ID.

- Replace `<fabric_workspace_id>` with your Fabric workspace ID. You can [find the ID of a workspace](https://learn.microsoft.com/en-us/fabric/admin/portal-workspace#identify-your-workspace-id) easily in the URL, it's the unique string inside two `/` characters after `/groups/` in your browser window.
- Replace `<fabric sql database id>` with your SQL database in Fabric database ID. You can find the ID of the database item easily in the URL, it's the unique string inside two `/` characters after `/sqldatabases/` in your browser window.

```sql
SELECT *
FROM sys.fn_get_audit_file_v2(
    'https://onelake.blob.fabric.microsoft.com/<fabric workspace id>/<fabric sql database id>/Audit/sqldbauditlogs/',
    DEFAULT,
    DEFAULT,
    '2025-11-17T08:40:40Z',
    '2025-11-17T09:10:40Z')
```
