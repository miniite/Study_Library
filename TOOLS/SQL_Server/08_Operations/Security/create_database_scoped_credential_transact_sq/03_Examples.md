---
id: "TOOLS/SQL_Server/08_Operations/Security/create_database_scoped_credential_transact_sq/03_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-scoped-credential-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE SCOPED CREDENTIAL (Transact-SQL) - Examples

[← Remarks](<02_Remarks.md>) · [overview ↑](<_index.md>) · section 3/3 of [CREATE DATABASE SCOPED CREDENTIAL (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Creates a database credential used by the database to access to the external location, anytime the database is performing an operation that requires access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-scoped-credential-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-scoped-credential-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

<a id="a-creating-a-database-scoped-credential-for-your-application"></a>

### A. Create a database scoped credential for your application

The following example creates the database scoped credential called `AppCred`. The database scoped credential contains the Windows user `Mary5` and a password.

Create a DMK if one doesn't already exist. Do not use a blank password. Use a strong password.

```sql
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>';
```

Create a database scoped credential:

```sql
CREATE DATABASE SCOPED CREDENTIAL AppCred
WITH IDENTITY = 'Mary5',
     SECRET = '<password>';
```

<a id="b-creating-a-database-scoped-credential-for-a-shared-access-signature"></a>

### B. Create a database scoped credential for a shared access signature

The following example creates a database scoped credential that you can use to create an [external data source](<../../Data_Virtualization_PolyBase/create_external_data_source_transact_sql/_index.md>). This credential can do bulk operations, such as [BULK INSERT](<../../Bulk_Load_and_Import_Export/bulk_insert_transact_sql/_index.md>) and [OPENROWSET BULK](<../../Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/_index.md>).

Create a DMK if one doesn't already exist. Do not use a blank password. Use a strong password.

```sql
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>';
```

Create a database scoped credential. Replace `<key>` with the appropriate value.

```sql
CREATE DATABASE SCOPED CREDENTIAL MyCredentials
WITH IDENTITY = 'SHARED ACCESS SIGNATURE',
     SECRET = '<key>';
```

### C. Create a database scoped credential for PolyBase connectivity to Azure Data Lake Store

The following example creates a database scoped credential that can be used to create an [external data source](<../../Data_Virtualization_PolyBase/create_external_data_source_transact_sql/_index.md>), which can be used by PolyBase in Azure Synapse Analytics.

Azure Data Lake Store uses a Microsoft Entra application for service-to-service authentication.

[Create a Microsoft Entra application](https://learn.microsoft.com/en-us/azure/data-lake-store/data-lake-store-authenticate-using-active-directory) and document your client_id, OAuth_2.0_Token_EndPoint, and Key before you try to create a database scoped credential.

Create a DMK if one doesn't already exist. Do not use a blank password. Use a strong password.

```sql
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>';
```

Create a database scoped credential. Replace `<key>` with the appropriate value.

```sql
CREATE DATABASE SCOPED CREDENTIAL ADL_User
WITH IDENTITY = '<client_id>@<OAuth_2.0_Token_EndPoint>',
     SECRET = '<key>';
```

### D. Create a database scoped credential using Managed Identity

**Applies to**: SQL Server 2025 (17.x) and later versions

SQL Server 2025 (17.x) introduces support for [Microsoft Entra managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview). For information on how to use a managed identity with SQL Server enabled by Azure Arc, see [Managed identity for SQL Server enabled by Azure Arc](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/managed-identity).

```sql
EXECUTE sp_configure 'allow server scoped db credentials', 1;
RECONFIGURE;
GO

CREATE DATABASE SCOPED CREDENTIAL [managed_id]
WITH IDENTITY = 'Managed Identity';
```

### E. Create a database scoped credential using Microsoft Entra ID

**Applies to**: ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to), SQL database in Microsoft Fabric

In ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) and SQL database in Microsoft Fabric, you can use your own Microsoft Entra ID account to authenticate an external data source.

In SQL database in Microsoft Fabric, if you don't specify a database-scoped credential, the authentication method defaults to `USER IDENTITY` and uses the Entra ID user account as context.

```sql
CREATE DATABASE SCOPED CREDENTIAL MyCredential
WITH IDENTITY = 'User Identity';
```

### F. Create a database scoped credential for cross-instance queries with integrated security

The following example creates a database scoped credential for [elastic queries](https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-query-overview) or [PolyBase](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-guide) distributed queries between two SQL Server instances that use Windows (integrated) authentication.

When you use Kerberos authentication between SQL Server instances, don't include the domain name in the `IDENTITY` argument. Use only the username that the remote SQL Server instance recognizes.

```sql
-- On the local instance, create a DMK if one doesn't already exist
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>';
GO

-- Create a credential for the remote instance by using integrated security
CREATE DATABASE SCOPED CREDENTIAL RemoteSQLCredential
WITH IDENTITY = 'DomainUser',
     SECRET = '<password>';
GO

-- Create the external data source referencing the remote instance
CREATE EXTERNAL DATA SOURCE RemoteSQLServer
WITH (
    LOCATION = 'sqlserver://remote-server-name',
    CREDENTIAL = RemoteSQLCredential
);
```

> **Important**
> Cross-instance queries with integrated security (Kerberos) require that both SQL Server instances have properly configured Service Principal Names (SPNs) and that Kerberos constrained delegation is enabled in your Active Directory environment. For more information, see [Register a Service Principal Name for Kerberos connections](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/register-a-service-principal-name-for-kerberos-connections).

## Related content

- [Credentials (Database Engine)](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/credentials-database-engine)
- [ALTER DATABASE SCOPED CREDENTIAL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-credential-transact-sql)
- [DROP DATABASE SCOPED CREDENTIAL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-database-scoped-credential-transact-sql)
- [sys.database_scoped_credentials (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-scoped-credentials-transact-sql)
- [CREATE CREDENTIAL (Transact-SQL)](<../create_credential_transact_sql/_index.md>)
- [sys.credentials (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-credentials-transact-sql)
