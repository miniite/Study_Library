---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/mssql_database_operations/04_Restore_database"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-database-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database operations - Restore database

[← Backup database](<03_Backup_database.md>) · [Import flat file →](<05_Import_flat_file.md>) · section 4/6 of [Database operations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to manage databases, search objects, back up and restore databases, and import flat files using the MSSQL extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-database-operations](https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-database-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The MSSQL extension provides a guided dialog for restoring SQL Server databases from multiple sources.

### Start a restore

1. In the **Connections** view, expand a SQL Server instance and then expand **Databases**.

1. Right-click a database.

1. Select **Restore Database**.

   ![Screenshot of the Restore Database option in the Object Explorer context menu.](<../../../_media/restore_entry_0928cf.png>)

### Restore from database

Select **Database** as the backup location to restore from an existing backup set on the same SQL Server instance.

1. Select the **Source Database** that contains the backup history.
1. Choose the **Target Database** to restore into.
1. Review the available backup sets and select which ones to restore.

![Screenshot of the Restore dialog with Database option selected.](<../../../_media/restore_dialog_e7af6b.png>)

### Restore from backup file

Select **Backup File** to restore from a `.bak` file accessible to the SQL Server instance.

1. Select an existing file or use **Browse files** to locate a backup file.
1. Specify the **Target Database** name.
1. Review and select backup sets to restore.

![Screenshot of the Restore dialog with Backup File option selected.](<../../../_media/restore_backup_file_cdd994.png>)

### Restore from URL (Azure Blob Storage)

Select **URL** to restore from a backup stored in Azure Blob Storage.

1. Sign in with your **Azure Account** or select **Add account**.
1. Select the **Tenant**, **Subscription**, **Storage Account**, and **Blob Container**.
1. Select the **Blob** containing the backup file.
1. Specify the **Target Database** name.

![Screenshot of the Restore dialog with URL option selected showing Azure configuration fields.](<../../../_media/restore_url_5e04a6.png>)

Select **Restore** to execute the operation, **Script** to generate the equivalent T-SQL script, or **Cancel** to close the dialog.
