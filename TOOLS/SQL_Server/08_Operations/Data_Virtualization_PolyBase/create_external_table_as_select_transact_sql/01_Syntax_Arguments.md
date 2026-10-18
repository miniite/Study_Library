---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_as_select_transact_sql/01_Syntax_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL) - Syntax + Arguments

[← overview](<_index.md>) · [Permissions →](<02_Permissions.md>) · section 1/12 of [CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/12)** - CREATE EXTERNAL TABLE AS SELECT (CETAS) creates an external table and then exports, in parallel, the results of a T-SQL SELECT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```syntaxsql
CREATE EXTERNAL TABLE { [ [ database_name . [ schema_name ] . ] | schema_name . ] table_name }
    [ (column_name [ , ...n ] ) ]
    WITH (
        LOCATION = 'hdfs_folder' | '<prefix>://<path>[:<port>]' ,
        DATA_SOURCE = external_data_source_name ,
        FILE_FORMAT = external_file_format_name
        [ , <reject_options> [ , ...n ] ]
    )
    AS <select_statement>
[;]

<reject_options> ::=
{
    | REJECT_TYPE = value | percentage
    | REJECT_VALUE = reject_value
    | REJECT_SAMPLE_VALUE = reject_sample_value
}

<select_statement> ::=
    [ WITH <common_table_expression> [ , ...n ] ]
    SELECT <select_criteria>
```

#### [ [ *database_name* . [ *schema_name* ] . ] | *schema_name* . ] *table_name*

The one- to three-part name of the table to create in the database. For an external table, relational database stores only the table metadata.

#### [ ( column_name [ ,...n ] ) ]

The name of a table column.

#### LOCATION

**Applies to:** Azure Synapse Analytics

'*hdfs_folder*'**  
Specifies where to write the results of the SELECT statement on the external data source. The location is a folder name and can optionally include a path that's relative to the root folder of the Hadoop cluster or Blob storage. PolyBase creates the path and folder if it doesn't already exist.

The external files are written to `hdfs_folder` and named `QueryID_date_time_ID.format`, where `ID` is an incremental identifier and `format` is the exported data format. An example is `QID776_20160130_182739_0.orc`.

LOCATION must point to a folder and have a trailing `/`, for example: `aggregated_data/`.

**Applies to:** SQL Server 2022 (16.x) and later

`prefix://path[:port]` provides the connectivity protocol (prefix), path, and optionally the port, to the external data source, where the result of the SELECT statement will be written.

If the destination is S3-compatible object storage, a bucket must first exist, but PolyBase can create subfolders if necessary. SQL Server 2022 (16.x) supports Azure Data Lake Storage Gen2, Azure Storage Account V2, and S3-compatible object storage. ORC files aren't currently supported.

#### DATA_SOURCE = *external_data_source_name*

Specifies the name of the external data source object that contains the location where the external data is stored or will be stored. The location is either a Hadoop cluster or an Azure Blob storage. To create an external data source, use [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<../create_external_data_source_transact_sql/_index.md>).

#### FILE_FORMAT = *external_file_format_name*

Specifies the name of the external file format object that contains the format for the external data file. To create an external file format, use [CREATE EXTERNAL FILE FORMAT (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql).

#### REJECT options

REJECT options don't apply at the time this `CREATE EXTERNAL TABLE AS SELECT` statement is run. Instead, they're specified here so that the database can use them at a later time when it imports data from the external table. Later, when the CREATE TABLE AS SELECT statement selects data from the external table, the database will use the reject options to determine the number or percentage of rows that can fail to import before it stops the import.

- **REJECT_VALUE = *reject_value***

  Specifies the value or the percentage of rows that can fail to import before the database halts the import.

- **REJECT_TYPE = value | percentage**

  Clarifies whether the REJECT_VALUE option is a literal value or a percentage.

  - **value**

    Used if REJECT_VALUE is a literal value, not a percentage. The database stops importing rows from the external data file when the number of failed rows exceeds *reject_value*.

    For example, if `REJECT_VALUE = 5` and `REJECT_TYPE = value`, the database stops importing rows after five rows have failed to import.

  - **percentage**

    Used if REJECT_VALUE is a percentage, not a literal value. The database stops importing rows from the external data file when the *percentage* of failed rows exceeds *reject_value*. The percentage of failed rows is calculated at intervals. Only valid in dedicated SQL pools when `TYPE=HADOOP`.

- **REJECT_SAMPLE_VALUE = *reject_sample_value***

  Required when `REJECT_TYPE = percentage`. Specifies the number of rows to attempt to import before the database recalculates the percentage of failed rows. 

  For example, if REJECT_SAMPLE_VALUE = 1000, the database will calculate the percentage of failed rows after it has attempted to import 1000 rows from the external data file. If the percentage of failed rows is less than *reject_value*, the database attempts to load another 1,000 rows. The database continues to recalculate the percentage of failed rows after it attempts to import each additional 1,000 rows.

  > **Note**
  > Because the database computes the percentage of failed rows at intervals, the actual percentage of failed rows can exceed *reject_value*.

  **Example:**

  This example shows how the three REJECT options interact with each other. For example, if `REJECT_TYPE = percentage, REJECT_VALUE = 30, REJECT_SAMPLE_VALUE = 100`, the following scenario could occur:

  - The database attempts to load the first 100 rows, of which 25 fail and 75 succeed.
  - The percent of failed rows is calculated as 25%, which is less than the reject value of 30%. So, there's no need to halt the load.
  - The database attempts to load the next 100 rows. This time, 25 succeed and 75 fail.
  - The percent of failed rows is recalculated as 50%. The percentage of failed rows has exceeded the 30% reject value.
  - The load fails with 50% failed rows after attempting to load 200 rows, which is larger than the specified 30% limit.

#### WITH *common_table_expression*

Specifies a temporary named result set, known as a common table expression (CTE). For more information, see [WITH common_table_expression (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql)

#### SELECT <select_criteria>

Populates the new table with the results from a SELECT statement. *select_criteria* is the body of the SELECT statement that determines which data to copy to the new table. For information about SELECT statements, see [SELECT (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql).

> **Note**
> ORDER BY clause in SELECT has no effect on CETAS.

**Column options**

- **column_name [ ,...n ]**

  Column names do not allow the column options mentioned in CREATE TABLE. Instead, you can provide an optional list of one or more column names for the new table. The columns in the new table use the names you specify. When you specify column names, the number of columns in the column list must match the number of columns in the select results. If you don't specify any column names, the new target table uses the column names in the select statement results.

  You can't specify any other column options such as data types, collation, or nullability. Each of these attributes is derived from the results of the SELECT statement. However, you can use the SELECT statement to change the attributes. For an example, see [Use CETAS to change column attributes](#c-use-cetas-to-change-column-attributes).
