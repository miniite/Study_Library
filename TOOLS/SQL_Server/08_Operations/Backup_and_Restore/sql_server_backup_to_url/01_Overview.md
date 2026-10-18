---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url/01_Overview"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Azure Blob Storage - Overview

[← overview](<_index.md>) · [Azure immutable storage support →](<02_Azure_immutable_storage_support.md>) · section 1/8 of [SQL Server backup to URL for Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn about the concepts, requirements, and components necessary for SQL Server to use the Azure Blob Storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server 2012 Service Pack 1 CU2 and SQL Server 2014 introduced the ability to back up to a URL pointed at Azure Blob Storage, using familiar T-SQL syntax to write backups securely to Azure storage. SQL Server 2016 (13.x) introduced [File-Snapshot Backups for Database Files in Azure](<../file_snapshot_backups_for_database_files_in_a/_index.md>) and security via shared-access signature (SAS) keys, a secure and simple way to authenticate certificates to Azure Storage security policy.

It's important to understand the components and the interaction between them to perform a backup to or restore from Azure Blob Storage.

Creating an Azure Storage account within your Azure subscription is the first step in this process. This storage account is an administrative account that has full administrative permissions on all containers and objects created with the storage account. SQL Server can either use the Azure storage account name and its access key value to authenticate and write and read blobs to Azure Blob Storage, or use a Shared Access Signature token generated on specific containers granting it read and write rights. For more information on Azure Storage Accounts, see [About Azure Storage Accounts](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create) and for more information about Shared Access Signatures, see [Shared Access Signatures, Part 1: Understanding the SAS Model](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview). The SQL Server Credential stores this authentication information and is used during the backup or restore operations.

### Azure Storage and S3-compatible storage

SQL Server 2022 (16.x) introduces the ability to write backups to S3-compatible object storage, with backup and restore functionality conceptually similar to working with Backup to URL using Azure Blob Storage as a backup device type. SQL Server 2022 (16.x) extends the `BACKUP`/`RESTORE TO`/`FROM URL` syntax by adding support for a new S3 connector using the REST API.

This article contains information on using Backup to URL for Azure Blob Storage. To learn more about using Backup to URL for S3-compatible storage, see [SQL Server back up to URL for S3-compatible object storage](<../sql_server_backup_to_url_s3_compatible_object/_index.md>).

<a id="blockbloborpageblob"></a>

### Backup to Azure Storage block blob vs. page blob

There are two types of blobs that can be stored in Azure Blob Storage: block and page blobs. For SQL Server 2016 and later, block blob is preferred.

If the storage key is used in the credential, page blob is used; if the Shared Access Signature is used, block blob is used.

Backup to block blob is only available in SQL Server 2016 or later version for backup to Azure Blob Storage. Backup to block blob instead of page blob if you're running SQL Server 2016 or later.

The main reasons are:

- Shared Access Signature is a safer way to authorize blob access compared to storage key.
- You can back up to multiple block blobs to get better backup and restore performance, and support larger database backup.
- [Block blob](https://azure.microsoft.com/pricing/details/storage/blobs/) is cheaper than [page blob](https://azure.microsoft.com/pricing/details/storage/page-blobs/).
- Customers that need to back up to page blobs via a proxy server need to use `backuptourl.exe`.

Taking a backup of a large database to Azure Blob Storage is subject to the limitations listed in [Azure SQL Managed Instance T-SQL differences, limitations, and known issues](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-managed-instance-transact-sql-information#backup).

If the database is too large, either:

- Use backup compression
  or
- Back up to multiple block blobs

#### Support on Linux, containers, and SQL Managed Instance enabled by Azure Arc

If the SQL Server instance is hosted on Linux, including:

- Stand-alone operating system
- Containers
- SQL Managed Instance enabled by Azure Arc
- Any other Linux-based environment

The only supported backup to URL for Azure Blob Storage is to block blobs, using the Shared Access Signature.

<a id="Blob"></a>

### Azure Blob Storage

**Storage Account:** The storage account is the starting point for all storage services. To access Azure Blob Storage, first create an Azure storage account. For more information, see [Create a Storage Account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create)

**Container:** A container provides a grouping of a set of blobs, and can store an unlimited number of blobs. To write a SQL Server backup to Azure Blob Storage, you must have at least the root container created. You can generate a Shared Access Signature token on a container and grant access to objects on a specific container only.

**Blob:** A file of any type and size. There are two types of blobs that can be stored in Azure Blob Storage: block and page blobs. SQL Server backup can use either blob type depending upon the Transact-SQL syntax used. Blobs are addressable using the following URL format: https://\<storage account>.blob.core.windows.net/\<container>/\<blob>. For more information about Azure Blob Storage, see [Introduction to Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction). For more information about page and block blobs, see [Understanding Block and Page Blobs](https://learn.microsoft.com/en-us/rest/api/storageservices/Understanding-Block-Blobs--Append-Blobs--and-Page-Blobs).

![Diagram of Azure Blob Storage accounts, containers, and blobs.](<../../../_media/backup_to_cloud_blob_architecture_cfbf62.png>)

**Azure Snapshot:** A snapshot of an Azure blob taken at a point in time. For more information, see [Creating a Snapshot of a Blob](https://learn.microsoft.com/en-us/rest/api/storageservices/Creating-a-Snapshot-of-a-Blob). SQL Server backup now supports Azure snapshot backups of database files stored in Azure Blob Storage. For more information, see [File-Snapshot Backups for Database Files in Azure](<../file_snapshot_backups_for_database_files_in_a/_index.md>).

<a id="sqlserver"></a>

### SQL Server components

**URL:** A URL specifies a Uniform Resource Identifier (URI) to a unique backup file. The URL is used to provide the location and name of the SQL Server backup file. The URL must point to an actual blob, not just a container. If the blob doesn't exist, it's created. If an existing blob is specified, `BACKUP` fails, unless the `WITH FORMAT` option is specified to overwrite the existing backup file in the blob.

Here's a sample URL value: `https://ACCOUNTNAME.blob.core.windows.net/<CONTAINER>/FILENAME.bak`.

> **Note**
> Backup to URL using HTTP **isn't** supported.

**Credential:** A SQL Server credential is an object that is used to store authentication information required to connect to a resource outside of SQL Server. Here, SQL Server backup and restore processes use credential to authenticate to Azure Blob Storage and its container and blob objects. The Credential stores either the name of the storage account and the storage account **access key** values, or container URL and its Shared Access Signature token. Once the credential is created, the syntax of the `BACKUP`/`RESTORE` statements determines the type of blob and the credential required.

For an example about how to create a Shared Access Signature, see [Create a Shared Access Signature](#create-a-shared-access-signature) examples later in this article and to create a SQL Server Credential, see [Create a credential](#create-a-credential) examples later in this article.

For more information about credentials, see [Credentials (Database Engine)](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/credentials-database-engine).

For information on other examples where credentials are used, see [Create a SQL Server Agent Proxy](https://learn.microsoft.com/en-us/ssms/agent/create-a-sql-server-agent-proxy).

<a id="security"></a>
