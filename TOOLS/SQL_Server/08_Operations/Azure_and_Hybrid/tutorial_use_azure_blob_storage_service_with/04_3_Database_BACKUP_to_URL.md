---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/04_3_Database_BACKUP_to_URL"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Use Azure Blob Storage with SQL Server - 3 - Database BACKUP to URL

[← 2 - Create a SQL Server credential using a shared access signature](<03_2_Create_a_SQL_Server_credential_u.md>) · [4 - Restore database to virtual machine from URL →](<05_4_Restore_database_to_virtual_mach.md>) · section 4/11 of [Tutorial: Use Azure Blob Storage with SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Tutorial: Use Azure Blob Storage with SQL Server
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you back up the `AdventureWorks2025` database in your SQL Server instance to the container that you created in [Section 1](#1---create-stored-access-policy-and-shared-access-storage).

To back up a database to blob storage, follow these steps:

1. Launch SSMS.

1. Open a new query window and connect to the SQL Server instance in your Azure virtual machine.

1. Copy and paste the following Transact-SQL script into the query window. Modify the URL appropriately for your storage account name and the container that you specified in section 1 and then execute this script.

   ```sql
   -- To permit log backups, before the full database backup, modify the database to use the full recovery model.
   USE master;
   ALTER DATABASE AdventureWorks2022
       SET RECOVERY FULL;

   -- Back up the full AdventureWorks2022 database to the container that you created in section 1
   BACKUP DATABASE AdventureWorks2022
       TO URL = 'https://<storage-account>.blob.core.windows.net/<container-name>/AdventureWorks2022_onprem.bak';
   ```

1. Open Object Explorer and connect to Azure storage using your storage account and account key.
   1. Expand **Containers**, expand the container that you created in section 1 and verify that the backup from step 3 earlier appears in this container.

   ![Screenshot of the multistep process to connect to Azure Storage account.](<../../../_media/connect_to_azure_storage_78084a.png>)
