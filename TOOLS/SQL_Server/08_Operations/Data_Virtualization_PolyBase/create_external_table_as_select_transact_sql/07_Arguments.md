---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_as_select_transact_sql/07_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL) - Arguments

[← Related content](<06_Related_content.md>) · [Permissions →](<08_Permissions.md>) · section 7/12 of [CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - CREATE EXTERNAL TABLE AS SELECT (CETAS) creates an external table and then exports, in parallel, the results of a T-SQL SELECT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### [ [ *database_name* . [ *schema_name* ] . ] | *schema_name* . ] *table_name*

The one to three-part name of the table to create. For an external table, only the table metadata is stored. No actual data is moved or stored.

#### LOCATION = *'path_to_folder'*

Specifies where to write the results of the SELECT statement on the external data source. The root folder is the data location specified in the external data source. LOCATION must point to a folder and have a trailing `/`. Example: `aggregated_data/`.

The destination folder for the CETAS must be empty. If the path and folder do not already exist, they are created automatically.

#### DATA_SOURCE = *external_data_source_name*

Specifies the name of the external data source object that contains the location where the external data will be stored. To create an external data source, use [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<../create_external_data_source_transact_sql/_index.md>).

#### FILE_FORMAT = *external_file_format_name*

Specifies the name of the external file format object that contains the format for the external data file. To create an external file format, use [CREATE EXTERNAL FILE FORMAT (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql). Only external file formats with FORMAT_TYPE=PARQUET and FORMAT_TYPE=DELIMITEDTEXT are currently supported. GZip compression for DELIMITEDTEXT format is not supported.

#### [, PARTITION ( column name [ , ...n ] ) ]

Partitions the output data into multiple parquet file paths. Partitioning happens per given columns (`column_name`), matching the wildcards (*) in the LOCATION to respective partitioning column. Number of columns in the PARTITION part must match the number of wildcards in the LOCATION. There must be at least one column that is not used for partitioning.

#### WITH *<common_table_expression>*

Specifies a temporary named result set, known as a common table expression (CTE). For more information, see [WITH common_table_expression (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql).

#### SELECT <select_criteria>

Populates the new table with the results from a SELECT statement. *select_criteria* is the body of the SELECT statement that determines which data to copy to the new table. For information about SELECT statements, see [SELECT (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql).

> **Note**
> ORDER BY clause in SELECT is not supported for CETAS.
