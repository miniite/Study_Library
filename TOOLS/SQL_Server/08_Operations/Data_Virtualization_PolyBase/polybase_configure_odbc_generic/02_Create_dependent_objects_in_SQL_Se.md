---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_odbc_generic/02_Create_dependent_objects_in_SQL_Se"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data with ODBC generic types - Create dependent objects in SQL Server

[← Prerequisites + Install the ODBC driver](<01_Prerequisites_Install_the_ODBC_dri.md>) · [Create an external table →](<03_Create_an_external_table.md>) · section 2/3 of [Configure PolyBase to access external data with ODBC generic types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - PolyBase in SQL Server allows you to connect to compatible data sources through the ODBC connector. Install the ODBC driver and create external tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use the ODBC data source, you must first create a few objects to complete the configuration.

The following Transact-SQL commands are used in this section:

- [CREATE DATABASE SCOPED CREDENTIAL](<../../Security/create_database_scoped_credential_transact_sq/_index.md>)
- [CREATE EXTERNAL DATA SOURCE](<../create_external_data_source_transact_sql/_index.md>)

1. Create a database scoped credential for accessing the ODBC source.

    ```sql
    CREATE DATABASE SCOPED CREDENTIAL [<credential_name>]
        WITH IDENTITY = '<username>', SECRET = '<password>';
    ```

    For example, the following example creates a credential named `credential_name`, with an identity of `username`. Replace `<password>` with a complex password.

    ```sql
    CREATE DATABASE SCOPED CREDENTIAL credential_name
        WITH IDENTITY = 'username', SECRET = '<password>';
    ```

1. Create an external data source with [CREATE EXTERNAL DATA SOURCE](<../create_external_data_source_transact_sql/_index.md>).

    ```sql
    CREATE EXTERNAL DATA SOURCE [<external_data_source_name>]
    WITH (
        LOCATION = 'odbc://<ODBC server address>[:<port>]',
        CONNECTION_OPTIONS = 'Driver={<Name of installed driver>};
            ServerNode = <name of server  address>:<Port>',
        -- PUSHDOWN = [ON] | OFF,
        CREDENTIAL = [<credential_name>]
    );
    ```

    The following example creates an external data source:

    - Named `external_data_source_name`
    - Located at the ODBC `SERVERNAME` and port `4444`
    - Connecting with `CData ODBC Driver For SAP 2015` - This is the driver created under [Install the ODBC driver](#install-the-odbc-driver)
    - On `ServerNode` `sap_server_node` port `5555`
    - Configured for processing pushed down to the server (`PUSHDOWN = ON`)
    - Using the `credential_name` credential

    ```sql
    CREATE EXTERNAL DATA SOURCE external_data_source_name
    WITH (
        LOCATION = 'odbc://SERVERNAME:4444',
        PUSHDOWN = ON,
        CONNECTION_OPTIONS = 'Driver={CData ODBC Driver For SAP 2015};
            ServerNode = sap_server_node:5555',
        CREDENTIAL = credential_name
    );
    ```
