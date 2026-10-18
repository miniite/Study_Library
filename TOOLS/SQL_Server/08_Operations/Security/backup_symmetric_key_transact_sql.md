---
id: "TOOLS/SQL_Server/08_Operations/Security/backup_symmetric_key_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-symmetric-key-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP SYMMETRIC KEY (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-symmetric-key-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - BACKUP SYMMETRIC KEY (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-symmetric-key-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-symmetric-key-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) and later versions

> **Note**
> SQL Server 2022 (16.x) introduces support for exporting and importing symmetric keys, either to or from Azure Blob storage or file.

Exports the symmetric key.

![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Syntax

```syntaxsql
BACKUP SYMMETRIC KEY key_name TO
  {
    FILE = 'path_to_file'
  | URL = 'Azure Blob storage URL'
  }
      ENCRYPTION BY PASSWORD = 'password'
```

## Arguments

#### FILE = '*path_to_file*'

Specifies the complete path, including file name, to the file to which the symmetric key will be exported. The path might be a local path or a UNC path to a network location.

#### URL = '*Azure Blob storage URL*'

The URL for your Azure Blob storage, in the format similar to `https://<storage_account_name>.blob.core.windows.net/<storage_container_name>/<backup_file_name>.bak`.

#### ENCRYPTION BY PASSWORD = '*password*'

The password used to encrypt the symmetric key in the backup file. This password is subject to complexity checks. For more information, see [Password Policy](https://learn.microsoft.com/en-us/sql/relational-databases/security/password-policy).

## Prerequisite

In order to back up the symmetric key to an Azure Blob storage, you need to:

1. Have an [Azure storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create).
1. [Create stored access policy and shared access storage](<../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/02_1_Create_stored_access_policy_and.md#1---create-stored-access-policy-and-shared-access-storage>).
1. [Create a SQL Server credential using a shared access signature](<../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/03_2_Create_a_SQL_Server_credential_u.md#2---create-a-sql-server-credential-using-a-shared-access-signature>).

For more information, see [Tutorial: Use Azure Blob Storage with SQL Server](<../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/_index.md>).

## Permissions

Requires ALTER permission on the symmetric key. If adding encryption by a certificate or asymmetric key, requires VIEW DEFINITION permission on the certificate or asymmetric key. If dropping encryption by a certificate or asymmetric key, requires CONTROL permission on the certificate or asymmetric key.

## Examples

In the following example, the symmetric key is backed up to a file.

```sql
BACKUP SYMMETRIC KEY symmetric_key
   TO FILE = 'c:\temp_backups\keys\symmetric_key'
   ENCRYPTION BY PASSWORD = '3dH85Hhk003GHk2597gheij4';
```

In the following example, the symmetric key is backed up to an Azure Blob storage.

```sql
BACKUP SYMMETRIC KEY symmetric_key
   TO URL = 'https://mydocsteststorage.blob.core.windows.net/mytestcontainer/symmetric_key.bak'
   ENCRYPTION BY PASSWORD = '3dH85Hhk003GHk2597gheij4'
```

## Related content

- [RESTORE SYMMETRIC KEY (Transact-SQL)](<restore_symmetric_key_transact_sql.md>)
