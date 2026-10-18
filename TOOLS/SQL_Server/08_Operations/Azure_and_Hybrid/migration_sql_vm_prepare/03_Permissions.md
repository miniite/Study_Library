---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_vm_prepare/03_Permissions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for a SQL VM migration - SQL Server migration in Azure Arc - Permissions

[← Supported SQL Server versions](<02_Supported_SQL_Server_versions.md>) · [Create a storage account →](<04_Create_a_storage_account.md>) · section 3/8 of [Prepare environment for a SQL VM migration - SQL Server migration in Azure Arc](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Prepare your SQL Server instance enabled by Azure Arc for migration to SQL Server on Azure VMs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes the permissions that you need to migrate your SQL Server databases to SQL Server on Azure VMs through the Azure portal.

On the source SQL Server instance, you need the following permissions:

- If you enable [least privilege](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/configure-least-privilege), necessary permissions such as **sysadmin** are [granted](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/configure-windows-accounts-agent#database-migration) as needed during the database migration process.
- If you can't use least privilege, you need **sysadmin** permissions on the source SQL Server instance.

You need the [Virtual Machine Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#virtual-machine-contributor) role on the target Azure VM to perform the migration.
