---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url_s3_compatible_2ecf27"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage-best-practices-and-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server back up to URL for S3-compatible object storage best practices and troubleshooting

**Learn page, split into 4 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage-best-practices-and-troubleshooting)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about best practices and troubleshooting tips for SQL Server backup and restores to S3-compatible object storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage-best-practices-and-troubleshooting](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage-best-practices-and-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) and later versions

This article includes best practices and troubleshooting tips for SQL Server backup and restores to S3-compatible object storage.

For more information about using Azure Blob Storage for SQL Server backup or restore operations, see:

- [Back up and restore SQL Server with S3-compatible object storage](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-and-restore-with-s3-compatible-object-storage)
- [SQL Server back up to URL for S3-compatible object storage](<../sql_server_backup_to_url_s3_compatible_object/_index.md>)

<a id="troubleshooting-and-common-error-causes"></a>

Following are some quick ways to troubleshoot errors when backing up to or restoring from the S3-compatible object storage. To avoid errors due to unsupported options or limitations, see [SQL Backup and Restore with S3-compatible object storage](<../sql_server_backup_to_url_s3_compatible_object/04_Limitations.md#limitations>).

## Sections (read in order)

1. [Ensure a correctly formed URL](<01_Ensure_a_correctly_formed_URL.md>)
2. [Create a server-level credential before running backup/restore](<02_Create_a_server_level_credential_b.md>)
3. [Backup stripe exceeding 100 GB](<03_Backup_stripe_exceeding_100_GB.md>)
4. [SQL Server on Linux support](<04_SQL_Server_on_Linux_support.md>)
