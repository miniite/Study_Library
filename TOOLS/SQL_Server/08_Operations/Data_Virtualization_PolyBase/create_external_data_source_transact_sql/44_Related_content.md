---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_data_source_transact_sql/44_Related_content"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL DATA SOURCE (Transact-SQL) - Related content

[← Examples](<43_Examples.md>) · [Examples →](<45_Examples.md>) · section 44/45 of [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 44/45)** - CREATE EXTERNAL DATA SOURCE creates an external data source used to establish connectivity and data virtualization from SQL Server and Azure SQL platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [OPENROWSET BULK (Transact-SQL)](<../../Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/_index.md>)
- [sys.external_data_sources (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-external-data-sources-transact-sql)
- [Using Shared Access Signatures (SAS)](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview)

    :::column:::
        [SQL Server](<_index.md>)
    :::column-end:::
    :::column:::
        [Azure SQL Database](<_index.md>)
    :::column-end:::
    :::column:::
        [SQL Managed<br />Instance](<_index.md>)
    :::column-end:::
    :::column:::
        [Azure Synapse<br />Analytics](<_index.md>)
    :::column-end:::
    :::column:::
        [Microsoft Fabric Data Warehouse](<_index.md>)
    :::column-end:::
    :::column:::
        **_\* Fabric SQL database \*_** &nbsp;
    :::column-end:::

&nbsp;

## Overview: SQL database in Microsoft Fabric

**Applies to**: [SQL database in Microsoft Fabric](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Creates an external data source for [Data virtualization in SQL database in Fabric](https://learn.microsoft.com/en-us/fabric/database/sql/data-virtualization).

![](<../../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Syntax

```syntaxsql
CREATE EXTERNAL DATA SOURCE <data_source_name>
WITH
  ( [ LOCATION = '<prefix>://<path>[:<port>]' ]
[ ; ]
```

## Arguments

#### data_source_name

Specifies the user-defined name for the data source. The name must be unique within the database.

#### LOCATION = '*\<prefix>://\<path[:port]>*'

Provides the connectivity protocol and path to the external data source.

Fabric SQL database only supports OneLake (`abfss`) as a data source.

| External Data Source | Connector location prefix | Location path | Availability |
| --- | --- | --- | --- |
| OneLake | `abfss` | `abfss://<workspaceid>@<tenant>.dfs.fabric.microsoft.com/` | Fabric SQL database |

Additional notes and guidance when setting the location:

- The Database Engine doesn't verify the existence of the external data source when the object is created. To validate, create an external table using the external data source.

## Permissions

Requires `CONTROL` permission on database in Azure SQL Database.

## Locking

Takes a shared lock on the `EXTERNAL DATA SOURCE` object.
