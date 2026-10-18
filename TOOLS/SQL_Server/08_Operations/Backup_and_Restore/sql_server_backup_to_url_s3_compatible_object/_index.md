---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url_s3_compatible_object"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server back up to URL for S3-compatible object storage

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the concepts, requirements, and components necessary for SQL Server to use the S3-compatible object storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) and later versions

This article introduces the concepts, requirements, and components necessary to [use S3-compatible object storage as a backup destination](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-and-restore-with-s3-compatible-object-storage). The backup and restore functionality is conceptually similar to working with [SQL Server backup to URL for Azure Blob Storage](<../sql_server_backup_to_url/_index.md>) as a backup device type.

For information on supported platforms, see [providers of S3-compatible object storage](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-and-restore-with-s3-compatible-object-storage#providers-of-s3-compatible-object-storage).

## Sections (read in order)

1. [Overview + Part numbers and file size limitations](<01_Overview_Part_numbers_and_file_siz.md>)
2. [Security](<02_Security.md>)
3. [Supported features](<03_Supported_features.md>)
4. [Limitations](<04_Limitations.md>)
5. [Examples](<05_Examples.md>)
