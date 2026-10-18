---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_sql_server"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data in SQL Server

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use PolyBase on a SQL Server instance to query external data in another SQL Server instance. Create external tables to reference external data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article explains how to use PolyBase on a SQL Server instance to query external data in another SQL Server instance.

## Prerequisites

If you haven't installed PolyBase, see [PolyBase installation](<polybase_installation/_index.md>). The installation article explains the prerequisites. Once installed, also be sure to [enable PolyBase](<polybase_installation/_index.md>).

The SQL Server external data source uses SQL Authentication.

Before creating a database scoped credential a [Master Key](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-master-key-transact-sql) must be created. 

## Configure a SQL Server external data source

To query the data from a SQL Server data source, you must create external tables to reference the external data. This section provides sample code to create these external tables.
 
For optimal query performance, create statistics on external table columns, especially for the ones used for joins, filters, and aggregates.

The following Transact-SQL commands are used in this section:

- [CREATE DATABASE SCOPED CREDENTIAL (Transact-SQL)](<../Security/create_database_scoped_credential_transact_sq/_index.md>)
- [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<create_external_data_source_transact_sql/_index.md>)
- [CREATE EXTERNAL TABLE (Transact-SQL)](<create_external_table_transact_sql/_index.md>)
- [CREATE STATISTICS (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-statistics-transact-sql)

1. Create a database scoped credential for accessing the SQL Server source. The following example creates a credential to the external data source with `IDENTITY = 'username'` and `SECRET = 'password'`.

    ```sql
    CREATE DATABASE SCOPED CREDENTIAL SqlServerCredentials
    WITH IDENTITY = 'username', SECRET = 'password';
    ```
   >**Important**
   >The SQL ODBC Connector for PolyBase only supports basic authentication, not Kerberos authentication.

1. Create an external data source with [CREATE EXTERNAL DATA SOURCE](<create_external_data_source_transact_sql/_index.md>). The following example:

   - Creates an external data source named `SQLServerInstance`.
   - Identifies the external data source (`LOCATION = '<vendor>://<server>[:<port>]'`). In the example it points to a default instance of SQL Server.
   - Identifies whether computation should be pushed to the source (`PUSHDOWN`). `PUSHDOWN` is `ON` by default.

   Finally, the example uses the credential created previously.

    ```sql
    CREATE EXTERNAL DATA SOURCE SQLServerInstance
        WITH ( LOCATION = 'sqlserver://SqlServer',
        PUSHDOWN = ON,
        CREDENTIAL = SQLServerCredentials);
    ```

1. Create the external table with [CREATE EXTERNAL TABLE](<create_external_table_transact_sql/_index.md>) The statement requires collation and the location requires three-part notation (`<database>.<schema>.<table>`).

    ```sql
    CREATE EXTERNAL TABLE DatabasesExternal (
        name VARCHAR(128) COLLATE SQL_Latin1_General_CP1_CI_AS)
      WITH (LOCATION = 'master.sys.databases',
      DATA_SOURCE = SQLServerInstance);
    ```

1. Optionally, create statistics on an external table.

  For optimal query performance, create statistics on external table columns, especially the ones used for joins filters and aggregates.

  ```sql
    CREATE STATISTICS statistics_name ON customer (C_CUSTKEY)
    WITH FULLSCAN;
  ```

>**Important**
>Once you have created an external data source, you can use the [CREATE EXTERNAL TABLE](<create_external_table_transact_sql/_index.md>) command to create a queryable table over that source.

## SQL Server connector compatible types

You can also utilize the SQL Server (sqlserver://) connector to access Azure SQL Database. To accomplish this task, follow the same steps listed previously. Make sure the database scoped credential, server address, port, and location string correlate to that of the Azure SQL Database data source you want to connect to.

## Related content

- [PolyBase Transact-SQL reference](<polybase_t_sql_objects.md>)
- [PolyBase overview](<overview/_index.md>)
