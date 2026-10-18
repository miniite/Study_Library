---
id: "TOOLS/SQL_Server/08_Operations/Security/restore_symmetric_key_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-symmetric-key-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RESTORE SYMMETRIC KEY (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-symmetric-key-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - RESTORE SYMMETRIC KEY (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-symmetric-key-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-symmetric-key-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) and later versions

> **Note**
> SQL Server 2022 (16.x) introduces support for exporting and importing symmetric keys, either to or from Azure Blob storage or file.

Imports the symmetric key.

 ![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql) 

## Syntax  
  
```syntaxsql
RESTORE SYMMETRIC KEY key_name FROM 
  {
    FILE = 'path_to_file'
  | URL = 'Azure Blob storage URL'
  }
      DECRYPTION BY PASSWORD = 'password'
      ENCRYPTION BY PASSWORD = 'password' 
```

## Arguments

 FILE **='***path_to_file***'**  
 Specifies the complete path, including file name, to the file to which the symmetric key will be exported. The path may be a local path or a UNC path to a network location.  
  
 URL **='***Azure Blob storage URL***'**
 Is the URL for your Azure Blob storage, in the format similar to `https://<storage_account_name>.blob.core.windows.net/<storage_container_name>/<backup_file_name>.bak`.

 DECRYPTION BY PASSWORD **='***password***'** 
 Specifies the password that is required to decrypt the symmetric key that is being imported from a file.  
  
 ENCRYPTION BY PASSWORD **='***password***'**  
 Specifies the password that is used to encrypt the symmetric key after it has been loaded into the database. This password is subject to complexity checks. For more information, see [Password Policy](https://learn.microsoft.com/en-us/sql/relational-databases/security/password-policy).  
  
## Prerequisite

In order to restore the symmetric key from an Azure Blob storage, you need to:

1. Have an [Azure storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create) with the symmetric key backup.
1. [Create stored access policy and shared access storage](<../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/02_1_Create_stored_access_policy_and.md#1---create-stored-access-policy-and-shared-access-storage>).
1. [Create a SQL Server credential using a shared access signature](<../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/03_2_Create_a_SQL_Server_credential_u.md#2---create-a-sql-server-credential-using-a-shared-access-signature>).

For more information, see [Tutorial: Use Azure Blob Storage with SQL Server](<../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/_index.md>).

## Permissions

Requires ALTER permission on the symmetric key. If adding encryption by a certificate or asymmetric key, requires VIEW DEFINITION permission on the certificate or asymmetric key. If dropping encryption by a certificate or asymmetric key, requires CONTROL permission on the certificate or asymmetric key.
  
## Examples

In the following example, the symmetric key is restored from a file.

```sql  
RESTORE SYMMETRIC KEY symmetric_key
   FROM FILE = 'c:\temp_backups\keys\symmetric_key' 
   DECRYPTION BY PASSWORD = '3dH85Hhk003#GHkf02597gheij04'   
   ENCRYPTION BY PASSWORD = '259087M#MyjkFkjhywiyedfgGDFD'; 
```

In the following example, the symmetric key is restored from an Azure Blob storage.

```sql
RESTORE SYMMETRIC KEY symmetric_key 
   FROM URL = 'https://mydocsteststorage.blob.core.windows.net/mytestcontainer/symmetric_key.bak'
   DECRYPTION BY PASSWORD = '3dH85Hhk003#GHkf02597gheij04'   
   ENCRYPTION BY PASSWORD = '259087M#MyjkFkjhywiyedfgGDFD'; 
```

## Related content

- [BACKUP SYMMETRIC KEY (Transact-SQL)](<backup_symmetric_key_transact_sql.md>)
