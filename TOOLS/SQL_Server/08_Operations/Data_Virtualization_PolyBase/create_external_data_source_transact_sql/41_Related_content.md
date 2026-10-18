---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_data_source_transact_sql/41_Related_content"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL DATA SOURCE (Transact-SQL) - Related content

[← Examples](<40_Examples.md>) · [Arguments →](<42_Arguments.md>) · section 41/45 of [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 41/45)** - CREATE EXTERNAL DATA SOURCE creates an external data source used to establish connectivity and data virtualization from SQL Server and Azure SQL platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Data virtualization with Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview?view=azuresql-mi&preserve-view=true)
- [CREATE DATABASE SCOPED CREDENTIAL (Transact-SQL)](<../../Security/create_database_scoped_credential_transact_sq/_index.md>)
- [CREATE EXTERNAL TABLE (Transact-SQL)](<../create_external_table_transact_sql/_index.md>)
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
        **_\*Microsoft Fabric Data Warehouse \*_**
    :::column-end:::
    :::column:::
        [Microsoft Fabric SQL database](<_index.md>)
    :::column-end:::

## Overview: Microsoft Fabric Data Warehouse

**Applies to**: Fabric Data Warehouse

Creates an external data source.

![](<../../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Syntax

```syntaxsql
CREATE EXTERNAL DATA SOURCE <data_source_name>
WITH
  ( LOCATION = '<prefix>://<path>[:<port>]' )
[ ; ]
```
