---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/tutorial_sql_server_backup_and_restore_to_azu/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: SQL backup and restore to Azure Blob Storage - Prerequisites

[← overview](<_index.md>) · [Create Azure Blob Storage container →](<02_Create_Azure_Blob_Storage_containe.md>) · section 1/7 of [Quickstart: SQL backup and restore to Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Quickstart: learn how to write backups to and restore from the Azure Blob Storage. Create an Azure Blob Storage container, write a backup, and then restore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete this quickstart, you must be familiar with SQL Server backup and restore concepts and T-SQL syntax.  You need an Azure storage account, SQL Server Management Studio (SSMS), and access to either a server that's running SQL Server or Azure SQL Managed Instance. Additionally, the account used to issue the BACKUP and RESTORE commands should be in the **db_backupoperator** database role with **alter any credential** permissions. 

- Get a free [Azure Account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- Create an [Azure storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-quickstart-create-account?tabs=portal).
- Install [SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/install/install).
- Install [SQL Server 2017 Developer Edition](https://www.microsoft.com/sql-server/sql-server-downloads) or deploy [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-managed-instance-get-started) with connectivity established through an [Azure SQL virtual machine](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-managed-instance-configure-vm) or [point-to-site](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-managed-instance-configure-p2s).
- Assign the user account to the role of [db_backupoperator](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/database-level-roles) and grant [alter any credential](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-credential-transact-sql) permissions.
