---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url/06_Back_up_with_SSMS"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Azure Blob Storage - Back up with SSMS

[← Supported arguments and statements in Azure Blob Storage](<05_Supported_arguments_and_statements.md>) · [Restore with SSMS →](<07_Restore_with_SSMS.md>) · section 6/8 of [SQL Server backup to URL for Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn about the concepts, requirements, and components necessary for SQL Server to use the Azure Blob Storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can back up a database to URL through the Back Up task in SQL Server Management Studio using a SQL Server Credential.

> **Note**
> To create a SQL Server file-snapshot backup, or overwrite an existing media set, you must use Transact-SQL, PowerShell, or C# rather than the Back Up task in SQL Server Management Studio.

The following steps describe the changes made to the Back Up Database task in SQL Server Management Studio to allow for backing up to Azure storage:

1. In **Object Explorer**, connect to an instance of the SQL Server Database Engine and then expand that instance.

1. Expand **Databases**, right-click the desired database, point to **Tasks**, and then select **Back Up...**.

1. On the **General** page in the **Destination** section the **URL** option is available in the **Back up to:** dropdown list. The **URL** option is used to create a backup to Azure storage. Select **Add**, and the **Select Backup Destination** dialog box opens:

   1. **Azure storage container:** The name of the Azure storage container to store the backup files. Select an existing container from the dropdown list or manually enter the container.

   1. **Shared Access Policy:** Enter the Shared Access Signature for a manually entered container. This field isn't available if an existing container was chosen.

   1. **Backup File:** Name of the backup file.

   1. **New Container:** Used to register an existing container that you don't have a Shared Access Signature for. See [Connect to a Microsoft Azure Subscription (Backup TO URL)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/connect-to-a-microsoft-azure-subscription).

> **Note**
> **Add** supports multiple backup files and storage containers for a single media set.

When you select **URL** as the destination, certain options in the **Media Options** page are disabled. The following articles have more information on the Back Up Database dialog:

- [Back Up Database (General Page)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-database-general-page)
- [Back Up Database (Media Options page)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-database-media-options-page)
- [Back Up Database (Backup Options Page)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-database-backup-options-page)
- [Create Credential - Authenticate to Azure Storage](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-credential-authenticate-to-azure-storage)

<a id="MaintenanceWiz"></a>

## Back up with maintenance plan

Similar to the backup task described previously, the Maintenance Plan Wizard in SQL Server Management Studio includes **URL** as one of the destination options, and other supporting objects required to back up to Azure storage like the SQL Credential. It has the same For more information, see the **Define Backup Tasks** section in [Using Maintenance Plan Wizard](https://learn.microsoft.com/en-us/sql/relational-databases/maintenance-plans/use-the-maintenance-plan-wizard#SSMSProcedure).

> **Note**
> To create a striped backup set, a SQL Server file-snapshot backup, or a SQL credential using Shared Access token, you must use Transact-SQL, PowerShell, or C# rather than the Backup task in Maintenance Plan Wizard.

<a id="RestoreSSMS"></a>
