---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql/23_Related_content"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL) - Related content

[← Examples](<22_Examples.md>) · [Arguments →](<24_Arguments.md>) · section 23/33 of [CREATE EXTERNAL TABLE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 23/33)** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<../create_external_data_source_transact_sql/_index.md>)
- [CREATE EXTERNAL FILE FORMAT (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql)
- [CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL)](<../create_external_table_as_select_transact_sql/_index.md>)
- [CREATE TABLE AS SELECT](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-as-select-azure-sql-data-warehouse)

    :::column:::
        [SQL Server](<_index.md>)
    :::column-end:::
    :::column:::
        [Azure SQL Database](<_index.md>)
    :::column-end:::
    :::column:::
        **_\* Azure SQL Managed Instance \*_** &nbsp;  
    :::column-end:::
    :::column:::
        [Fabric Data Warehouse](<_index.md>)
    :::column-end:::
    :::column:::
        [Fabric SQL database](<_index.md>)
    :::column-end:::
    :::column:::
        [Azure Synapse<br />Analytics](<_index.md>)
    :::column-end:::

&nbsp;

## Overview: Azure SQL Managed Instance

Creates an external data table in Azure SQL Managed Instance. For complete information, see [Data virtualization with Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview).

Data virtualization in Azure SQL Managed Instance provides access to external data in several file formats in Azure Data Lake Storage Gen2 or Azure Blob Storage, and to query them with T-SQL statements, even combine data with locally stored relational data using joins.

See also [CREATE EXTERNAL DATA SOURCE](<../create_external_data_source_transact_sql/_index.md>) and [DROP EXTERNAL TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-external-table-transact-sql).

## Syntax

```syntaxsql
CREATE EXTERNAL TABLE { database_name.schema_name.table_name | schema_name.table_name | table_name }
    ( <column_definition> [ , ...n ] )
    WITH (
        LOCATION = 'filepath' ,
        DATA_SOURCE = external_data_source_name ,
        FILE_FORMAT = external_file_format_name
    )
[ ; ]

<column_definition> ::=
column_name <data_type>
    [ COLLATE collation_name ]
    [ NULL | NOT NULL ]
```
