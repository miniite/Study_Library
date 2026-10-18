---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql/18_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL) - Arguments

[← Syntax](<17_Syntax.md>) · [Permissions →](<19_Permissions.md>) · section 18/33 of [CREATE EXTERNAL TABLE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/33)** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### *{ database_name.schema_name.table_name | schema_name.table_name | table_name }*

The one to three-part name of the table to create.

For an external table, only the table metadata along with basic statistics about the file or folder that is referenced in Azure Data Lake, Hadoop, or Azure Blob Storage. No actual data is moved or stored when external tables are created.

> **Important**
> For best performance, if the external data source driver supports a three-part name, you should provide the three-part name.

#### \<column_definition> [ ,...*n* ]

`CREATE EXTERNAL TABLE` supports the ability to configure column name, data type, nullability, and collation. You can't use the `DEFAULT CONSTRAINT` on external tables.

> **Note**
> The data types **text**, **ntext**, and **xml** aren't supported data types for columns in external tables for Synapse Analytics.

- When reading delimited files, the column definitions, including the data types and number of columns, must match the data in the external files. If there's a mismatch, the file rows are rejected when querying the actual data.
- When reading from Parquet files, you can specify only the columns you want to read and skip the rest.

#### LOCATION = '*folder_or_filepath*'

Specifies the folder or the file path and file name for the actual data in Azure Data Lake, Hadoop, or Azure Blob Storage. The location starts from the root folder. The root folder is the data location specified in the external data source. The [CREATE EXTERNAL TABLE AS SELECT (CETAS)](<../create_external_table_as_select_transact_sql/_index.md>) statement creates the path and folder if it doesn't exist. `CREATE EXTERNAL TABLE` doesn't create the path and folder.

If you specify `LOCATION` to be a folder, a PolyBase query that selects from the external table retrieves files from the folder and all of its subfolders. Just like Hadoop, PolyBase doesn't return hidden folders. It also doesn't return files for which the file name begins with an underline (`_`) or a period (`.`).

In the following image example, if `LOCATION='/webdata/'`, a PolyBase query returns rows from `mydata.txt` and `mydata2.txt`. It doesn't return `mydata3.txt` because it's in a subfolder of a hidden folder, and it doesn't return `_hidden.txt` because it's a hidden file.

![Diagram of folders and file data for external tables.](<../../../_media/aps_polybase_folder_traversal_805119.png>)

Unlike Hadoop external tables, native external tables don't return subfolders unless you specify `/**` at the end of path. In this example, if `LOCATION='/webdata/'`, a serverless SQL pool query returns rows from `mydata.txt`. It doesn't return `mydata2.txt` and `mydata3.txt` because they're located in a subfolder. Hadoop tables return all files within any subfolder.

Both Hadoop and native external tables skip the files with the names that begin with an underline (`_`) or a period (`.`).

#### DATA_SOURCE = *external_data_source_name*

Specifies the name of the external data source that contains the location of the external data. This location is in Azure Data Lake. To create an external data source, use [CREATE EXTERNAL DATA SOURCE](<../create_external_data_source_transact_sql/_index.md>).

#### FILE_FORMAT = *external_file_format_name*

Specifies the name of the external file format object that stores the file type and compression method for the external data. To create an external file format, use [CREATE EXTERNAL FILE FORMAT](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql).

#### TABLE_OPTIONS

Specifies the set of options that describe how to read the underlying files. Currently, the only available is `{"READ_OPTIONS":["ALLOW_INCONSISTENT_READS"]}`, which instructs the external table to ignore the updates that are made on the underlying files, even if this might cause some inconsistent read operations. Use this option only in special cases where you have frequently appended files. This option is available in serverless SQL pool for CSV format.

#### REJECT options

Reject options are in preview for serverless SQL pools in Azure Synapse Analytics.

This option can be used only with external data sources where `TYPE = HADOOP`.

You can specify the reject parameters that determine how PolyBase handles *dirty* records it retrieves from the external data source. A data record is considered 'dirty' if it actual data types or the number of columns don't match the column definitions of the external table.

When you don't specify or change reject values, PolyBase uses default values. This information about the reject parameters is stored as additional metadata when you create an external table with `CREATE EXTERNAL TABLE` statement. When a future `SELECT` statement or `SELECT INTO SELECT` statement selects data from the external table, PolyBase uses the reject options to determine the number or percentage of rows that can be rejected before the actual query fails. The query returns (partial) results until the reject threshold is exceeded. It then fails with the appropriate error message.

The `PARSER_VERSION` format option is only supported in serverless SQL pools.

#### REJECT_TYPE = { value | percentage }

Clarifies whether the `REJECT_VALUE` option is specified as a literal value or a percentage.

- **value**

  `REJECT_VALUE` is a literal value, not a percentage. The PolyBase query fails when the number of rejected rows exceeds *reject_value*.

  The query fails when the number of rejected rows exceeds *reject_value*. For example, if `REJECT_VALUE = 5` and `REJECT_TYPE = value`, the PolyBase `SELECT` query fails after five rows are rejected.

- **percentage**

  `REJECT_VALUE` is a percentage, not a literal value. A PolyBase query fails when the *percentage* of failed rows exceeds *reject_value*. The percentage of failed rows is calculated at intervals.

  - For `REJECT_TYPE = value`, *reject_value* must be an integer between 0 and 2,147,483,647.
  - For `REJECT_TYPE = percentage`, *reject_value* must be a float between 0 and 100. Percentage is only valid for dedicated SQL pools where `TYPE = HADOOP`.

#### REJECT_SAMPLE_VALUE = *reject_sample_value*

This attribute is required when you specify `REJECT_TYPE = percentage`. It determines the number of rows to attempt to retrieve before the PolyBase recalculates the percentage of rejected rows.

The *reject_sample_value* parameter must be an integer between 0 and 2,147,483,647.

For example, if `REJECT_SAMPLE_VALUE = 1000`, PolyBase calculates the percentage of failed rows after it has attempted to import 1,000 rows from the external data file. If the percentage of failed rows is less than *reject_value*, PolyBase attempts to retrieve another 1,000 rows. It continues to recalculate the percentage of failed rows after it attempts to import each additional 1,000 rows.

> **Note**
> Since PolyBase computes the percentage of failed rows at intervals, the actual percentage of failed rows can exceed *reject_value*.

**Example**

This example shows how the three `REJECT` options interact with each other. For example, if `REJECT_TYPE = percentage`, `REJECT_VALUE = 30`, and `REJECT_SAMPLE_VALUE = 100`, the following scenario could occur:

- PolyBase attempts to retrieve the first 100 rows; 25 fail and 75 succeed.
- Percent of failed rows is calculated as 25%, which is less than the reject value of 30%. As a result, PolyBase continues retrieving data from the external data source.
- PolyBase attempts to load the next 100 rows; this time 25 rows succeed and 75 rows fail.
- Percent of failed rows is recalculated as 50%. The percentage of failed rows has exceeded the 30% reject value.
- The PolyBase query fails with 50% rejected rows after attempting to return the first 200 rows. Matching rows are returned before the PolyBase query detects the reject threshold has been exceeded.

#### REJECTED_ROW_LOCATION = *directory location*

Specifies the directory within the External Data Source that the rejected rows and the corresponding error file should be written.

If the specified path doesn't exist, it's created. A child directory is created with the name `_rejectedrows`. The `_` character ensures that the directory is escaped for other data processing unless explicitly named in the location parameter.

- In serverless SQL pools, the path is `YearMonthDay_HourMinuteSecond_StatementID`. You can use `statementID` to correlate folder with query that generated it.
- In dedicated SQL pools, the path created is based on the time of load submission in the format `YearMonthDay -HourMinuteSecond`, for example `20180330-173205`.

In this folder, two types of files are written, the `_reason` file and the data file.

For more information, see [CREATE EXTERNAL DATA SOURCE](<../create_external_data_source_transact_sql/_index.md>).

The reason files and the data files both have the queryID associated with the CTAS statement. Because the data and the reason are in separate files, corresponding files have a matching suffix.

In serverless SQL pools, the `error.json` file contains a JSON array with encountered errors related to rejected rows. Each element representing error contains following attributes:

| Attribute | Description |
| --- | --- |
| `Error` | Reason why row is rejected. |
| `Row` | Rejected row ordinal number in file. |
| `Column` | Rejected column ordinal number. |
| `Value` | Rejected column value. If the value is larger than 100 characters, only the first 100 characters are displayed. |
| `File` | Path to file that row belongs to. |
