---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_data_source_transact_sql/08_Overview_SQL_Server_2019"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL DATA SOURCE (Transact-SQL) - Overview: SQL Server 2019

[← Related content](<07_Related_content.md>) · [Arguments →](<09_Arguments.md>) · section 8/45 of [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/45)** - CREATE EXTERNAL DATA SOURCE creates an external data source used to establish connectivity and data virtualization from SQL Server and Azure SQL platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to**: SQL Server 2019 (15.x)

Creates an external data source for PolyBase queries. External data sources are used to establish connectivity and support these primary use cases:

- Data virtualization and data load using [PolyBase in SQL Server](<../overview/_index.md>)
- Bulk load operations using `BULK INSERT` or `OPENROWSET`

> **Note**
> The syntax of `CREATE EXTERNAL DATA SOURCE` varies in different versions of the [SQL Database Engine](https://learn.microsoft.com/en-us/sql/database-engine/sql-database-engine). Use the version selector dropdown list to [choose the appropriate product version](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#what-the-applies-to-options-mean).    
> To view the features of SQL Server 2022 (16.x), visit [CREATE EXTERNAL DATA SOURCE](<27_Overview_Azure_SQL_Database.md#syntax>).

> **Note**
> The syntax of `CREATE EXTERNAL DATA SOURCE` varies in different versions of the [SQL Database Engine](https://learn.microsoft.com/en-us/sql/database-engine/sql-database-engine). Use the version selector dropdown list to [choose the appropriate product version](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#what-the-applies-to-options-mean).    
> To view the features of SQL Server 2022 (16.x), visit [CREATE EXTERNAL DATA SOURCE](<27_Overview_Azure_SQL_Database.md#syntax>).

![](<../../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Syntax for SQL Server 2019

```syntaxsql
CREATE EXTERNAL DATA SOURCE <data_source_name>
WITH
  ( [ LOCATION = '<prefix>://<path>[:<port>]' ]
    [ [ , ] CONNECTION_OPTIONS = '<key_value_pairs>'[,...]]
    [ [ , ] CREDENTIAL = <credential_name> ]
    [ [ , ] PUSHDOWN = { ON | OFF } ]
    [ [ , ] TYPE = { HADOOP | BLOB_STORAGE } ]
    [ [ , ] RESOURCE_MANAGER_LOCATION = '<resource_manager>[:<port>]' ]
  )
[ ; ]
```
