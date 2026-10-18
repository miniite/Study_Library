---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_statements_transact_sql/10_Security"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RESTORE Statements (Transact-SQL) - Security

[← Revert a database to a database snapshot](<09_Revert_a_database_to_a_database_sn.md>) · [Examples →](<11_Examples.md>) · section 10/16 of [RESTORE Statements (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/16)** - RESTORE Statements restore SQL database backups taken using the BACKUP command.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A backup operation may optionally specify passwords for a media set, a backup set, or both. When a password has been defined on a media set or backup set, you must specify the correct password or passwords in the RESTORE statement. These passwords prevent unauthorized restore operations and unauthorized appends of backup sets to media using SQL Server tools. However, password-protected media can be overwritten by the BACKUP statement's FORMAT option.

> **Important**
> The protection provided by this password is weak. It is intended to prevent an incorrect restore using SQL Server tools by authorized or unauthorized users. It does not prevent the reading of the backup data by other means or the replacement of the password. This feature will be removed in a future version of SQL Server. Avoid using this feature in new development work, and plan to modify applications that currently use this feature. The best practice for protecting backups is to store backup tapes in a secure location or back up to disk files that are protected by adequate access control lists (ACLs). The ACLs should be set on the directory root under which backups are created.

- For information specific to SQL Server backup and restore with the Microsoft Azure Blob Storage, see [SQL Server Backup and Restore with Microsoft Azure Blob Storage](<../sql_server_backup_and_restore_with_microsoft.md>).

 - Backup and restore to S3-compatible object storage was introduced in SQL Server 2022 (16.x). For more information about restoring from S3-compatible object storage, see [SQL Server backup and restore with S3-compatible object storage](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-and-restore-with-s3-compatible-object-storage). Also review the option for [SQL Server backup to URL for S3-compatible object storage](<../sql_server_backup_to_url_s3_compatible_object/_index.md>). 

### Permissions

If the database being restored does not exist, the user must have `CREATE DATABASE` permissions to be able to execute RESTORE. If the database exists, RESTORE permissions default to members of the `sysadmin` and `dbcreator` fixed server roles and the owner (`dbo`) of the database (for the `FROM DATABASE_SNAPSHOT` option, the database always exists).

RESTORE permissions are given to roles in which membership information is always readily available to the server. Because fixed database role membership can be checked only when the database is accessible and undamaged, which is not always the case when RESTORE is executed, members of the `db_owner` fixed database role do not have RESTORE permissions.
