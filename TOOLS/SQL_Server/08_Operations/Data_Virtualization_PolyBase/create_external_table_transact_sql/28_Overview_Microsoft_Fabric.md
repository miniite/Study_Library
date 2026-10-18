---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql/28_Overview_Microsoft_Fabric"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL) - Overview: Microsoft Fabric

[← Examples](<27_Examples.md>) · [Arguments →](<29_Arguments.md>) · section 28/33 of [CREATE EXTERNAL TABLE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 28/33)** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to**: Microsoft Fabric Data Warehouse

For more information and examples for `OPENROWSET` in Fabric Data Warehouse, see:

- [Browse file content using OPENROWSET function](https://learn.microsoft.com/en-us/fabric/data-warehouse/browse-file-content-with-openrowset)
- [Ingest data into your Warehouse using Transact-SQL](https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data-tsql)
- [Tutorial: Load data with T-SQL into a Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/tutorial-load-data)

    :::column:::
        [SQL Server](<_index.md>)
    :::column-end:::
    :::column:::
        [SQL Database](<_index.md>)
    :::column-end:::
    :::column:::
        [Azure SQL Managed Instance](<_index.md>)
    :::column-end:::
    :::column:::
        [Fabric Data Warehouse](<_index.md>)
    :::column-end:::
    :::column:::
        **_\* Fabric SQL database \*_** &nbsp;
    :::column-end:::
    :::column:::
        [Azure Synapse<br />Analytics](<_index.md>)
    :::column-end:::

&nbsp;

## Overview: SQL database in Microsoft Fabric

Creates an external table.

For use with [Data virtualization (preview)](https://learn.microsoft.com/en-us/fabric/database/sql/data-virtualization).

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
