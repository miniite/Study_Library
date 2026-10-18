---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url_s3_compatible_object/01_Overview_Part_numbers_and_file_siz"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server back up to URL for S3-compatible object storage - Overview + Part numbers and file size limitations

[← overview](<_index.md>) · [Security →](<02_Security.md>) · section 1/5 of [SQL Server back up to URL for S3-compatible object storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about the concepts, requirements, and components necessary for SQL Server to use the S3-compatible object storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Overview

SQL Server 2022 (16.x) introduces object storage integration to the data platform, enabling you to integrate SQL Server with S3-compatible object storage in addition to Azure Storage. To provide this integration, SQL Server supports an S3 connector, which uses the S3 REST API to connect to any provider of S3-compatible object storage. SQL Server 2022 (16.x) extends the existing BACKUP/RESTORE TO/FROM URL syntax by adding support for the new S3 connector using the REST API.

URLs pointing to S3-compatible resources are prefixed with `s3://` to denote that the S3 connector is being used. URLs beginning with `s3://` always assume that the underlying protocol is `https`.

To store data, the S3-compatible object storage provider must split files in multiple blocks called parts, similar to [block blobs](https://learn.microsoft.com/en-us/rest/api/storageservices/understanding-block-blobs--append-blobs--and-page-blobs) in Azure Blob Storage.

Each file can be split up to 10,000 parts, each part size ranges from 5 MB to 20 MB, this range is controlled by the T-SQL BACKUP command through the parameter [MAXTRANSFERSIZE](<../backup_transact_sql/21_Arguments.md#with-options>). The default value of `MAXTRANSFERSIZE` is 10 MB, therefore the default size of each part is 10 MB. While this value specifies the _max_ transfer size, it doesn't guarantee that each sent part is 10 MB. The size of the part is influenced by the adjacency of data. For example, if there's 4 MB of data adjacent to 2 MB of data, then 6 MB is sent after reaching the minimum size part of 5 MB. Alternatively, if there's 12 MB of adjacent dat, data up to the max size (10 MB) is sent, and the remaining 2 MB is sent in the next part. The S3 connector always tries to send the maximum size of data possible, but it never exceeds the `MAXTRANSFERSIZE` value.

The maximum supported size of a single file is the result of *10,000 parts \* `MAXTRANSFERSIZE`*, if it's required to backup a bigger file it must split/striped up to 64 URLs. The final maximum supported size of a file is *10,000 parts \* `MAXTRANSFERSIZE` \* URLs*.

> **Note**
> The use of COMPRESSION is required in order to change `MAXTRANSFERSIZE` values.

## Prerequisites for the S3 endpoint

The S3 endpoint must be configured as follows:

- TLS must be configured. It is assumed that all connections will be securely transmitted over HTTPS not HTTP. The endpoint is validated by a certificate installed on the SQL Server OS Host.
- Credentials created on the S3-compatible object storage with proper permissions to perform the operation. The user and password created on the storage layer are named the `Access Key ID` and `Secret Key ID`. You need both to authenticate against the S3 endpoint.
- At least one bucket has been configured. Buckets can't be created or configured from SQL Server 2022 (16.x).
