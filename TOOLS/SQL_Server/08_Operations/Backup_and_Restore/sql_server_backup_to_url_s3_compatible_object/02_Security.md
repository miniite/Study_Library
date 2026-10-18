---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url_s3_compatible_object/02_Security"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server back up to URL for S3-compatible object storage - Security

[← Overview + Part numbers and file size limitations](<01_Overview_Part_numbers_and_file_siz.md>) · [Supported features →](<03_Supported_features.md>) · section 2/5 of [SQL Server back up to URL for S3-compatible object storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about the concepts, requirements, and components necessary for SQL Server to use the S3-compatible object storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Backup permissions

To connect SQL Server to S3-compatible object storage, two sets of permissions need to be established, one on SQL Server and also on the storage layer.

On SQL Server the user account that is used to issue BACKUP or RESTORE commands should be in the **db_backupoperator** database role with **Alter any credential** permissions.

On the storage layer:

- In AWS S3, create a custom role and specifically state which S3 API requires access. Back up and restore requires these permissions: **ListBucket** (Browse), **PutObject** (Write - for backup).
- In other S3-compatible storage, the user (`Access Key ID`) must have both **ListBucket** and **WriteOnly** permissions.

### Restore permissions

If the database being restored doesn't exist, the user must have `CREATE DATABASE` permissions to be able to execute RESTORE. If the database exists, RESTORE permissions default to members of the `sysadmin` and `dbcreator` fixed server roles and the owner (`dbo`) of the database.

RESTORE permissions are given to roles in which membership information is always readily available to the server. Because fixed database role membership can be checked only when the database is accessible and undamaged, which isn't always the case when RESTORE is executed, members of the `db_owner` fixed database role don't have RESTORE permissions.

On the storage layer:

- In AWS S3, create a custom role and specifically state which S3 API requires access. Back up and restore requires these permissions: **ListBucket** (Browse), **GetObject** (Read - for restore).
- In other S3-compatible storage, the user (`Access Key ID`) must have both **ListBucket** and **ReadOnly** permissions.
