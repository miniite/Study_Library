---
id: "TOOLS/SQL_Server/08_Operations/Security/restore_master_key_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-master-key-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RESTORE MASTER KEY (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-master-key-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - RESTORE MASTER KEY (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-master-key-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-master-key-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Imports a database master key from a backup file.  

> **Important**
> SQL Server 2022 (16.x) introduces backup and restore support for the database master key to and from an Azure Blob storage. The `URL` syntax is only available for SQL Server 2022 (16.x) and later.
  
 ![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)  
  
## Syntax  
  
```syntaxsql
RESTORE MASTER KEY FROM 
  {
    FILE = 'path_to_file'
  | URL = 'Azure Blob storage URL'
  }  
    DECRYPTION BY PASSWORD = 'password'  
    ENCRYPTION BY PASSWORD = 'password'  
    [ FORCE ]  
```
  
## Arguments

 FILE ='*path_to_file*'  
 Specifies the complete path, including file name, to the stored database master key. *path_to_file* can be a local path or a UNC path to a network location.  

 URL **='***Azure Blob storage URL***'**   
 **Applies to:** SQL Server 2022 (16.x) and later   
 Is the URL for your Azure Blob storage, in the format similar to `https://<storage_account_name>.blob.core.windows.net/<storage_container_name>/<backup_file_name>.bak`.
  
 DECRYPTION BY PASSWORD ='*password*'  
 Specifies the password that is required to decrypt the database master key that is being imported from a file.  
  
 ENCRYPTION BY PASSWORD ='*password*'  
 Specifies the password that is used to encrypt the database master key after it has been loaded into the database.  
  
 FORCE  
 Specifies that the RESTORE process should continue, even if the current database master key isn't open, or if SQL Server can't decrypt some of the private keys that are encrypted with it.  
  
## Remarks

 When the master key is restored, SQL Server decrypts all the keys that are encrypted with the currently active master key, and then encrypts these keys with the restored master key. This resource-intensive operation should be scheduled during a period of low demand. If the current database master key isn't open or can't be opened, or if any of the keys that are encrypted by it can't be decrypted, the restore operation fails.  
  
 Use the FORCE option only if the master key is irretrievable or if decryption fails. Information that is encrypted only by an irretrievable key will be lost.  
  
 If the master key was encrypted by the service master key, the restored master key will also be encrypted by the service master key.  
  
 If there's no master key in the current database, RESTORE MASTER KEY creates a master key. The new master key won't be automatically encrypted with the service master key.  

 If you're using SQL Server 2022 (16.x) and later, and want to restore the database master key from an Azure Blob storage, the following prerequisites apply:

 1. Have an [Azure storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create).
 1. [Create stored access policy and shared access storage](<../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/02_1_Create_stored_access_policy_and.md#1---create-stored-access-policy-and-shared-access-storage>).
 1. [Create a SQL Server credential using a shared access signature](<../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/03_2_Create_a_SQL_Server_credential_u.md#2---create-a-sql-server-credential-using-a-shared-access-signature>).

    For more information, see [Tutorial: Use Azure Blob Storage with SQL Server](<../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/_index.md>).
  
## Permissions

 Requires CONTROL permission on the database.  
  
## Examples

 The following example restores the database master key of the `AdventureWorks2025` database from a file.  
  
```sql  
USE AdventureWorks2022;  
RESTORE MASTER KEY   
    FROM FILE = 'c:\backups\keys\AdventureWorks2022_master_key'   
    DECRYPTION BY PASSWORD = '3dH85Hhk003#GHkf02597gheij04'   
    ENCRYPTION BY PASSWORD = '259087M#MyjkFkjhywiyedfgGDFD';  
GO  
```  
  
 The following example restores the database master key of the `AdventureWorks2025` database from an Azure Blob storage.  
  
```sql  
USE AdventureWorks2022;  
RESTORE MASTER KEY   
    FROM URL = 'https://mydocsteststorage.blob.core.windows.net/mytestcontainer/AdventureWorks2022_master_key.bak'   
    DECRYPTION BY PASSWORD = '3dH85Hhk003#GHkf02597gheij04'   
    ENCRYPTION BY PASSWORD = '259087M#MyjkFkjhywiyedfgGDFD';  
GO  
```  

## Related content

- [CREATE MASTER KEY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-master-key-transact-sql)
- [ALTER MASTER KEY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-master-key-transact-sql)
- [Encryption hierarchy](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/encryption-hierarchy)
- [RESTORE SYMMETRIC KEY (Transact-SQL)](<restore_symmetric_key_transact_sql.md>)
