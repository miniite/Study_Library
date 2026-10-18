---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_mi_prepare_log_replay_service"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for LRS migration - SQL Server migration in Azure Arc

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service)

<!-- explainer:start -->
> **From Microsoft Learn** - Prepare your SQL Server instance enabled by Azure Arc for migration to Azure SQL Managed Instance by using the Log Replay Service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article helps you prepare your environment for a [Log Replay Service (LRS) migration](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance#integrated-migration-methods) of your SQL Server instance enabled by Azure Arc to [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview) in the Azure portal.

With LRS, you can migrate your SQL Server databases to Azure SQL Managed Instance by using backup and restore through log shipping (online migration):

![Diagram showing Log Replay Service migration.](<../../../_media/lrs_migration_method_01c2fd.png>)

> **Note**
> You can provide feedback about your migration experience [directly to the product group](https://aka.ms/arc-migrations-feedback).

## Sections (read in order)

1. [Prerequisites + Supported SQL Server versions](<01_Prerequisites_Supported_SQL_Server.md>)
2. [Permissions](<02_Permissions.md>)
3. [Create a storage account](<03_Create_a_storage_account.md>)
4. [Grant permissions to Azure Blob Storage](<04_Grant_permissions_to_Azure_Blob_St.md>)
5. [Upload backups to your Blob Storage account](<05_Upload_backups_to_your_Blob_Storag.md>)
6. [Limitations](<06_Limitations.md>)
