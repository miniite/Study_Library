---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Use Azure Blob Storage with SQL Server

**Learn page, split into 11 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - Tutorial: Use Azure Blob Storage with SQL Server
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions

This tutorial helps you understand how to use the Azure Blob Storage for data files and backups in SQL Server 2016 (13.x) and later versions.

Support for Azure Blob Storage in SQL Server was introduced in SQL Server 2012 (11.x) Service Pack 1 CU2, and enhanced in later versions. For an overview of the functionality and benefits of using this feature, see [SQL Server data files in Microsoft Azure](<../sql_server_data_files_in_microsoft_azure/_index.md>).

This tutorial shows you how to work with SQL Server data files in Azure Blob Storage in multiple sections. Each section is focused on a specific task, and you should complete the sections in sequence. First, you learn how to create a new container in Blob Storage with a stored access policy and a shared access signature. Then, you learn how to create a SQL Server credential to integrate SQL Server with Azure Blob Storage. Next, you back up a database to Blob Storage and restore it to an Azure virtual machine. You then use SQL Server file-snapshot transaction log backup to restore to a point in time and to a new database. Finally, the tutorial demonstrates the use of metadata system stored procedures and functions to help you understand and work with file-snapshot backups.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [1 - Create stored access policy and shared access storage](<02_1_Create_stored_access_policy_and.md>)
3. [2 - Create a SQL Server credential using a shared access signature](<03_2_Create_a_SQL_Server_credential_u.md>)
4. [3 - Database BACKUP to URL](<04_3_Database_BACKUP_to_URL.md>)
5. [4 - Restore database to virtual machine from URL](<05_4_Restore_database_to_virtual_mach.md>)
6. [5 - Backup database using file-snapshot backup](<06_5_Backup_database_using_file_snaps.md>)
7. [6 - Generate activity and backup log using file-snapshot backup](<07_6_Generate_activity_and_backup_log.md>)
8. [7 - Restore a database to a point in time](<08_7_Restore_a_database_to_a_point_in.md>)
9. [8 - Restore as new database from log backup](<09_8_Restore_as_new_database_from_log.md>)
10. [9 - Manage backup sets and file-snapshot backups](<10_9_Manage_backup_sets_and_file_snap.md>)
11. [Related content](<11_Related_content.md>)
