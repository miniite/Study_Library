---
id: "TOOLS/SQL_Server/08_Operations/Security/create_credential_transact_sql/03_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE CREDENTIAL (Transact-SQL) - Examples

[← Remarks](<02_Remarks.md>) · [Related content →](<04_Related_content.md>) · section 3/4 of [CREATE CREDENTIAL (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - CREATE CREDENTIAL (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. Creating a Credential for Windows Identity

The following example creates the credential called `AlterEgo`. The credential contains the Windows user `Mary5` and a password.

```sql
CREATE CREDENTIAL AlterEgo WITH IDENTITY = 'Mary5',
    SECRET = '<password>';
GO
```

### B. Creating a Credential for EKM

The following example uses a previously created account called `User1OnEKM` on an EKM module through the EKM's Management tools, with a basic account type and password. The **sysadmin** account on the server creates a credential that is used to connect to the EKM account, and assigns it to the `User1` SQL Server account:

```sql
CREATE CREDENTIAL CredentialForEKM
    WITH IDENTITY='User1OnEKM', SECRET='<password>'
    FOR CRYPTOGRAPHIC PROVIDER MyEKMProvider;
GO

/* Modify the login to assign the cryptographic provider credential */
ALTER LOGIN User1
ADD CREDENTIAL CredentialForEKM;
```

### C. Creating a Credential for EKM Using the Azure Key Vault

The following example creates a SQL Server credential for the Database Engine to use when accessing the Azure Key Vault using the **SQL Server Connector for Microsoft Azure Key Vault**. For a complete example of using the SQL Server Connector, see [Extensible Key Management Using Azure Key Vault &#40;SQL Server&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/extensible-key-management-using-azure-key-vault-sql-server).

> **Important**
> The **IDENTITY** argument of **CREATE CREDENTIAL** requires the key vault name. The **SECRET** argument of **CREATE CREDENTIAL** requires the *\<Client ID>* (without hyphens) and *\<Secret>* to be passed together without a space between them.
> Managed identities are supported with EKM, and credentials can be used with managed identities. For an example, see [Example H](#h-create-a-managed-identity-credential-for-extensible-key-management-with-azure-key-vault).

In the following example, the **Client ID** (`00001111-aaaa-2222-bbbb-3333cccc4444`) is stripped of the hyphens and entered as the string `11111111222233334444555555555555` and the **Secret** is represented by the string `SECRET_DBEngine`.

```sql
USE master;
CREATE CREDENTIAL Azure_EKM_TDE_cred
    WITH IDENTITY = 'ContosoKeyVault',
    SECRET = '11111111222233334444555555555555SECRET_DBEngine'
    FOR CRYPTOGRAPHIC PROVIDER AzureKeyVault_EKM_Prov ;
```

The following example creates the same credential by using variables for the **Client ID** and **Secret** strings, which are then concatenated together to form the **SECRET** argument. The **REPLACE** function is used to remove the hyphens from the Client ID.

```sql
DECLARE @AuthClientId uniqueidentifier = '11111111-AAAA-BBBB-2222-CCCCCCCCCCCC';
DECLARE @AuthClientSecret varchar(200) = 'SECRET_DBEngine';
DECLARE @pwd varchar(max) = REPLACE(CONVERT(varchar(36), @AuthClientId) , '-', '') + @AuthClientSecret;

EXEC ('CREATE CREDENTIAL Azure_EKM_TDE_cred
    WITH IDENTITY = ''ContosoKeyVault'', SECRET = ''' + @PWD + '''
    FOR CRYPTOGRAPHIC PROVIDER AzureKeyVault_EKM_Prov ;');
```

### D. Creating a credential using a SAS Token

**Applies to**: SQL Server 2014 (12.x) through [current version](https://learn.microsoft.com/en-us/troubleshoot/sql/general/determine-version-edition-update-level) and Azure SQL Managed Instance.

The following example creates a shared access signature credential using a SAS token. For a tutorial on creating a stored access policy and a shared access signature on an Azure container, and then creating a credential using the shared access signature, see [Tutorial: Use Microsoft Azure Blob Storage with SQL Server databases](<../../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/_index.md>).

> **Important**
> THE **CREDENTIAL NAME** argument requires that the name match the container path, start with https and not contain a trailing forward slash. The **IDENTITY** argument requires the name, *SHARED ACCESS SIGNATURE*. The **SECRET** argument requires the shared access signature token.
>
> The **SHARED ACCESS SIGNATURE secret** shouldn't have the leading **?**.

```sql
USE master
CREATE CREDENTIAL [https://<mystorageaccountname>.blob.core.windows.net/<mystorageaccountcontainername>] -- this name must match the container path, start with https and must not contain a trailing forward slash.
    WITH IDENTITY='SHARED ACCESS SIGNATURE' -- this is a mandatory string and do not change it.
    , SECRET = 'sharedaccesssignature' -- this is the shared access signature token
GO
```

### E. Creating a credential for Managed Identity

The following example creates the credential that represents the managed identity of the Azure SQL or Azure Synapse service. Password and secret aren't applicable in this case.

```sql
CREATE CREDENTIAL ServiceIdentity WITH IDENTITY = 'Managed Identity';
GO
```

For an example of creating a credential with a managed identity for SQL Server on Azure VM, see [Example G](#g-create-and-use-a-managed-identity-credential-to-access-azure-blob-storage) and [Example H](#h-create-a-managed-identity-credential-for-extensible-key-management-with-azure-key-vault). Server-level managed identity isn't supported for Linux.

### F. Create a credential for backup/restore to S3-compatible storage

**Applies to**: SQL Server 2025 (17.x) and later versions on Azure Arc, SQL Server 2022 (16.x) and later versions (on-premises and SQL Server on Azure VM without Azure Arc), and Azure SQL Managed Instance

The open S3-compatible standard provides for storage paths and details that might differ based on the storage platform. For more information, see [SQL Server backup to URL for S3-compatible object storage](<../../Backup_and_Restore/sql_server_backup_to_url_s3_compatible_object/_index.md>).

For most S3-compatible storage, this example creates a server level credential and performs a `BACKUP TO URL`.

```sql
USE [master];
CREATE CREDENTIAL [s3://<endpoint>:<port>/<bucket>]
WITH
        IDENTITY    = 'S3 Access Key',
        SECRET      = '<AccessKeyID>:<SecretKeyID>';
GO

BACKUP DATABASE [SQLTestDB]
TO      URL = 's3://<endpoint>:<port>/<bucket>/SQLTestDB.bak'
WITH    FORMAT /* overwrite any existing backup sets */
,       STATS = 10
,       COMPRESSION;
```

However, AWS S3 supports two different standards of URL.

- `S3://<BUCKET_NAME>.S3.<REGION>.AMAZONAWS.COM/<FOLDER>` (default)
- `S3://S3.<REGION>.AMAZONAWS.COM/<BUCKET_NAME>/<FOLDER>`

There are multiple approaches to successfully creating a credential for AWS S3:

- Provide the bucket name and path and region in the credential name.

    ```sql
    -- S3 bucket name: datavirtualizationsample
    -- S3 bucket region: us-west-2
    -- S3 bucket folder: backup
    
    CREATE CREDENTIAL [s3://datavirtualizationsample.s3.us-west-2.amazonaws.com/backup]
    WITH    
            IDENTITY    = 'S3 Access Key'
    ,       SECRET      = 'accesskey:secretkey';
    GO
    
    BACKUP DATABASE [AdventureWorks2022]
    TO URL  = 's3://datavirtualizationsample.s3.us-west-2.amazonaws.com/backup/AdventureWorks2022.bak'
    WITH COMPRESSION, FORMAT, MAXTRANSFERSIZE = 20971520;
    GO
    ```

    Or,

    ```sql
    CREATE CREDENTIAL [s3://s3.us-west-2.amazonaws.com/datavirtualizationsample/backup]
    WITH    
            IDENTITY    = 'S3 Access Key'
    ,       SECRET      = 'accesskey:secretkey';
    GO
    
    BACKUP DATABASE [AdventureWorks2022]
    TO URL  = 's3://s3.us-west-2.amazonaws.com/datavirtualizationsample/backup/AdventureWorks2022.bak'
    WITH COMPRESSION, FORMAT, MAXTRANSFERSIZE = 20971520;
    GO
    ```

- Or, provide the bucket name and path in the credential name, but parameterize the region within each `BACKUP`/`RESTORE` command. Use the S3-specific region string in the `BACKUP_OPTIONS` and `RESTORE_OPTIONS`, for example, `'{"s3": {"region":"us-west-2"}}'`.

    ```sql
    -- S3 bucket name: datavirtualizationsample
    -- S3 bucket region: us-west-2
    -- S3 bucket folder: backup

    CREATE CREDENTIAL   [s3://datavirtualizationsample.s3.amazonaws.com/backup]
    WITH    
            IDENTITY    = 'S3 Access Key'
    ,       SECRET      = 'accesskey:secretkey';
    GO
    
    BACKUP DATABASE [AdventureWorks2022]
    TO URL  = 's3://datavirtualizationsample.s3.amazonaws.com/backup/AdventureWorks2022.bak'
    WITH
      BACKUP_OPTIONS = '{"s3": {"region":"us-west-2"}}' -- REGION AS PARAMETER)
    , COMPRESSION, FORMAT, MAXTRANSFERSIZE = 20971520;
    GO

    RESTORE DATABASE AdventureWorks2022_1 
    FROM URL = 's3://datavirtualizationsample.s3.amazonaws.com/backup/AdventureWorks2022.bak'
    WITH 
      MOVE 'AdventureWorks2022' 
      TO 'C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\DATA\AdventureWorks2022_1.mdf'
    , MOVE 'AdventureWorks2022_log' 
      TO 'C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\DATA\AdventureWorks2022_1.ldf'
    , STATS = 10, RECOVERY
    , REPLACE, RESTORE_OPTIONS = '{"s3": {"region":"us-west-2"}}'; -- REGION AS PARAMETER)
    GO
    ```

> **Note**
> Azure SQL Managed Instance supports only `RESTORE` operation from S3 storage accounts. `BACKUP` operation is currently not supported.

### G. Create and use a managed identity credential to access Azure Blob Storage

**Applies to**: SQL Server 2025 (17.x) and later versions on Azure Arc, SQL Server 2022 (16.x) and later versions (on-premises and SQL Server on Azure VM without Azure Arc), and Azure SQL Managed Instance

You can use managed identities with SQL Server credentials to back up to and restore SQL Server databases from Azure Blob storage. For more information about SQL Server on Azure VM, see [Backup and restore to URL using managed identities](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/backup-restore-to-url-using-managed-identities).

To create a credential with a managed identity to use with the `BACKUP` and `RESTORE` operations, use the following example:

```sql
CREATE CREDENTIAL [https://<mystorageaccountname>.blob.core.windows.net/<container-name>] 
    WITH IDENTITY = 'Managed Identity';
```

[Trace flag 4675](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql#tf4675) can be used to check credentials created with a managed identity. If the `CREATE CREDENTIAL` statement was executed without trace flag 4675 enabled, no error message is issued if the primary managed identity isn't set for the server. To troubleshoot this scenario, the credential must be deleted and recreated again once the trace flag is enabled.

### H. Create a managed identity credential for Extensible Key Management with Azure Key Vault

Starting with SQL Server 2022 CU17, you can also use managed identities on SQL Server on Azure VMs for Extensible Key Management (EKM) with Azure Key Vault (AKV). For more information, see [Managed Identity support for Extensible Key Management with Azure Key Vault](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/managed-identity-extensible-key-management).

To create a managed identity credential to use with EKM with AKV, use the following example:

```sql
CREATE CREDENTIAL [<akv-name>.vault.azure.net] 
    WITH IDENTITY = 'Managed Identity'
    FOR CRYPTOGRAPHIC PROVIDER AzureKeyVault_EKM_Prov
```

For example:

```sql
CREATE CREDENTIAL [contoso.vault.azure.net] -- for Azure Key Vault
    WITH IDENTITY = 'Managed Identity'
    FOR CRYPTOGRAPHIC PROVIDER AzureKeyVault_EKM_Prov
```

```sql
CREATE CREDENTIAL [contoso.managedhsm.azure.net] -- for Azure Key Vault Managed HSM
    WITH IDENTITY = 'Managed Identity'
    FOR CRYPTOGRAPHIC PROVIDER AzureKeyVault_EKM_Prov
```

[Trace flag 4675](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql#tf4675) can be used to check credentials created with a managed identity. If the `CREATE CREDENTIAL` statement was executed without trace flag 4675 enabled, no error message is issued if the primary managed identity isn't set for the server. To troubleshoot this scenario, the credential must be deleted and recreated again once the trace flag is enabled.
