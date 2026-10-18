---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql/24_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL) - Arguments

[← Related content](<23_Related_content.md>) · [Permissions →](<25_Permissions.md>) · section 24/33 of [CREATE EXTERNAL TABLE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 24/33)** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### *{ database_name.schema_name.table_name | schema_name.table_name | table_name }*

The one to three-part name of the table to create.

For an external table, only the table metadata along with basic statistics about the file or folder that is referenced in Azure Data Lake or Azure Blob Storage. No actual data is moved or stored when external tables are created.

> **Important**
> For best performance, if the external data source driver supports a three-part name, you should provide the three-part name.

#### \<column_definition> [ ,...*n* ]

`CREATE EXTERNAL TABLE` supports the ability to configure column name, data type, nullability, and collation. You can't use the `DEFAULT CONSTRAINT` on external tables.

The column definitions, including the data types and number of columns, must match the data in the external files. If there's a mismatch, the file rows are rejected when querying the actual data.

#### LOCATION = '*folder_or_filepath*'

Specifies the folder or the file path and file name for the actual data in Azure Data Lake or Azure Blob Storage. The location starts from the root folder. The root folder is the data location specified in the external data source. `CREATE EXTERNAL TABLE` doesn't create the path and folder.

If you specify `LOCATION` to be a folder, the query from Azure SQL Managed Instance that selects from the external table retrieves files from the folder but not all of its subfolders.

Azure SQL Managed Instance can't find files in subfolders or hidden folders. It also doesn't return files for which the file name begins with an underline (`_`) or a period (`.`).

In the following image example, if `LOCATION='/webdata/'`, a query returns rows from `mydata.txt`. It doesn't return `mydata2.txt` because it's in a subfolder, it doesn't return `mydata3.txt` because it's in a hidden folder, and it doesn't return `_hidden.txt` because it's a hidden file.

![Diagram of folders and file data for external tables.](<../../../_media/aps_polybase_folder_traversal_805119.png>)

#### DATA_SOURCE = *external_data_source_name*

Specifies the name of the external data source that contains the location of the external data. This location is in Azure Data Lake. To create an external data source, use [CREATE EXTERNAL DATA SOURCE](<../create_external_data_source_transact_sql/_index.md>).

#### FILE_FORMAT = *external_file_format_name*

Specifies the name of the external file format object that stores the file type and compression method for the external data. To create an external file format, use [CREATE EXTERNAL FILE FORMAT](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql).
