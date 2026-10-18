---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_mi_prepare_log_replay_service/02_Permissions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for LRS migration - SQL Server migration in Azure Arc - Permissions

[← Prerequisites + Supported SQL Server versions](<01_Prerequisites_Supported_SQL_Server.md>) · [Create a storage account →](<03_Create_a_storage_account.md>) · section 2/6 of [Prepare environment for LRS migration - SQL Server migration in Azure Arc](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Prepare your SQL Server instance enabled by Azure Arc for migration to Azure SQL Managed Instance by using the Log Replay Service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes the permissions that you need to migrate your SQL Server instance to SQL Managed Instance through the Azure portal.

On the source SQL Server instance, you need the following permissions:

- If you enable [least privilege](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/configure-least-privilege), necessary permissions such as **sysadmin** are [granted](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/configure-windows-accounts-agent#database-migration) as needed during the database migration process.
- If you can't use least privilege, you need **sysadmin** permissions on the source SQL Server instance.

To migrate with LRS, you need one of the following permissions on the SQL Managed Instance target:

- [SQL Managed Instance Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/databases#sql-managed-instance-contributor) role
- A role with the following permission: `Microsoft.Sql/managedInstances/databases/*`
