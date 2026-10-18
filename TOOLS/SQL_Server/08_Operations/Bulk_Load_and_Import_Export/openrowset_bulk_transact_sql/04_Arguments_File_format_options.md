---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/04_Arguments_File_format_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OPENROWSET BULK (Transact-SQL) - Arguments - File format options

[← Arguments - BULK](<03_Arguments_BULK.md>) · [Arguments - Text/CSV options →](<05_Arguments_Text_CSV_options.md>) · section 4/33 of [OPENROWSET BULK (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/33)** - OPENROWSET BULK function reads data from an external data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### CODEPAGE

Specifies the code page of the data in the data file. `CODEPAGE` is relevant only if the data contains **char**, **varchar**, or **text** columns with character values more than 127 or less than 32. The valid values are `ACP`, `OEM`, `RAW`, or a specific code page:

| CODEPAGE value | Description |
| --- | --- |
| `ACP` | Converts columns of **char**, **varchar**, or **text** data type from the ANSI/Microsoft Windows code page (ISO 1252) to the SQL Server code page. |
| `OEM` (default) | Converts columns of **char**, **varchar**, or **text** data type from the system OEM code page to the SQL Server code page. |
| `RAW` | No conversion occurs from one code page to another. This is the fastest option. |
| Integer | Indicates the source code page on which the character data in the data file is encoded; for example, 850. |

> **Important**
>  Versions before SQL Server 2016 (13.x) don't support code page 65001 (UTF-8 encoding).
> `CODEPAGE` isn't a supported option on Linux.

> **Note**
> We recommend that you specify a collation name for each column in a format file, except when you want the 65001 option to have priority over the collation/code page specification.

#### DATAFILETYPE

Specifies that `OPENROWSET(BULK)` should read single-byte (ASCII, UTF8) or multibyte (UTF16) file content. The valid values are **char** and **widechar**:

| `DATAFILETYPE` value | All data represented in: |
|------------------------|------------------------------|
| **char** (default) | Character format.<br /><br />For more information, see [Use Character Format to Import or Export Data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-character-format-to-import-or-export-data-sql-server).|
| **widechar** | Unicode characters.<br /><br />For more information, see [Use Unicode Character Format to Import or Export Data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-unicode-character-format-to-import-or-export-data-sql-server).|

#### FORMAT

Specifies the format of the referenced file, for example:

```sql
SELECT *
FROM OPENROWSET(BULK N'<data-file-path>',
                FORMAT='CSV') AS cars;
```

The valid values are  'CSV' (comma separated values file compliant to the [RFC 4180](https://datatracker.ietf.org/doc/html/rfc4180) standard), 'PARQUET', 'DELTA' (version 1.0), and 'JSONL', depending on version:

| Version | CSV | PARQUET | DELTA | JSONL |
|---|---|---|---|---|
| SQL Server 2017 (14.x), SQL Server 2019 (15.x) | Yes | No | No | No |
| SQL Server 2022 (16.x) and later versions | Yes | Yes | Yes | No |
| Azure SQL Database | Yes | Yes | Yes | No |
| Azure SQL Managed Instance | Yes | Yes | Yes | No |
| Serverless SQL pool in Azure Synapse Analytics | Yes | Yes | Yes | No |
| Microsoft Fabric Warehouse in Microsoft Fabric and SQL analytics endpoint in Microsoft Fabric | Yes | Yes | No | Yes |
| SQL database in Microsoft Fabric | Yes | Yes | No | No | 

> **Important**
> The `OPENROWSET` function can read only **newline-delimited** JSON format.
> The newline character must be used as a separator between JSON documents, and can't be placed in the middle of a JSON document.

You don't need to specify the `FORMAT` option if the file extension in the path ends with `.csv`, `.tsv`, `.parquet`, `.parq`, `.jsonl`, `.ldjson`, or `.ndjson`. For example, the `OPENROWSET(BULK)` function knows that the format is parquet based on the extension in the following example:

```sql
SELECT *
FROM OPENROWSET(
    BULK 'https://pandemicdatalake.blob.core.windows.net/public/curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.parquet'
);
```

If the file path doesn't end with one of these extensions, you need to specify a `FORMAT`, for example:

```sql
SELECT TOP 10 *
FROM OPENROWSET(
      BULK 'abfss://nyctlc@azureopendatastorage.blob.core.windows.net/yellow/**',
      FORMAT='PARQUET'
)
```

#### FORMATFILE

Specifies the full path of a format file. SQL Server supports two types of format files: XML and non-XML.

```sql
SELECT TOP 10 *
FROM OPENROWSET(
      BULK 'D:\XChange\test-csv.csv',
      FORMATFILE= 'D:\XChange\test-format-file.xml'
)
```

You need a format file to define column types in the result set. The only exception is when you specify `SINGLE_CLOB`, `SINGLE_BLOB`, or `SINGLE_NCLOB`; in this case, you don't need a format file.

For more information about format files, see [Use a format file to bulk import data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-bulk-import-data-sql-server).

Starting with SQL Server 2017 (14.x), the `format_file_path` can be in Azure Blob Storage. For examples, see [Examples of bulk access to data in Azure Blob Storage](<../examples_of_bulk_access_to_data_in_azure_blob.md>).

#### FORMATFILE_DATA_SOURCE 

`FORMATFILE_DATA_SOURCE` defines the root location of the format file path. By using this data source, you can use relative paths in the `FORMATFILE` option.

```sql
CREATE EXTERNAL DATA SOURCE root
WITH (LOCATION = '//pandemicdatalake/public/curated')
GO
SELECT *
FROM OPENROWSET(
    BULK '//pandemicdatalake/public/curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
    FORMATFILE = 'covid-19/bing_covid-19_data/latest/bing_covid-19_data.fmt',
    FORMATFILE_DATA_SOURCE = 'root'
);
```

Create the format file data source with [CREATE EXTERNAL DATA SOURCE](<../../Data_Virtualization_PolyBase/create_external_data_source_transact_sql/_index.md>).
In addition to the root location, it can define a custom credential to access the files in that location.
