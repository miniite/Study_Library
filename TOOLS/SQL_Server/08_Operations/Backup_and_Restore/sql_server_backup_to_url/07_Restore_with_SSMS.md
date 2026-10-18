---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url/07_Restore_with_SSMS"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Azure Blob Storage - Restore with SSMS

[← Back up with SSMS](<06_Back_up_with_SSMS.md>) · [Code examples →](<08_Code_examples.md>) · section 7/8 of [SQL Server backup to URL for Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn about the concepts, requirements, and components necessary for SQL Server to use the Azure Blob Storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Restore Database task includes **URL** as a device to restore from. The following steps describe using the Restore task to restore from Azure Blob Storage:

1. Right-click **Databases** and select **Restore Database...**.

1. On the **General** page, select **Device** under the **Source** section.

1. Select the browse (...) button to open the **Select backup devices** dialog box.

1. Select **URL** from the **Backup media type:** dropdown list. Select **Add** to open the **Select a Backup File Location** dialog box.

   1. **Azure storage container:** The fully qualified name of the Azure storage container that contains the backup files. Select an existing container from the dropdown list or manually enter the fully qualified container name.

   1. **Shared Access Signature:** Used to enter the Shared Access Signature for the designated container.

   1. **Add:** Used to register an existing container that you don't have a Shared Access Signature for. See [Connect to a Microsoft Azure Subscription (Backup TO URL)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/connect-to-a-microsoft-azure-subscription).

   1. **OK:** SQL Server connects to Azure storage using the SQL Credential information you provided and opens the **Locate Backup File in Microsoft Azure** dialog. The backup files residing in the storage container are displayed on this page. Select the file you want to use to restore and select **OK**. This takes you back to the **Select Backup Devices** dialog, and selecting **OK** on this dialog takes you back to the main **Restore** dialog, where you can complete the restore.

      - [Restore database (General page)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-database-general-page)
      - [Restore Database (Files Page)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-database-files-page)
      - [Restore Database (Options Page)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-database-options-page)

<a id="Examples"></a>
