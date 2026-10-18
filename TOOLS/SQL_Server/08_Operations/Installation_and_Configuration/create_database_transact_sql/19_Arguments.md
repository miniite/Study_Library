---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/create_database_transact_sql/19_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE - Arguments

[← Syntax](<18_Syntax.md>) · [Examples: Azure Synapse Analytics →](<20_Examples_Azure_Synapse_Analytics.md>) · section 19/20 of [CREATE DATABASE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/20)** - Create database syntax for SQL Server and all SQL Database Engine platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### *database_name*

The name of the new database. This name must be unique on the SQL server, which can host both databases in Azure SQL Database and Azure Synapse Analytics databases, and comply with the SQL Server rules for identifiers. For more information, see [Database identifiers](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers).

#### *collation_name*

Specifies the default collation for the database. Collation name can be either a Windows collation name or a SQL collation name. If not specified, the database is assigned the default collation, which is `SQL_Latin1_General_CP1_CI_AS`.

For more information about the Windows and SQL collation names, see [COLLATE](https://learn.microsoft.com/en-us/sql/t-sql/statements/collations).

#### *MAXSIZE*

The default is 245,760 GB (240 TB).

**Applies to:** Optimized for Compute Gen1

The maximum allowable size for the database. The database can't grow beyond `MAXSIZE`.

**Applies to:** Optimized for Compute Gen2

The maximum allowable size for rowstore data in the database. Data stored in rowstore tables, a columnstore index's deltastore, or a nonclustered index on a clustered columnstore index can't grow beyond `MAXSIZE`. Data compressed into columnstore format doesn't have a size limit and isn't constrained by `MAXSIZE`.

#### *EDITION*

Specifies the service tier of the database. For Azure Synapse Analytics use `datawarehouse`.

#### SERVICE_OBJECTIVE

Specifies the compute size (service objective). The service levels for Gen2 are measured in compute data warehouse units (cDWU), for example `DW2000c`. Gen1 service levels are measured in DWUs, for example `DW2000`. For more information about service objectives for Azure Synapse, see [Data Warehouse Units (DWUs)](https://learn.microsoft.com/en-us/azure/sql-data-warehouse/what-is-a-data-warehouse-unit-dwu-cdwu#service-level-objective). Gen1 service objectives (no longer listed) are no longer supported, you can receive an error: `Azure SQL Data Warehouse Gen1 has been deprecated in this region. Please use SQL Analytics in Azure Synapse.`

## Remarks

Use [DATABASEPROPERTYEX](https://learn.microsoft.com/en-us/sql/t-sql/functions/databasepropertyex-transact-sql) to see the database properties.

Use [ALTER DATABASE - Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql) to change the max size, or service objective values later.

Azure Synapse is set to `COMPATIBILITY_LEVEL 130` and can't be changed. For more information, see [ALTER DATABASE compatibility level](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level).

## Permissions

Required permissions:

- Server level principal login, created by the provisioning process, or
- Member of the **dbmanager** database role.

## Error handling

If the size of the database reaches `MAXSIZE`, SQL Server raises error code 40544. When this occurs, you can't insert and update data, or create new objects (such as tables, stored procedures, views, and functions). You can still read and delete data, truncate tables, drop tables and indexes, and rebuild indexes. You can then update `MAXSIZE` to a value larger than your current database size or delete some data to free storage space. There might be as much as a fifteen-minute delay before you can insert new data.

## Limitations

You must be connected to the `master` database to create a new database.

The `CREATE DATABASE` statement must be the only statement in a Transact-SQL batch.

You can't change the database collation after the database is created.
