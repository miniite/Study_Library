---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_data_source_transact_sql/43_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL DATA SOURCE (Transact-SQL) - Examples

[← Arguments](<42_Arguments.md>) · [Related content →](<44_Related_content.md>) · section 43/45 of [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 43/45)** - CREATE EXTERNAL DATA SOURCE creates an external data source used to establish connectivity and data virtualization from SQL Server and Azure SQL platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-data-source-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. Query external data with OPENROWSET or an external table

1. Create the external data source.

   ```sql
   --Create external data source pointing to the file path, and referencing database-scoped credential:
   CREATE EXTERNAL DATA SOURCE MyPrivateExternalDataSource
   WITH (
       LOCATION = 'https://pandemicdatalake.blob.core.windows.net/public/curated/covid-19/bing_covid-19_data/latest'
   );
   ```

1. Query parquet data file in the external data source using the OPENROWSET T-SQL syntax, relying on schema inference to quickly explore data without knowing the schema.

   ```sql
   --Query data with OPENROWSET, relying on schema inference.
   SELECT TOP 10 *
   FROM OPENROWSET (
       BULK 'bing_covid-19_data.parquet',
       DATA_SOURCE = 'MyPrivateExternalDataSource'
   );
   ```

1. Or, query data using OPENROWSET the WITH clause, instead of relying on schema inference, which might query execution cost.

   ```sql
   --Or, query data using the WITH clause on a CSV, where schema inference is not supported
   SELECT TOP 10 id,
       updated,
       confirmed,
       confirmed_change
   FROM OPENROWSET (
       BULK 'bing_covid-19_data.csv', DATA_SOURCE = 'MyPrivateExternalDataSource'
       FIRSTROW = 2
   ) WITH (
       id INT,
       updated DATE,
       confirmed INT,
       confirmed_change INT
   ) AS filerows;
   ```
