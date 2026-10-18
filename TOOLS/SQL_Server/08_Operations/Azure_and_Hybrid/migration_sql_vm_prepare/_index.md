---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_vm_prepare"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for a SQL VM migration - SQL Server migration in Azure Arc

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare)

<!-- explainer:start -->
> **From Microsoft Learn** - Prepare your SQL Server instance enabled by Azure Arc for migration to SQL Server on Azure VMs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-vm-prepare); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article helps you prepare your environment for a [SQL Server VM migration](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-sql-server-on-azure-vms) of your SQL Server instance enabled by Azure Arc to [SQL Server on Azure VMs](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/sql-server-on-azure-vm-iaas-what-is-overview) in the Azure portal.

> **Note**
> - Migrating to SQL Server on Azure VMs through the Azure portal is currently in [preview](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/release-notes#preview).
> - You can provide feedback about your migration experience [directly to the product group](https://aka.ms/arc-migrations-feedback).

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Supported SQL Server versions](<02_Supported_SQL_Server_versions.md>)
3. [Permissions](<03_Permissions.md>)
4. [Create a storage account](<04_Create_a_storage_account.md>)
5. [Grant permissions to Azure Blob Storage](<05_Grant_permissions_to_Azure_Blob_St.md>)
6. [Upload backups to your Blob Storage account](<06_Upload_backups_to_your_Blob_Storag.md>)
7. [Validate your SQL Server VM storage access](<07_Validate_your_SQL_Server_VM_storag.md>)
8. [Limitations](<08_Limitations.md>)
