---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/sqlpackage_with_data_in_parquet_files/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SqlPackage with data in Parquet files (preview) - Limitations

[← Publish (import data)](<02_Publish_import_data.md>) · [overview ↑](<_index.md>) · section 3/3 of [SqlPackage with data in Parquet files (preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Tips for using SqlPackage with data stored in Azure Blob Storage
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-with-data-in-parquet-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### PolyBase

For SQL Server and Azure SQL Managed Instance, [PolyBase](<../../Data_Virtualization_PolyBase/overview/_index.md>) is required for SqlPackage operations with Parquet files. The following query can be used to check if PolyBase is enabled:

```sql
// configuration_id = 16397 is 'allow polybase export'
// configuration_id = 16399 is 'polybase enabled'
SELECT configuration_id, value_in_use FROM sys.configurations
WHERE configuration_id IN (16397, 16399)
```

You might need to enable [PolyBase](<../../Data_Virtualization_PolyBase/polybase_installation/_index.md>) or [PolyBase export](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/allow-polybase-export). Enabling PolyBase on Azure SQL Managed Instance requires [PowerShell or Azure CLI](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql#methods-to-enable-cetas). You should evaluate whether enabling PolyBase is right for your environment before making configuration changes.

### Table and data types

Most data types are supported for extract and publish operations with Parquet files. Tables with unsupported data types result in the table data for that table being exported to the `.dacpac` file instead of in Parquet format. The following data types are supported and are written to Parquet files in Azure Blob Storage:

- **char**
- **varchar**
- **nchar**
- **nvarchar**
- **text**
- **ntext**
- **decimal**
- **numeric**
- **float**
- **real**
- **bit**
- **tinyint**
- **smallint**
- **int**
- **bigint**
- **smallmoney**
- **money**
- **smalldate**
- **smalldatetime**
- **date**
- **datetime**
- **datetime2**
- **datetimeoffset**
- **time**
- **uniqueidentifier**
- **timestamp**
- **rowversion**
- **binary**
- **varbinary**
- **image**
- **xml**
- **json**
- **vector**

Ledger tables are enabled for extract and publish operations with Parquet files.

Data stored with Always Encrypted isn't supported for extract and publish operations with Parquet files.

You can examine your database with T-SQL to detect data types that would be written into the `.dacpac` file instead of in Parquet files written directly to Azure Blob Storage. The following sample query returns a result set of types and tables with types not supported for writing to Parquet files.

```sql
SELECT DISTINCT C.DATA_TYPE, C.TABLE_SCHEMA, C.TABLE_NAME 
FROM INFORMATION_SCHEMA.TABLES T
INNER JOIN INFORMATION_SCHEMA.COLUMNS C
    ON T.TABLE_SCHEMA = C.TABLE_SCHEMA 
    AND T.TABLE_NAME = C.TABLE_NAME
    AND T.TABLE_TYPE = 'BASE TABLE'
WHERE C.DATA_TYPE NOT IN (
    'binary',
    'varbinary',
    'char',
    'varchar',
    'nchar',
    'nvarchar',
    'smalldate',
    'smalldatetime',
    'date',
    'datetime',
    'datetime2',
    'datetimeoffset',
    'time',
    'decimal',
    'numeric',
    'float',
    'real',
    'tinyint',
    'smallint',
    'int',
    'bigint',
    'bit',
    'money',
    'smallmoney',
    'uniqueidentifier',
    'timestamp',
    'rowversion',
    'text',
    'ntext',
    'image',
    'xml',
    'json',
    'vector'
);
```

## Related content

- [SqlPackage Extract parameters and properties](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-extract)
- [SqlPackage Publish parameters, properties, and SQLCMD variables](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-publish)
- [Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction)
- [Azure Storage shared access signature (SAS)](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview)
- [Azure Storage Account Keys](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage)
