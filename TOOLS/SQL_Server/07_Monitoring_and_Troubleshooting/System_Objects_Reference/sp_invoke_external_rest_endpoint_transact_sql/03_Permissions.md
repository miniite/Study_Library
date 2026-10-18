---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/03_Permissions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_invoke_external_rest_endpoint (Transact-SQL) - Permissions

[← Arguments](<02_Arguments.md>) · [Response format →](<04_Response_format.md>) · section 3/11 of [sys.sp_invoke_external_rest_endpoint (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - The sp_invoke_external_rest_endpoint stored procedure invokes an HTTPS REST endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Database permissions

Requires EXECUTE ANY EXTERNAL ENDPOINT database permission.

For example:

```sql
GRANT EXECUTE ANY EXTERNAL ENDPOINT TO [<PRINCIPAL>];
```

### Enable in SQL Server 2025 and Azure SQL Managed Instance

The `sp_invoke_external_rest_endpoint` stored procedure is available in SQL Server 2025 (17.x) and Azure SQL Managed Instance with the **SQL Server 2025** or **Always-up-to-date** [update policy](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy) and is disabled by default.

To enable the `sp_invoke_external_rest_endpoint` stored procedure in SQL Server 2025 (17.x) and Azure SQL Managed Instance, run the following T-SQL code:

```sql
EXECUTE sp_configure 'external rest endpoint enabled', 1;
RECONFIGURE WITH OVERRIDE;
```

To execute `sp_configure` to change a configuration option or to run the [RECONFIGURE](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/reconfigure-transact-sql) statement, a user must be granted the ALTER SETTINGS server-level permission. The ALTER SETTINGS permission is implicitly held by the sysadmin and serveradmin fixed [server roles](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/server-level-roles).

> **Note**
> `sp_invoke_external_rest_endpoint` is enabled by default in Azure SQL Database and SQL database in Fabric.
