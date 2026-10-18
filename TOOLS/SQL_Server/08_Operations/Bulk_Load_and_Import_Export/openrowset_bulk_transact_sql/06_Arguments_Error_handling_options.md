---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/06_Arguments_Error_handling_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OPENROWSET BULK (Transact-SQL) - Arguments - Error handling options

[← Arguments - Text/CSV options](<05_Arguments_Text_CSV_options.md>) · [Arguments - Data processing options →](<07_Arguments_Data_processing_options.md>) · section 6/33 of [OPENROWSET BULK (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/33)** - OPENROWSET BULK function reads data from an external data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### ERRORFILE

Specifies the file used to collect rows that have formatting errors and can't be converted to an OLE DB rowset. These rows are copied into this error file from the data file "as is."

```sql
SELECT *
FROM OPENROWSET(
    BULK '<data-file-path>',
    ERRORFILE = '<error-file-path>'
);
```

The error file is created at the start of the command execution. An error is raised if the file already exists. Additionally, a control file that has the extension `.ERROR.txt` is created. This file references each row in the error file and provides error diagnostics. After the errors are corrected, the data can be loaded.

Beginning with SQL Server 2017 (14.x), the `error_file_path` can be in Azure Blob Storage.

<a id="errorfile-data-source-name"></a>

#### ERRORFILE_DATA_SOURCE

Beginning with SQL Server 2017 (14.x), this argument is a named external data source pointing to the location of the error file that will contain errors found during the import.

```sql
CREATE EXTERNAL DATA SOURCE root
WITH (LOCATION = '<root-error-file-path>')
GO
SELECT *
FROM OPENROWSET(
    BULK '<data-file-path>',
    ERRORFILE = '<relative-error-file-path>',
    ERRORFILE_DATA_SOURCE = 'root'
);
```

For more information, see [CREATE EXTERNAL DATA SOURCE (Transact-SQL)](<../../Data_Virtualization_PolyBase/create_external_data_source_transact_sql/_index.md>).

#### MAXERRORS

Specifies the maximum number of syntax errors or nonconforming rows, as defined in the format file, which can occur before `OPENROWSET` throws an exception. Until `MAXERRORS` is reached, `OPENROWSET` ignores each bad row, not loading it, and counts the bad row as one error.

```sql
SELECT *
FROM OPENROWSET(
    BULK '<data-file-path>',
    MAXERRORS = 0
);
```

The default for *maximum_errors* is 10.

> **Note**
> `MAX_ERRORS` doesn't apply to `CHECK` constraints, or to converting **money** and **bigint** data types.
