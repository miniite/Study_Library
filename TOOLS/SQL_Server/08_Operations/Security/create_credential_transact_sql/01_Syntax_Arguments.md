---
id: "TOOLS/SQL_Server/08_Operations/Security/create_credential_transact_sql/01_Syntax_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE CREDENTIAL (Transact-SQL) - Syntax + Arguments

[← overview](<_index.md>) · [Remarks →](<02_Remarks.md>) · section 1/4 of [CREATE CREDENTIAL (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - CREATE CREDENTIAL (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```syntaxsql
CREATE CREDENTIAL credential_name
WITH IDENTITY = 'identity_name'
    [ , SECRET = 'secret' ]
        [ FOR CRYPTOGRAPHIC PROVIDER cryptographic_provider_name ]
```

#### *credential_name*
Specifies the name of the credential being created. *credential_name* can't start with the number (#) sign. System credentials start with ##.

> **Important**
> When using a shared access signature (SAS), this name must match the container path, start with https and must not contain a forward slash. See [example D](#d-creating-a-credential-using-a-sas-token).

When used for backup/restore using external data platforms, such as Azure Blob Storage or S3-compatible platforms, the following table provides common paths:

| External Data Source    | Location path                                         |  Example |
| ----------------------- | --------------- | ----------------------------------------------------- |
| Azure Blob Storage (V2) | `https://<mystorageaccountname>.blob.core.windows.net/<mystorageaccountcontainername>` |  [Example D](#d-creating-a-credential-using-a-sas-token) |
| Azure Key Vault | `<keyvaultname>.vault.azure.net` | [Example H](#h-create-a-managed-identity-credential-for-extensible-key-management-with-azure-key-vault) |
| Azure Key Vault Managed Hardware Security Module (HSM) | `<akv-name>.managedhsm.azure.net` | [Example H](#h-create-a-managed-identity-credential-for-extensible-key-management-with-azure-key-vault) |
| S3-compatible object storage | - S3-compatible storage: `s3://<server_name>:<port>/`<br />- AWS S3: `s3://<bucket_name>.S3.<region>.amazonaws.com[:port]/<folder>` </br>or `s3://s3.<region>.amazonaws.com[:port]/<bucket_name>/<folder>` | [Example F](#f-create-a-credential-for-backuprestore-to-s3-compatible-storage) |

#### IDENTITY = '*identity_name*'

Specifies the name of the account to be used when connecting outside the server. When the credential is used to access the Azure Key Vault, the **IDENTITY** is the name of the key vault. See example C below. When the credential is using a shared access signature (SAS), the **IDENTITY** is *SHARED ACCESS SIGNATURE*. See example D below.

> **Important**
> Azure SQL Database only supports Azure Key Vault and Shared Access Signature identities. Windows user identities aren't supported.

#### SECRET = '*secret*'

Specifies the secret required for outgoing authentication.

When the credential is used to access Azure Key Vault, the **SECRET** argument must be formatted as a service principal's *\<client ID>* (without hyphens) and *\<secret>*, passed together without a space between them. See example C below. When the credential is using a shared access signature, the **SECRET** is the shared access signature token. See example D below. For information about creating a stored access policy and a shared access signature on an Azure container, see [Lesson 1: Create a stored access policy and a shared access signature on an Azure container](<../../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/02_1_Create_stored_access_policy_and.md#1---create-stored-access-policy-and-shared-access-storage>).

#### FOR CRYPTOGRAPHIC PROVIDER *cryptographic_provider_name*

 Specifies the name of an *Enterprise Key Management Provider (EKM)*. For more information about Key Management, see [Extensible Key Management &#40;EKM&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/extensible-key-management-ekm).
