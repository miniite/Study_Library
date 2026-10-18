---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url/04_Limitations_of_backup_restore_to_A"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Azure Blob Storage - Limitations of backup/restore to Azure Blob Storage

[← Security for Azure Blob Storage](<03_Security_for_Azure_Blob_Storage.md>) · [Supported arguments and statements in Azure Blob Storage →](<05_Supported_arguments_and_statements.md>) · section 4/8 of [SQL Server backup to URL for Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn about the concepts, requirements, and components necessary for SQL Server to use the Azure Blob Storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- SQL Server limits the maximum backup size supported using a page blob to 1 TB. The maximum backup size supported using block blobs is limited to approximately 195.3 GB (50,000 blocks * 4 MB `MAXTRANSFERSIZE`). Block blobs support striping to support substantially larger backup sizes - the limit is a maximum of 64 URLs, which results in the following formula: `64 stripes * 50,000 blocks * 4MB maxtransfersize = 12.8 TB`.

  > **Important**
  > Although the maximum backup size supported by a single block blob is approximately 195.3 GB, it's possible for SQL Server to write in smaller block sizes, which can lead SQL Server to reach the 50,000 block limit before the entire backup is transferred. Stripe backups (even if they're smaller than 200 GB) to avoid the block limit, especially when if you use differential or uncompressed backups.

- Transaction log backups ignore the user-specified `MAXTRANSFERSIZE` when backing up to multiple backup files. Instead, 64KB is used if more than one file is specified, regardless of the `MAXTRANSFERSIZE` value in the backup command. Therefore, the maximum size of a transaction log backup to URL is approximately 195.3GB (50,000 blocks * 4 MB `MAXTRANSFERSIZE` * 1 file OR 50,000 blocks * 64 KB * 64 files). Compression can allow for a larger transaction log to be backed up, but compression ratios will vary.
  
- You can issue backup or restore statements by using Transact-SQL, SMO, PowerShell cmdlets, or the SQL Server Management Studio Backup or Restore wizard.

- When backing up to an Azure Storage account, SQL Server only supports authentication with Shared Access Signature (SAS) tokens or storage account keys. All other authentication methods, including authentication with Microsoft Entra ID ([formerly Azure Active Directory](https://learn.microsoft.com/en-us/entra/fundamentals/new-name)), aren't supported.

- Creating a logical device name isn't supported. So adding URL as a backup device using `sp_dumpdevice` or through SQL Server Management Studio isn't supported.

- Appending to existing backup blobs isn't supported. Backups to an existing blob can only be overwritten by using the `WITH FORMAT` option. However, when using file-snapshot backups (using the `WITH FILE_SNAPSHOT` argument), the `WITH FORMAT` argument isn't permitted to avoid leaving orphaned file-snapshots that were created with the original file-snapshot backup.

- Backup to multiple blobs in a single backup operation is only supported using block blobs and using a Shared Access Signature (SAS) token rather than the storage account key for the SQL Credential.

- Specifying `BLOCKSIZE` isn't supported for page blobs.
- Specifying `MAXTRANSFERSIZE` isn't supported page blobs.
- Specifying backupset options - `RETAINDAYS` and `EXPIREDATE` aren't supported.

- SQL Server has a maximum limit of 259 characters for a backup device name. The `BACKUP TO URL` consumes 36 characters for the required elements used to specify the URL `https://.blob.core.windows.net//.bak`, leaving 223 characters for account, container, and blob names put together.

- SQL Server 2019 (15.x) and earlier versions have a limit of 256 characters for Shared Access Signature (SAS) tokens, which limits the type of tokens that can be used (for example, User Delegation Key tokens aren't supported).

- If your server accesses Azure via a proxy server, you must use trace flag 1819 and then set the WinHTTP proxy configuration via one of the following methods:
  - The [proxycfg.exe](https://learn.microsoft.com/en-us/windows/win32/winhttp/proxycfg-exe--a-proxy-configuration-tool) utility on Windows XP or Windows Server 2003 and earlier.
  - The [netsh.exe](https://learn.microsoft.com/en-us/windows/win32/winsock/netsh-exe) utility on Windows Vista and Windows Server 2008 or later.

- [Immutable storage for Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-immutable-storage) isn't supported prior to SQL Server 2025. Set the **Immutable Storage** policy to false.
- For support in SQL Server 2025 and later versions, see [Azure immutable storage support](#azure-immutable-storage-support).
   - Azure storage provides two types of immutability, container level and version level. Currently, only container level immutable storage is supported.
- Backup to URL isn't supported to [premium storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-block-blob-premium).
