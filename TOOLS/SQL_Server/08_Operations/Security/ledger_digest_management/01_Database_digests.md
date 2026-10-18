---
id: "TOOLS/SQL_Server/08_Operations/Security/ledger_digest_management/01_Database_digests"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-digest-management"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Digest management - Database digests

[← overview](<_index.md>) · [Digest management considerations →](<02_Digest_management_considerations.md>) · section 1/2 of [Digest management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - This article provides information on digest management for a ledger database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-digest-management](https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-digest-management); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The hash of the latest block in the database ledger is called the *database digest*. It represents the state of all ledger tables in the database at the time when the block was generated. Generating a database digest is efficient, because it involves computing only the hashes of the blocks that were recently appended.

Database digests can be generated either automatically by the system or manually by the user. You can use them later to verify the integrity of the database.

Database digests are generated in the form of a JSON document that contains the hash of the latest block, together with metadata for the block ID. The metadata includes the time that the digest was generated and the commit time stamp of the last transaction in this block.

The verification process and the integrity of the database depend on the integrity of the input digests. For this purpose, database digests that are extracted from the database need to be stored in trusted storage that the high-privileged users or attackers of the database can't tamper with.

### Automatic generation and storage of database digests

> **Note**
> Automatic generation and storage of database digests in SQL Server only supports Azure Storage accounts.

Ledger integrates with the [immutable storage feature of Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-storage-overview) and [Azure Confidential Ledger](https://learn.microsoft.com/en-us/azure/confidential-ledger/index). This integration provides secure storage services in Azure to help protect the database digests from potential tampering. This integration provides a simple and cost-effective way for users to automate digest management without having to worry about their availability and geographic replication. Azure Confidential Ledger has a stronger integrity guarantee for customers who might be concerned about privileged administrators access to the digest. [This table](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/multiparty-computing-service#confidential-ledger-and-azure-blob-storage) compares the immutable storage feature of Azure Blob Storage with Azure Confidential Ledger.  

You can configure automatic generation and storage of database digests through the Azure portal, PowerShell, or the Azure CLI. For more information, see [Enable automatic digest storage](<../ledger_how_to_enable_automatic_digest_storage.md>). When you configure automatic generation and storage, database digests are generated on a predefined interval of 30 seconds and uploaded to the selected storage service. If no transactions occur on the system in the 30-second interval, a database digest won't be generated and uploaded. This mechanism ensures that database digests are generated only when data has been updated in your database. When the endpoint is an Azure Blob Storage, the [logical server for Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/logical-servers) or Azure SQL Managed Instance creates a new container, named **sqldbledgerdigests** and uses a naming pattern like: `ServerName/DatabaseName/CreationTime`. The creation time is needed because a database with the same name can be dropped and recreated or restored, allowing for different _incarnations_ of the database under the same name. For more information, see [Digest Management Considerations](<_index.md>).

> **Note**
> For SQL Server, the container needs to be created manually by the user.

#### Azure Storage Account Immutability Policy

If you use an Azure Storage account for the storage of the database digests, configure an [immutability policy](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-policy-configure-version-scope) on your container after provisioning to ensure that database digests are protected from tampering. Make sure the immutability policy allows protected append writes to append blobs and that the policy is locked.

#### Azure Storage account permission

If you use **Azure SQL Database** or **Azure SQL Managed Instance**, make sure that your logical server or managed instance (System Identity) has sufficient role-based access control (RBAC) permissions to write digests by adding it to the [Storage Blob Data Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#storage-blob-data-contributor) role. In case you use Active geo-replication or auto-failover groups make sure that the secondary replicas have the same RBAC permission on the Azure Storage account.

If you use **SQL Server**, you have to create a shared access signature (SAS) on the digest container to allow SQL Server to connect and authenticate against the Azure Storage account.

- Create a container on the Azure Storage account, named **sqldbledgerdigests**.
- Create a policy on a container with the *Read*, *Add*, *Create*, *Write*, and *List* permissions, and generate a shared access signature key.
- For the sqldbledgerdigests container used for digest file storage, create a [SQL Server credential](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/credentials-database-engine) whose name matches the container path.

The following example assumes that an Azure Storage container, a policy, and a SAS key have been created. This is needed by SQL Server to access the digest files in the container.

In the following code snippet, replace `<your SAS key>` with the SAS key. The SAS key looks like `'sr=c&si=<MYPOLICYNAME>&sig=<THESHAREDACCESSSIGNATURE>'`.

```sql
CREATE CREDENTIAL [https://ledgerstorage.blob.core.windows.net/sqldbledgerdigests]  
WITH IDENTITY='SHARED ACCESS SIGNATURE',  
SECRET = '<your SAS key>'   
```
 
> **Note**
> Starting with SQL Server 2022 Cumulative Update 17 (CU17) and continuing in SQL Server 2025, you can use [managed identities with SQL Server credentials](<../create_credential_transact_sql/03_Examples.md#g-create-and-use-a-managed-identity-credential-to-access-azure-blob-storage>). Managed identities provide an identity for applications to use when connecting to resources that support Microsoft Entra authentication.
>
> This feature is supported only in:
> - SQL Server on Azure Virtual Machines
> - Azure Arc-enabled SQL Server 2025
>
> Managed identities aren't supported for SQL Server on-premises deployments.

#### Azure Confidential Ledger Permission

If you use **Azure SQL Database** or **Azure SQL Managed Instance**, make sure that your logical server or managed instance (System Identity) has sufficient permissions to write digests by adding it to the **Contributor** role. To do this, follow the steps for [Azure Confidential Ledger user management](https://learn.microsoft.com/en-us/azure/confidential-ledger/manage-azure-ad-token-based-users).

> **Note**
> Automatic generation and storage of database digests in SQL Server only supports Azure Storage accounts.

#### Configure Azure SQL Managed Instance NSG rules to work with Azure Confidential Ledger

If you use **Azure SQL Managed Instance**, make sure that you configure the virtual network rules of your Azure SQL Managed Instance to communicate with Azure Confidential Ledger. For more information, see [Configure Azure SQL Managed Instance NSG rules to work with Azure Confidential Ledger](https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-nsg-policies-configure).

### Manual generation and storage of database digests

You can also generate a database digest on demand so that you can manually store the digest in any service or device that you consider a trusted storage destination. For example, you might choose an on-premises write once, read many (WORM) device as a destination. You manually generate a database digest by running the [sys.sp_generate_database_ledger_digest](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-generate-database-ledger-digest-transact-sql) stored procedure in either [SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms).

```sql
EXECUTE sp_generate_database_ledger_digest;
```

The returned result set is a single row of data. It should be saved to the trusted storage location as a JSON document as follows:

```json
    {
        "database_name":  "ledgerdb",
        "block_id":  0,
        "hash":  "0xDC160697D823C51377F97020796486A59047EBDBF77C3E8F94EEE0FFF7B38A6A",
        "last_transaction_commit_time":  "2020-11-12T18:01:56.6200000",
        "digest_time":  "2020-11-12T18:39:27.7385724"
    }
```

#### Permissions

Generating database digests requires the `GENERATE LEDGER DIGEST` permission. For details on permissions related to ledger tables, see [Permissions](https://learn.microsoft.com/en-us/sql/relational-databases/security/permissions-database-engine).
