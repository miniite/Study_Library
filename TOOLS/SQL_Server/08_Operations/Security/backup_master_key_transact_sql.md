---
id: "TOOLS/SQL_Server/08_Operations/Security/backup_master_key_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-master-key-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP MASTER KEY (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-master-key-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - BACKUP MASTER KEY (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-master-key-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-master-key-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Exports the database master key.  

> **Important**
> SQL Server 2022 (16.x) introduces backup and restore support for the database master key to and from an Azure Blob storage. The `URL` syntax is only available for SQL Server 2022 (16.x) and later.
  
 ![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)  
  
## Syntax  
  
```syntaxsql
BACKUP MASTER KEY TO 
  {
    FILE = 'path_to_file'
  | URL = 'Azure Blob storage URL'
  }   
    ENCRYPTION BY PASSWORD = 'password'  
```  

## Arguments

 FILE **='***path_to_file***'**  
 Specifies the complete path, including file name, to the file to which the master key will be exported. The path may be a local path or a UNC path to a network location.  

 URL **='***Azure Blob storage URL***'**   
 **Applies to:** SQL Server 2022 (16.x) and later   
 Is the URL for your Azure Blob storage, in the format similar to `https://<storage_account_name>.blob.core.windows.net/<storage_container_name>/<backup_file_name>.bak`.
  
 ENCRYPTION BY PASSWORD **='***password***'**  
 Is the password used to encrypt the master key in the file. This password is subject to complexity checks. For more information, see [Password Policy](https://learn.microsoft.com/en-us/sql/relational-databases/security/password-policy).  
  
## Remarks

 The master key must be open and, therefore, decrypted before it's backed up. If it's encrypted with the service master key, the master key doesn't have to be explicitly opened. But if the master key is encrypted only with a password, it must be explicitly opened.  
  
 Back up the master key as soon as it's created, and store the backup in a secure, off-site location.  

## Authenticate to Azure Blob storage

**Applies to:** SQL Server 2022 (16.x) and later.

To back up the database master key to an Azure Blob storage, the following prerequisites apply:

1. Have an [Azure storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create).
1. [Create stored access policy and shared access storage](<../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/02_1_Create_stored_access_policy_and.md#1---create-stored-access-policy-and-shared-access-storage>).
1. [Create a SQL Server credential using a shared access signature](<../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/03_2_Create_a_SQL_Server_credential_u.md#2---create-a-sql-server-credential-using-a-shared-access-signature>).

   For more information, see [Tutorial: Use Azure Blob Storage with SQL Server](<../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/_index.md>).

## Permissions

Requires CONTROL permission on the database.  
  
## Examples

The following example creates a backup of the `AdventureWorks2025` master key to a file. Because this master key isn't encrypted by the service master key, a password must be specified when it's opened.  
  
```sql  
USE AdventureWorks2022;  
OPEN MASTER KEY DECRYPTION BY PASSWORD = 'sfj5300osdVdgwdfkli7';  
BACKUP MASTER KEY TO FILE = 'c:\temp\AdventureWorks2022_master_key'   
    ENCRYPTION BY PASSWORD = 'sd092735kjn$&adsg';  
GO   
```  

The following example creates a backup of the `AdventureWorks2025` master key to an Azure Blob storage. Because this master key isn't encrypted by the service master key, a password must be specified when it's opened.  
  
```sql  
USE AdventureWorks2022;  
OPEN MASTER KEY DECRYPTION BY PASSWORD = 'sfj5300osdVdgwdfkli7';  
BACKUP MASTER KEY TO URL = 'https://mydocsteststorage.blob.core.windows.net/mytestcontainer/AdventureWorks2022_master_key.bak'  
    ENCRYPTION BY PASSWORD = 'sd092735kjn$&adsg';  
GO   
```  

## Related content

- [CREATE MASTER KEY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-master-key-transact-sql)
- [OPEN MASTER KEY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/open-master-key-transact-sql)
- [CLOSE MASTER KEY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/close-master-key-transact-sql)
- [RESTORE MASTER KEY (Transact-SQL)](<restore_master_key_transact_sql.md>)
- [ALTER MASTER KEY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-master-key-transact-sql)
- [DROP MASTER KEY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-master-key-transact-sql)
- [Encryption hierarchy](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/encryption-hierarchy)
- [BACKUP SYMMETRIC KEY (Transact-SQL)](<backup_symmetric_key_transact_sql.md>)
