---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/create_database_transact_sql/17_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE - Arguments

[← Syntax](<16_Syntax.md>) · [Syntax →](<18_Syntax.md>) · section 17/20 of [CREATE DATABASE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/20)** - Create database syntax for SQL Server and all SQL Database Engine platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### *database_name*

The name of the new database. This name must be unique on the SQL server and comply with the SQL Server rules for identifiers. For more information, see [Database identifiers](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers).

#### *collation_name*

Specifies the default collation for the database. Collation name can be either a Windows collation name or a SQL collation name. If not specified, the database is assigned the default collation, which is `SQL_Latin1_General_CP1_CI_AS`.

For more information about the Windows and SQL collation names, [COLLATE](https://learn.microsoft.com/en-us/sql/t-sql/statements/collations).

#### LEDGER = { ON | OFF }

When set to `ON`, it creates a ledger database, in which the integrity of all user data is protected. Only ledger tables can be created in a ledger database. The default is `OFF`. The value of the `LEDGER` option can't be changed once the database is created. For more information, see [Configure a ledger database](https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-how-to-configure-ledger-database).

## Remarks

Databases in Azure SQL Database have several default settings that are set when the database is created. For more information about these default settings, see the list of values in [DATABASEPROPERTYEX](https://learn.microsoft.com/en-us/sql/t-sql/functions/databasepropertyex-transact-sql).

> **Important**
> The `CREATE DATABASE` statement must be the only statement in a Transact-SQL batch.

The following are `CREATE DATABASE` limitations:

- Files and filegroups can't be defined.
- `WITH` options aren't supported, except for `WITH LEDGER`.

  > **Tip**
  > As workaround, use [ALTER DATABASE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql). after `CREATE DATABASE` to set database options and to add files.

## Permissions

To create a database, a login must be one of the following types of security principals:

- The server-level principal login
- The Microsoft Entra administrator for the [logical server in Azure](https://learn.microsoft.com/en-us/azure/azure-sql/database/logical-servers)
- A login that is a member of the **dbcreator** database role

## Examples

### Basic example

A basic example for creating a database.

```sql
CREATE DATABASE TestDB1;
```

### Create a ledger database

```sql
CREATE DATABASE MyLedgerDB
    WITH LEDGER = ON;
```

## Related content

- [ALTER DATABASE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql)

    :::column:::
        [SQL Server](<_index.md>)
    :::column-end:::
    :::column:::
        [SQL Database](<_index.md>)
    :::column-end:::
    :::column:::
        [SQL Managed Instance](<_index.md>)
    :::column-end:::
    :::column:::
        ***\* Azure Synapse<br />Analytics \****
    :::column-end:::

## Azure Synapse Analytics

> **Tip**
> [Microsoft Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse) is an enterprise scale relational warehouse on a data lake foundation, with a future-ready architecture, built-in AI, and new features. If you're new to data warehousing, start with Fabric Data Warehouse. Existing [dedicated SQL pool workloads can upgrade to Fabric](https://learn.microsoft.com/en-us/fabric/data-warehouse/migration-synapse-dedicated-sql-pool-warehouse) to access new capabilities across data science, real-time analytics, and reporting.
> 
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Migration Assistant for Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/migration-assistant).

## Overview

In Azure Synapse, this statement can be used with an Azure SQL Database server to create a dedicated SQL pool. With this statement, you specify the database name, collation, maximum size, edition, and service objective.

- `CREATE DATABASE` is supported for standalone dedicated SQL pools (formerly SQL DW) using Gen2 service levels.
- `CREATE DATABASE` isn't supported for dedicated SQL pools in an Azure Synapse Analytics workspace. Instead, use the Azure portal.
- `CREATE DATABASE` is supported for serverless SQL pools in Azure Synapse Analytics.
