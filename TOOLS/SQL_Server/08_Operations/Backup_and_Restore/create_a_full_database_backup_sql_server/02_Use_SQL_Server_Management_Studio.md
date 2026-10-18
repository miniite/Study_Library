---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/create_a_full_database_backup_sql_server/02_Use_SQL_Server_Management_Studio"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-full-database-backup-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a full database backup - Use SQL Server Management Studio

[← Recommendations](<01_Recommendations.md>) · [Use Transact-SQL →](<03_Use_Transact_SQL.md>) · section 2/6 of [Create a full database backup](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to create a full database backup in SQL Server by using SQL Server Management Studio, Transact-SQL, or PowerShell.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-full-database-backup-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-full-database-backup-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In Object Explorer, connect to the Database Engine, and then expand the server tree.

1. Expand **Databases**, and then select a user database. Or, expand **System Databases** and select a system database.

1. Right-click the database you want to back up, point to **Tasks**, and then select **Back Up...**.

1. In the **Back Up Database** dialog box, the database you selected appears in the dropdown list. You can change the database to any other database on the server.

1. In the **Backup type** list, select a backup type. The default is **Full**.

   > **Important**
   > You must perform at least one full database backup before you can perform a differential or transaction log backup.

1. Under **Backup component**, select **Database**.

1. In the **Destination** section, review the default location for the backup file (in the ../mssql/data folder).

   Use the **Back up to** list to select a different device. Select **Add** to add backup objects or destinations. You can stripe the backup set across multiple files to increase backup speed.

   To remove a backup destination, select it and select **Remove**. To view the contents of an existing backup destination, select it and select **Contents**.

1. Optionally, review the other settings on the **Media Options** and **Backup Options** pages.

   For more information about backup options, see [Back Up Database (General Page)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-database-general-page), [Back Up Database (Media Options page)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-database-media-options-page), and [Back Up Database (Backup Options Page)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-database-backup-options-page).

1. Select **OK** to start the backup.

1. When the backup completes successfully, select **OK** to close the dialog.

### Remarks

- When you specify a backup task in SQL Server Management Studio, you can generate the corresponding Transact-SQL [BACKUP](<../backup_transact_sql/_index.md>) script by selecting the **Script** button and then selecting a script destination.

- After you create a full database backup, you can create a [differential database backup](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-differential-database-backup-sql-server) or a [transaction log backup](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-a-transaction-log-sql-server).

- Optionally, select the **Copy-only backup** check box to create a copy-only backup. A *copy-only backup* is a SQL Server backup that's independent of the sequence of conventional SQL Server backups. For more information, see [Copy-only backups](<../copy_only_backups_sql_server.md>). Copy-only backups aren't available for the **Differential** backup type.

- The **Overwrite media** option is disabled on the **Media Options** page when you back up to a URL.

### Examples

For the following examples, create a test database by using the following Transact-SQL code:

```sql
USE master;
GO

CREATE DATABASE [SQLTestDB];
GO

USE [SQLTestDB];
GO

CREATE TABLE SQLTest
(
    ID INT NOT NULL PRIMARY KEY,
    c1 VARCHAR (100) NOT NULL,
    dt1 DATETIME DEFAULT getdate() NOT NULL
);
GO

USE [SQLTestDB];
GO

INSERT INTO SQLTest (ID, c1) VALUES (1, 'test1');
INSERT INTO SQLTest (ID, c1) VALUES (2, 'test2');
INSERT INTO SQLTest (ID, c1) VALUES (3, 'test3');
INSERT INTO SQLTest (ID, c1) VALUES (4, 'test4');
INSERT INTO SQLTest (ID, c1) VALUES (5, 'test5');
GO

SELECT *
FROM SQLTest;
GO
```

#### A. Full backup to disk to the default location

This example backs up the `SQLTestDB` database to disk at the default backup location.

1. In Object Explorer, connect to the Database Engine, and then expand the server tree.

1. Expand **Databases**, right-click `SQLTestDB`, point to **Tasks**, and then select **Back Up...**.

1. Select **OK**.

1. When the backup completes successfully, select **OK** to close the dialog.

![Screenshot that shows the steps for creating a backup.](<../../../_media/backup_db_ssms_49c17c.png>)

#### B. Full backup to disk to a nondefault location

This example backs up the `SQLTestDB` database to disk at a location you choose.

1. In Object Explorer, connect to the Database Engine, and then expand the server tree.

1. Expand **Databases**, right-click `SQLTestDB`, point to **Tasks**, and then select **Back Up...**.

1. On the **General** page, in the **Destination** section, select **Disk** in the **Back up to** list.

1. Select **Remove** until all existing backup files are removed.

1. Select **Add**. The **Select Backup Destination** dialog box opens.

1. Enter a valid path and file name in the **File name** box. Use **.bak** as the extension to simplify file classification.

1. Select **OK**, and then select **OK** again to start the backup.

1. When the backup completes successfully, select **OK** to close the dialog.

![Screenshot that shows how to add or remove a backup location.](<../../../_media/change_db_location_859054.png>)

#### C. Create an encrypted backup

This example backs up the `SQLTestDB` database with encryption to the default backup location.

1. In Object Explorer, connect to the Database Engine, and then expand the server tree.

1. Expand **Databases**, expand **System Databases**, right-click `master`, and then select **New Query** to open a query window with a connection to your `SQLTestDB` database.

1. Run the following commands to create a [database master key](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/create-a-database-master-key) and a [certificate](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-certificate-transact-sql) in the `master` database.

   ```sql
   -- Create the master key.
   CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>';

   -- If the master key already exists, open it in the same session that you create the certificate. (See next step.)
   OPEN MASTER KEY DECRYPTION BY PASSWORD = '<password>';

   -- Create the certificate encrypted by the master key.
   CREATE CERTIFICATE MyCertificate
   WITH SUBJECT = 'Backup Cert', EXPIRY_DATE = '20201031';
   ```

1. In **Object Explorer**, in the **Databases** node, right-click `SQLTestDB`, point to **Tasks**, and then select **Back Up...**.

1. On the **Media Options** page, in the **Overwrite media** section, select **Back up to a new media set, and erase all existing backup sets**.

1. On the **Backup Options** page, in the **Encryption** section, select **Encrypt backup**.

1. In the **Algorithm** list, select **AES 256**.

1. In the **Certificate or Asymmetric key** list, select `MyCertificate`.

1. Select **OK**.

![Screenshot that shows the steps for creating an encrypted backup.](<../../../_media/encrypted_backup_208463.png>)

#### D. Back up to Azure Blob Storage

This example creates a full database backup of `SQLTestDB` to Azure Blob Storage. The example assumes you already have a storage account with a blob container. The example creates a shared access signature, and fails if the container has an existing shared access signature.

If you don't have a Blob Storage container in a storage account, create one before you continue. See [Create a general purpose storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-quickstart-create-account?tabs=azure-portal) and [Create a container](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal#create-a-container).

1. In Object Explorer, connect to the Database Engine, and then expand the server tree.

1. Expand **Databases**, right-click `SQLTestDB`, point to **Tasks**, and then select **Back Up...**.

1. On the **General** page, in the **Destination** section, select **URL** in the **Back up to** list.

1. Select **Add**. The **Select Backup Destination** dialog box opens.

1. If you previously registered the Azure storage container you want to use with SSMS, select it. Otherwise, select **New container** to register a new container.

1. In the **Connect to a Microsoft Subscription** dialog box, sign in to your account.

1. In the **Select Storage Account** box, select your storage account.

1. In the **Select Blob Container** box, select your blob container.

1. In the **Shared Access Policy Expiration** calendar box, select an expiration date for the shared access policy that this example creates.

1. Select **Create Credential** to generate a shared access signature and credential in SSMS.

1. Select **OK** to close the **Connect to a Microsoft Subscription** dialog box.

1. In the **Backup File** box, change the name of the backup file if you want to.

1. Select **OK** to close the **Select a backup destination** dialog box.

1. Select **OK** to start the backup.

1. When the backup completes successfully, select **OK** to close the dialog.

> **Note**
> Backing up to Blob Storage by using managed identities isn't currently supported.

<a id="TsqlProcedure"></a>
