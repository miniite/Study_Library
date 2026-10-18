---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_teradata"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-teradata"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data in Teradata

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-teradata)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use PolyBase on a SQL Server instance to query external data in Teradata. Create external tables to reference the external data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-teradata](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-teradata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article explains how to use PolyBase on a SQL Server instance to query external data in Teradata.

## Prerequisites

If you haven't installed PolyBase, see [PolyBase installation](<polybase_installation/_index.md>). The installation article explains the prerequisites.

Before creating a database scoped credential a [Master Key](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-master-key-transact-sql) must be created. 

To use PolyBase on Teradata, VC++ redistributable is needed.
 
## Configure a Teradata external data source

To query the data from a Teradata data source, you must create external tables to reference the external data. This section provides sample code to create these external tables. 

The following Transact-SQL commands are used in this section:

- [CREATE DATABASE SCOPED CREDENTIAL (Transact-SQL)](<../Security/create_database_scoped_credential_transact_sq/_index.md>)
- [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<create_external_data_source_transact_sql/_index.md>)
- [CREATE EXTERNAL TABLE (Transact-SQL)](<create_external_table_transact_sql/_index.md>)
- [CREATE STATISTICS (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-statistics-transact-sql)

1. Create a database scoped credential for accessing the Teradata source.

    ```sql
    /*  specify credentials to external data source
    *  IDENTITY: user name for external source. 
    *  SECRET: password for external source.
    */
    CREATE DATABASE SCOPED CREDENTIAL credential_name WITH IDENTITY = 'username', Secret = 'password';
    ```

   > **Important**
   > The Teradata ODBC Connector for PolyBase supports only basic authentication, not Kerberos authentication.

1. Create an external data source with [CREATE EXTERNAL DATA SOURCE](<create_external_data_source_transact_sql/_index.md>).

    ```sql
    /*  LOCATION: Location string should be of format '<vendor>://<server>[:<port>]'.
    * PUSHDOWN: specify whether computation should be pushed down to the source. ON by default.
    * CONNECTION_OPTIONS: Specify driver location
    * CREDENTIAL: the database scoped credential, created above.
    */  
    CREATE EXTERNAL DATA SOURCE external_data_source_name
    WITH (LOCATION = teradata://<server address>[:<port>],
    -- PUSHDOWN = ON | OFF,
    CREDENTIAL = credential_name);
    ```

1. Create an external table with [CREATE EXTERNAL TABLE](<create_external_table_transact_sql/_index.md>).

    ```sql
    /*
    * LOCATION: Two-part identifier indicating the database and the table name.
    * DATA_SOURCE: Data source created above.
    */
    CREATE EXTERNAL TABLE [TableC] (
      [MyKey] INT NOT NULL,
      [RandomInt] INT NOT NULL,
      [RandomFloat] DECIMAL(13, 2) NOT NULL)
    WITH (
      LOCATION = 'TD_SERVER_DB.TableC',
      DATA_SOURCE = external_data_source_name)
    ```

1. **Optional:** Create statistics on an external table.

    We recommend creating statistics on external table columns, especially the ones used for joins, filters and aggregates, for optimal query performance.

    ```sql
    CREATE STATISTICS statistics_name ON customer (C_CUSTKEY) WITH FULLSCAN; 
    ```

>**Important**
>Once you have created an external data source, you can use the [CREATE EXTERNAL TABLE](<create_external_table_transact_sql/_index.md>) command to create a queryable table over that source.

## Related content

- [PolyBase Transact-SQL reference](<polybase_t_sql_objects.md>)
- [PolyBase overview](<overview/_index.md>)
