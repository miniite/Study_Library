---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/alter_external_data_source_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-external-data-source-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ALTER EXTERNAL DATA SOURCE (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-external-data-source-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - ALTER EXTERNAL DATA SOURCE modifies an external data source used to create an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-external-data-source-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-external-data-source-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

 Modifies an external data source used to create an external table, used for PolyBase and data virtualization features. The external data source can be Hadoop or Azure Blob Storage (WASBS) for SQL SERVER and Azure Blob Storage (WASBS) or Azure Data Lake storage (ABFSS/ADL) for Azure Synapse Analytics.

 Starting in SQL Server 2022 (16.x), Hadoop external data sources are no longer supported. Also, Azure Blob Storage and Azure Data Lake Gen 2 prefixes changed, refer to the following table:

| External Data Source | From | To |
|:--|:--|:--|
| `Azure Blob Storage` | `wasb[s]` | `abs` |
| `ADLS Gen2` | `abfs[s]` | `adls` |

![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Syntax

Modify an external data source. Syntax for SQL Server (2016, 2017 and 2019).

```syntaxsql
-- Modify an external data source
-- Applies to: SQL Server (2016, 2017 and 2019)
ALTER EXTERNAL DATA SOURCE data_source_name SET
    {   
        LOCATION = '<prefix>://<path>[:<port>]' [,] |
        RESOURCE_MANAGER_LOCATION = <'IP address;Port'> [,] |
        CREDENTIAL = credential_name
    }  
    [;]  
```

Modify an external data source pointing to Azure Blob storage. Syntax for SQL Server (2017 and 2019).

```syntaxsql
-- Modify an external data source pointing to Azure Blob storage
-- Applies to: SQL Server (2017 and 2019)
ALTER EXTERNAL DATA SOURCE data_source_name
    SET
        LOCATION = 'https://storage_account_name.blob.core.windows.net'
        [, CREDENTIAL = credential_name ] 
```

Modify an external data source pointing to Azure Blob storage. Syntax for SQL Server 2022 and later versions.

```syntaxsql
-- Modify an external data source pointing to Azure Blob storage
-- Applies to: SQL Server 2022 and later versions
ALTER EXTERNAL DATA SOURCE data_source_name
    SET
        LOCATION = 'abs://storage_account_name.blob.core.windows.net'
        [, CREDENTIAL = credential_name ] 
```

Modify an external data source pointing to Azure Data Lake Storage (ADLS) Gen2. Syntax for SQL Server 2022 and later versions.

```syntaxsql
-- Modify an external data source pointing to Azure Data Lake Storage Gen2
-- Applies to: SQL Server 2022 and later versions
ALTER EXTERNAL DATA SOURCE data_source_name
    SET
        LOCATION = 'adls://storage_account_name.dfs.core.windows.net'
        [, CREDENTIAL = credential_name ] 
```

Modify an external data source pointing to Azure Blob Storage or Azure Data Lake Storage. Syntax for Azure Synapse Analytics dedicated SQL pool only.

```syntaxsql
-- Modify an external data source pointing to Azure Blob storage or Azure Data Lake storage
-- Applies to: Azure Synapse Analytics dedicated SQL pool only
ALTER EXTERNAL DATA SOURCE data_source_name
    SET
        [LOCATION = '<location prefix>://<location path>']
        [, CREDENTIAL = credential_name ] 
```

## Arguments

#### data_source_name

 Specifies the user-defined name for the data source. The name must be unique.

#### LOCATION

 Provides the connectivity protocol, path, and port to the external data source. See [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<create_external_data_source_transact_sql/03_Arguments.md#location--prefixpathport>) for valid location options.

#### RESOURCE_MANAGER_LOCATION = '*\<IP address;Port>*'

**Doesn't apply** to Azure Synapse Analytics and SQL Server 2022 (16.x))

 Specifies the Hadoop Resource Manager location. When specified, the query optimizer might choose to pre-process data for a PolyBase query by using Hadoop's computation capabilities. This is a cost-based decision. Called predicate pushdown, this can significantly reduce the volume of data transferred between Hadoop and SQL, and therefore improve query performance.

#### CREDENTIAL = Credential_Name

Specifies the named credential. See  [CREATE DATABASE SCOPED CREDENTIAL (Transact-SQL)](<../Security/create_database_scoped_credential_transact_sq/_index.md>).

#### TYPE = [ HADOOP | BLOB_STORAGE ]

**Applies to:** SQL Server 2017 (14.x) and SQL Server 2019 (15.x) only.

> **Important**
> For bulk operations only, `LOCATION` must be valid the URL to Azure Blob storage. Don't put a `/`, file name, or shared access signature parameters at the end of the `LOCATION` URL.

The credential you use must be created using `SHARED ACCESS SIGNATURE` as the identity. For more information on shared access signatures, see [Using Shared Access Signatures (SAS)](https://learn.microsoft.com/en-us/azure/storage/storage-dotnet-shared-access-signature-part-1).

## Remarks

 Only single source can be modified at a time. Concurrent requests to modify the same source cause one statement to wait. However, different sources can be modified at the same time. This statement can run concurrently with other statements.

 In Azure Synapse Analytics, connections to external data sources pointing to Azure Blob storage or Azure Data Lake storage are supported in dedicated SQL pool only.  

## Permissions

 Requires ALTER ANY EXTERNAL DATA SOURCE permission.

 > **Important**
 > The ALTER ANY EXTERNAL DATA SOURCE  permission grants any principal the ability to create and modify any external data source object, and therefore, it also grants the ability to access all database scoped credentials on the database. This permission must be considered as highly privileged, and therefore must be granted only to trusted principals in the system.

## Examples

 The following example alters the location and Resource Manager location of an existing data source.

Doesn't apply to SQL Server 2022 (16.x).

```sql
ALTER EXTERNAL DATA SOURCE hadoop_eds SET
     LOCATION = 'hdfs://10.10.10.10:8020',
     RESOURCE_MANAGER_LOCATION = '10.10.10.10:8032'
    ;
```

 The following example alters the credential to connect to an existing data source.

```sql
ALTER EXTERNAL DATA SOURCE hadoop_eds SET
   CREDENTIAL = new_hadoop_user
    ;
```
 The following example alters the credential to a new LOCATION. This example is an external data source created for Azure Synapse Analytics. 

```sql
ALTER EXTERNAL DATA SOURCE AzureStorage_west SET
   LOCATION = 'wasbs://loadingdemodataset@updatedproductioncontainer.blob.core.windows.net',
   CREDENTIAL = AzureStorageCredential
```

## Related content

- [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<create_external_data_source_transact_sql/_index.md>)
