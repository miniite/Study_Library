---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_odbc_generic/03_Create_an_external_table"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data with ODBC generic types - Create an external table

[← Create dependent objects in SQL Server](<02_Create_dependent_objects_in_SQL_Se.md>) · [overview ↑](<_index.md>) · section 3/3 of [Configure PolyBase to access external data with ODBC generic types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - PolyBase in SQL Server allows you to connect to compatible data sources through the ODBC connector. Install the ODBC driver and create external tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Once you have created the dependent objects, you can create an external table using T-SQL.

The following Transact-SQL commands are used in this section:

- [CREATE EXTERNAL TABLE](<../create_external_table_transact_sql/_index.md>)
- [CREATE STATISTICS](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-statistics-transact-sql)

1. Create one or more external tables.

   Create an external table. You need to reference the external data source created previously using the `DATA_SOURCE` argument and specify the source table as the `LOCATION`. You don't need to reference all columns but you need to ensure that the types are correctly mapped.

   ```sql
   CREATE EXTERNAL TABLE [<your_table_name>]
   (
       [<col1_name>] DECIMAL (38) NOT NULL,
       [<col2_name>] DECIMAL (38) NOT NULL,
       [<col3_name>] CHAR COLLATE Latin1_General_BIN NOT NULL
   )
   WITH (
       DATA_SOURCE = [<external_data_source_name>],
       LOCATION = '<sap_table_name>'
   );
   ```

   > **Note**
   > Note you can reuse the dependent objects for all external tables using this external data source.

1. **Optional:** Create statistics on an external table.

    For optimal query performance, we recommend creating statistics on external table columns especially the ones used for joins, filters, and aggregates.

    ```sql
    CREATE STATISTICS statistics_name ON contact(FirstName) WITH FULLSCAN;
    ```

## Related content

- [PolyBase overview](<../overview/_index.md>)
- [PolyBase Transact-SQL reference](<../polybase_t_sql_objects.md>)
