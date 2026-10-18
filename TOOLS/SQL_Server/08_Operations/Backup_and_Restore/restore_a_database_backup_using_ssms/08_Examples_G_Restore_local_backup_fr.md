---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_a_database_backup_using_ssms/08_Examples_G_Restore_local_backup_fr"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Restore a Database Backup Using SSMS - Examples - G. Restore local backup from S3-compatible object storage (S3 URL)

[← Examples - F. Restore local backup to Microsoft Azure storage (URL)](<07_Examples_F_Restore_local_backup_to.md>) · [Related content →](<09_Related_content.md>) · section 8/9 of [Restore a Database Backup Using SSMS](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - This article explains how to restore a full SQL Server database backup using SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The example below performs a restore of `Sales` from a backup located in S3-compatible object storage.  
The S3 URL has the format `s3://<endpoint>:<port>/<bucket>/` and the backup file is named `Sales.bak`.  The Secret Key ID and Access Key ID have been obtained from the S3 provider. The `Sales` database doesn't currently exist on the server.

1. In **Object Explorer**, connect to an instance of the SQL Server Database Engine and then expand that instance.
1. Right-click **Databases** and select **Restore Database...**.
1. On the **General** page, select **Device** under the **Source** section.
1. Select the browse (**...**) button to open the **Select backup devices** dialog box.
1. Select **S3 URL** from the **Backup media type:** dropdown list.
1. Select **Add** to open the **Select S3 backup file location** dialog box.
1. Enter the S3 URL backup file location, and the Secret Key and Access Key.
1. Select **OK**.
1. Select **OK** to return to the **General** page.
1. Select **OK**.
