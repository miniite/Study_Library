---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/05_Arguments_Text_CSV_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OPENROWSET BULK (Transact-SQL) - Arguments - Text/CSV options

[← Arguments - File format options](<04_Arguments_File_format_options.md>) · [Arguments - Error handling options →](<06_Arguments_Error_handling_options.md>) · section 5/33 of [OPENROWSET BULK (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/33)** - OPENROWSET BULK function reads data from an external data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### ROWTERMINATOR

Specifies the row terminator to be used for **char** and **widechar** data files, for example:

```sql
SELECT *
FROM OPENROWSET(
    BULK '<data-file-path>',
    ROWTERMINATOR = '\n'
);
```

The default row terminator is `\r\n` (newline character). For more information, see [Specify field and row terminators](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/specify-field-and-row-terminators-sql-server).

#### FIELDTERMINATOR

Specifies the field terminator to be used for **char** and **widechar** data files, for example:

```sql
SELECT *
FROM OPENROWSET(
    BULK '<data-file-path>',
    FIELDTERMINATOR = '\t'
);
```

The default field terminator is `,` (comma). For more information, see [Specify Field and Row Terminators](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/specify-field-and-row-terminators-sql-server). For example, to read tab-delimited data from a file:

<a id="fieldquote--field_quote"></a>

#### FIELDQUOTE

Beginning with SQL Server 2017 (14.x), this argument specifies a character that is used as the quote character in the CSV file, like in the following New York example:

```csv
Empire State Building,40.748817,-73.985428,"20 W 34th St, New York, NY 10118","\icons\sol.png"
Statue of Liberty,40.689247,-74.044502,"Liberty Island, New York, NY 10004","\icons\sol.png"
```

Only a single character can be specified as the value for this option. If not specified, the quote character (`"`) is used as the quote character as defined in the [RFC 4180](https://datatracker.ietf.org/doc/html/rfc4180) standard. The `FIELDTERMINATOR` character (for example, a comma) can be placed within the field quotes and it will be considered as a regular character in the cell wrapped with the `FIELDQUOTE` characters. 

For example, in order to read the previous New York sample CSV dataset, use `FIELDQUOTE = '"'`. The address field's values will be retained as a single value, not split into multiple values by the commas within the `"` (quote) characters.

```sql
SELECT *
FROM OPENROWSET(
    BULK '<data-file-path>',
    FIELDQUOTE = '"'
);
```

#### PARSER_VERSION

**Applies to:** Fabric Data Warehouse only

Specifies parser version to be used when reading files. Currently supported `CSV` parser versions are 1.0 and 2.0:
- PARSER_VERSION = '1.0'
- PARSER_VERSION = '2.0'

```sql
SELECT TOP 10 *
FROM OPENROWSET(
      BULK 'abfss://nyctlc@azureopendatastorage.blob.core.windows.net/yellow/**',
      FORMAT='CSV',
      PARSER_VERSION = '2.0'
)
```

CSV parser version 2.0 is the default implementation optimized for performance, but it does not support all legacy options and encodings available in version 1.0. When using OPENROWSET, Fabric Data Warehouse automatically falls back to version 1.0 if you use the options supported only in that version, even when the version is not explicitly specified. In some cases, you may need to explictly specify the version 1.0 to resolve errors caused by unsupported features reported by parser version 2.0.

CSV parser version 1.0 specifics:

- Following options aren't supported: HEADER_ROW.
- Default terminators are `\r\n`, `\n` and `\r`. 
- If you specify `\n` (newline) as the row terminator, it is automatically prefixed with a `\r` (carriage return) character, which results in a row terminator of `\r\n`.

CSV parser version 2.0 specifics:

- Not all data types are supported.
- Maximum character column length is 8000.
- Maximum row size limit is 8 MB.
- Following options aren't supported: `DATA_COMPRESSION`.
- Quoted empty string ("") is interpreted as empty string.
- DATEFORMAT SET option isn't honored.
- Supported format for **date** data type: `YYYY-MM-DD`
- Supported format for **time** data type: `HH:MM:SS[.fractional seconds]`
- Supported format for **datetime2** data type: `YYYY-MM-DD HH:MM:SS[.fractional seconds]`
- Default terminators are `\r\n` and `\n`.

#### ESCAPE_CHAR

Specifies the character in the file that is used to escape itself and all delimiter values in the file, for example:

```csv
Place,Address,Icon
Empire State Building,20 W 34th St\, New York\, NY 10118,\\icons\\sol.png
Statue of Liberty,Liberty Island\, New York\, NY 10004,\\icons\\sol.png
```

If the escape character is followed by a value other than itself, or any of the delimiter values, the escape character is dropped when reading the value. 

The `ESCAPECHAR` parameter is applied regardless of whether the `FIELDQUOTE` is or isn't enabled. It won't be used to escape the quoting character. The quoting character must be escaped with another quoting character. The quoting character can appear within column value only if value is encapsulated with quoting characters.

In the following example, comma (`,`) and backslash (`\`) are escaped and represented as `\,` and `\\`:

```sql
SELECT *
FROM OPENROWSET(
    BULK '<data-file-path>',
    ESCAPECHAR = '\'
);
```

#### HEADER_ROW

Specifies whether a CSV file contains header row that should not be returned with other data rows. An example of CSV file with a header is shown in the following example:

```csv
Place,Latitude,Longitude,Address,Area,State,Zipcode
Empire State Building,40.748817,-73.985428,20 W 34th St,New York,NY,10118
Statue of Liberty,40.689247,-74.044502,Liberty Island,New York,NY,10004
```

Default is `FALSE`. Supported in `PARSER_VERSION='2.0'` in Fabric Data Warehouse. If `TRUE`, the column names will be read from the first row according to `FIRSTROW` argument. If `TRUE` and schema is specified using `WITH`, binding of column names will be done by column name, not ordinal positions.

```sql
SELECT *
FROM OPENROWSET(
    BULK '<data-file-path>',
    HEADER_ROW = TRUE
);
```
