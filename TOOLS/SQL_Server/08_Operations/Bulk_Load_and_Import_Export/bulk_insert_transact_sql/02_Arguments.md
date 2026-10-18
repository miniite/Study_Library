---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/bulk_insert_transact_sql/02_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BULK INSERT (Transact-SQL) - Arguments

[← Syntax](<01_Syntax.md>) · [Compatibility →](<03_Compatibility.md>) · section 2/8 of [BULK INSERT (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Transact-SQL reference for the BULK INSERT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `BULK INSERT` statement has different arguments and options in different platforms. The differences are summarized in the following table:

| Feature | SQL Server | Azure SQL Database and Azure SQL Managed Instance | Fabric Data Warehouse |
| --- | --- |
| Data source | Local path, Network path (UNC), or Azure Storage | Azure Storage | Azure Storage, One Lake |
| Source authentication | Windows authentication, SAS | Microsoft Entra ID, SAS token, managed identity | Microsoft Entra ID |
| Unsupported options | `*` wildcards in path, `FORMAT = 'PARQUET'` | `*` wildcards in path, `FORMAT = 'PARQUET'` | `DATAFILETYPE = {'native' | 'widenative'}`, `KEEPIDENTITY` |
| Enabled options but without effect | | | `FIRE_TRIGGERS`, `CHECK_CONSTRAINTS`, `TABLOCK`, `ORDER`, `ROWS_PER_BATCH`, `KILOBYTES_PER_BATCH`, and `BATCHSIZE` aren't applicable. They don't throw a syntax error, but they don't have any effect |

#### *database_name*

The database name in which the specified table or view resides. If not specified, *database_name* is the current database.

#### *schema_name*

Specifies the name of the table or view schema. *schema_name* is optional if the default schema for the user performing the bulk-import operation is schema of the specified table or view. If *schema* isn't specified and the default schema of the user performing the bulk-import operation is different from the specified table or view, SQL Server returns an error message, and the bulk-import operation is canceled.

#### *table_name*

Specifies the name of the table or view to bulk import data into. Only views in which all columns refer to the same base table can be used. For more information about the restrictions for loading data into views, see [INSERT](https://learn.microsoft.com/en-us/sql/t-sql/statements/insert-transact-sql).

#### FROM '*data_file*'

Specifies the full path of the data file that contains data to import into the specified table or view.

`BULK INSERT` can import data from a disk or Azure Storage (including network, floppy disk, hard disk, and so on).

```sql
BULK INSERT bing_covid_19_data
FROM 'C:\\bing_covid-19_data\public\curated\covid-19\latest\bing_covid-19_data.csv';
```

*data_file* must specify a valid path from the server on which SQL Server is running. If *data_file* is a remote file, specify the Universal Naming Convention (UNC) name. A UNC name has the form `\\SystemName\ShareName\Path\FileName`. For example:

```sql
BULK INSERT bing_covid_19_data
FROM '\\ShareX\bing_covid-19_data\public\curated\covid-19\latest\bing_covid-19_data.csv';
```

Azure SQL Database and Fabric Data Warehouse support reading data from URI, but they don't support on-premises file paths.

```sql
BULK INSERT bing_covid_19_data
FROM 'https://<data-lake>.blob.core.windows.net/public/curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv';
```

Beginning with SQL Server 2017 (14.x), the *data_file* can be in Azure Storage. In that case, you need to specify `data_source_name` option as well. For an example, see [Import data from a file in Azure Storage](#f-import-data-from-a-file-in-azure-storage).

Fabric Data Warehouse supports two different path styles for specifying source path:

- `https://<storage account>.blob.core.windows.net/<container name>/<path to file>`
- `abfss://<container name>@<storage account>.dfs.core.windows.net/<path to file>`

Fabric Data Warehouse supports `*` wildcards that can match any character in the URI, and enable you to define a URI pattern for the files that should be imported. For example:

```sql
BULK INSERT bing_covid_19_data
FROM 'https://<data-lake>.blob.core.windows.net/public/curated/covid-19/bing_covid-19_data/latest/*.csv';
```

> **Note**
> Replace `<data-lake>.blob.core.windows.net` with an appropriate URL.

#### DATA_SOURCE

**Applies to**: SQL Server 2017 (14.x) and later versions, Azure SQL Database, and Warehouse in Microsoft Fabric.

Specifies a named external data source that points to an Azure Storage root location for the file import.

```sql
CREATE EXTERNAL DATA SOURCE pandemicdatalake
WITH (LOCATION = 'https://<data-lake>.blob.core.windows.net/public/');
```

> **Note**
> Replace `<data-lake>.blob.core.windows.net` with an appropriate URL.

For more information, see [CREATE EXTERNAL DATA SOURCE](<../../Data_Virtualization_PolyBase/create_external_data_source_transact_sql/_index.md>).

The file path in the `FROM` clause must be a relative path, which will be appended to the root location defined in the external data source.

```sql
BULK INSERT bing_covid_19_data
FROM 'curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
WITH (DATA_SOURCE = 'pandemicdatalake', FIRSTROW = 2, LASTROW = 100, FIELDTERMINATOR = ',');
```

> **Note**
> For simplicity, the following examples use relative paths and predefined external data sources.

#### CODEPAGE

Specifies the code page of the data in the data file. `CODEPAGE` is relevant only if the data contains **char**, **varchar**, or **text** columns with character values greater than `127` or less than `32`. For an example, see [Specify a code page](#d-specify-a-code-page).

```sql
BULK INSERT bing_covid_19_data
FROM '/curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
WITH (DATA_SOURCE = 'pandemicdatalake', FIRSTROW = 2, CODEPAGE = '65001');
```

`CODEPAGE` isn't a supported option on Linux for SQL Server 2017 (14.x). For SQL Server 2019 (15.x), only the `'RAW'` option is allowed for `CODEPAGE`.

You should specify a collation name for each column in a [format file](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-bulk-import-data-sql-server).

| `CODEPAGE` value | Description |
| --- | --- |
| `ACP` | Columns of **char**, **varchar**, or **text** data type are converted from the ANSI/Microsoft Windows code page (ISO 1252) to the SQL Server code page. |
| `OEM` (default) | Columns of **char**, **varchar**, or **text** data type are converted from the system `OEM` code page to the SQL Server code page. |
| `RAW` | No conversion from one code page to another occurs. `RAW` is the fastest option. |
| *code_page* | Specific code page number, for example, 850.<br /><br />Versions before SQL Server 2016 (13.x) don't support code page 65001 (UTF-8 encoding). |

| `CODEPAGE` value | Description |
| --- | --- |
| `ACP` | Columns of **char**, **varchar**, or **text** data type are converted from the ANSI/Microsoft Windows code page (ISO 1252) to the SQL Server code page. |
| *code_page* | Specific code page number, for example, 850.<br /><br />Versions before SQL Server 2016 (13.x) don't support code page 65001 (UTF-8 encoding). |

#### DATAFILETYPE

Specifies that `BULK INSERT` performs the import operation using the specified data-file type value.

```sql
BULK INSERT bing_covid_19_data
FROM 'curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
WITH (DATA_SOURCE = 'pandemicdatalake', FIRSTROW = 2, DATAFILETYPE = 'char');
```

> **Note**
> Replace `<data-lake>.blob.core.windows.net` with an appropriate URL.

| `DATAFILETYPE` value | All data represented in |
| --- | --- |
| `char` (default) | Character format.<br /><br />For more information, see [Use character format to import or export data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-character-format-to-import-or-export-data-sql-server). |
| `widechar` | Unicode characters.<br /><br />For more information, see [Use Unicode character format to import or export data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-unicode-character-format-to-import-or-export-data-sql-server). |
| `native` | Native (database) data types. Create the native data file by bulk importing data from SQL Server using the **bcp** utility.<br /><br />The native value offers a higher performance alternative to the char value. Native format is recommended when you bulk transfer data between multiple instances of SQL Server using a data file that doesn't contain any extended/double-byte character set (DBCS) characters.<br /><br />For more information, see [Use native format to import or export data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-native-format-to-import-or-export-data-sql-server). |
| `widenative` | Native (database) data types, except in **char**, **varchar**, and **text** columns, in which data is stored as Unicode. Create the `widenative` data file by bulk importing data from SQL Server using the **bcp** utility.<br /><br />The `widenative` value offers a higher performance alternative to `widechar`. If the data file contains ANSI extended characters, specify `widenative`.<br /><br />For more information, see [Use Unicode Native Format to Import or Export Data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-unicode-native-format-to-import-or-export-data-sql-server). |

| `DATAFILETYPE` value | All data represented in |
| --- | --- |
| `char` (default) | Character format.<br /><br />For more information, see [Use character format to import or export data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-character-format-to-import-or-export-data-sql-server). |
| `widechar` | Unicode characters.<br /><br />For more information, see [Use Unicode character format to import or export data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-unicode-character-format-to-import-or-export-data-sql-server). |

#### MAXERRORS

Specifies the maximum number of syntax errors allowed in the data before the bulk-import operation is canceled. Each row that can't be imported by the bulk-import operation is ignored and counted as one error. If *max_errors* isn't specified, the default is 10.

```sql
BULK INSERT bing_covid_19_data
FROM 'curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
WITH (DATA_SOURCE = 'pandemicdatalake', MAXERRORS = 0);
```

The `MAX_ERRORS` option doesn't apply to constraint checks or to converting **money** and **bigint** data types.

#### ERRORFILE

Specifies the file used to collect rows that have formatting errors and can't be converted to an OLE DB rowset. These rows are copied into this error file from the data file "as is."

```sql
BULK INSERT bing_covid_19_data
FROM 'curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
WITH (DATA_SOURCE = 'pandemicdatalake',
      ERRORFILE = 'https://<data-lake>.blob.core.windows.net/public/curated/covid-19/bing_covid-19_data/latest/errors');
```

> **Note**
> Replace `<data-lake>.blob.core.windows.net` with an appropriate URL.

The error file is created when the command is executed. An error occurs if the file already exists. Additionally, a control file with the extension `.ERROR.txt` is created, which references each row in the error file and provides error diagnostics. As soon as the errors have been corrected, the data can be loaded.

Beginning with SQL Server 2017 (14.x), the *error_file_path* can be in Azure Storage.

#### ERRORFILE_DATA_SOURCE

**Applies to**: SQL Server 2017 (14.x) and later versions.

Specifies a named external data source pointing to the Azure Storage location of the error file to keep track of errors found during the import.

```sql
BULK INSERT bing_covid_19_data
FROM 'curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
WITH (
    DATA_SOURCE = 'pandemicdatalake',
    ERRORFILE = 'curated/covid-19/bing_covid-19_data/latest/errors',
    ERRORFILE_DATA_SOURCE = 'pandemicdatalake'
);
```

For more details on creating external data sources, see [CREATE EXTERNAL DATA SOURCE](<../../Data_Virtualization_PolyBase/create_external_data_source_transact_sql/_index.md>).

#### FIRSTROW

Specifies the number of the first row to load. The default is the first row in the specified data file. `FIRSTROW` is 1-based.

```sql
BULK INSERT bing_covid_19_data
FROM 'curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
WITH (DATA_SOURCE = 'pandemicdatalake', FIRSTROW = 2);
```

The `FIRSTROW` attribute isn't intended to skip column headers. The `BULK INSERT` statement doesn't support skipping headers. If you choose to skip rows, the SQL Server Database Engine looks only at the field terminators, and doesn't validate the data in the fields of skipped rows.

#### LASTROW

Specifies the number of the last row to load. The default is 0, which indicates the last row in the specified data file.

#### BATCHSIZE

Specifies the number of rows in a batch. Each batch is copied to the server as one transaction. If this fails, SQL Server commits or rolls back the transaction for every batch. By default, all data in the specified data file is one batch. For information about performance considerations, see [Performance considerations](#performance-considerations) later in this article.

#### CHECK_CONSTRAINTS

Specifies that all constraints on the target table or view must be checked during the bulk-import operation. Without the `CHECK_CONSTRAINTS` option, any `CHECK` and `FOREIGN KEY` constraints are ignored, and after the operation, the constraint on the table is marked as not-trusted.

`UNIQUE` and `PRIMARY KEY` constraints are always enforced. When importing into a character column that is defined with a `NOT NULL` constraint, `BULK INSERT` inserts a blank string when there's no value in the text file.

At some point, you must examine the constraints on the whole table. If the table was non-empty before the bulk-import operation, the cost of revalidating the constraint might exceed the cost of applying `CHECK` constraints to the incremental data.

A situation in which you might want constraints disabled (the default behavior) is if the input data contains rows that violate constraints. With `CHECK` constraints disabled, you can import the data and then use Transact-SQL statements to remove the invalid data.

> **Note**
> The `MAXERRORS` option doesn't apply to constraint checking.

#### FIRE_TRIGGERS

Specifies that any insert triggers defined on the destination table execute during the bulk-import operation. If triggers are defined for `INSERT` operations on the target table, they're fired for every completed batch.

If `FIRE_TRIGGERS` isn't specified, no insert triggers execute.

#### KEEPIDENTITY

Specifies that identity value or values in the imported data file are to be used for the identity column. If `KEEPIDENTITY` isn't specified, the identity values for this column are verified but not imported and SQL Server automatically assigns unique values based on the seed and increment values specified during table creation. If the data file doesn't contain values for the identity column in the table or view, use a format file to specify that the identity column in the table or view is to be skipped when importing data; SQL Server automatically assigns unique values for the column. For more information, see [DBCC CHECKIDENT](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkident-transact-sql).

For more information, see about keeping identify values see [Keep identity values when bulk importing data](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/keep-identity-values-when-bulk-importing-data-sql-server).

#### KEEPNULLS

Specifies that empty columns should retain a null value during the bulk-import operation, instead of having any default values for the columns inserted. For more information, see [Keep nulls or default values during bulk import](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/keep-nulls-or-use-default-values-during-bulk-import-sql-server).

#### KILOBYTES_PER_BATCH

Specifies the approximate number of kilobytes (KB) of data per batch as *kilobytes_per_batch*. By default, `KILOBYTES_PER_BATCH` is unknown. For information about performance considerations, see [Performance considerations](#performance-considerations) later in this article.

#### ORDER

Specifies how the data in the data file is sorted. Bulk import performance is improved if the data being imported is sorted according to the clustered index on the table, if any. If the data file is sorted in an order other than the order of a clustered index key, or if there's no clustered index on the table, the `ORDER` clause is ignored. The column names supplied must be valid column names in the destination table. By default, the bulk insert operation assumes the data file is unordered. For optimized bulk import, SQL Server also validates that the imported data is sorted.

*n* is a placeholder that indicates that multiple columns can be specified.

#### ROWS_PER_BATCH

Indicates the approximate number of rows of data in the data file.

By default, all the data in the data file is sent to the server as a single transaction, and the number of rows in the batch is unknown to the query optimizer. If you specify `ROWS_PER_BATCH` (with a value > 0), the server uses this value to optimize the bulk-import operation. The value specified for `ROWS_PER_BATCH` should be approximately the same as the actual number of rows. For information about performance considerations, see [Performance considerations](#performance-considerations) later in this article.

#### TABLOCK

Specifies that a table-level lock is acquired for the duration of the bulk-import operation. A table can be loaded concurrently by multiple clients if the table has no indexes and `TABLOCK` is specified. By default, locking behavior is determined by the table option **table lock on bulk load**. Holding a lock for the duration of the bulk-import operation reduces lock contention on the table, in some cases can significantly improve performance. For information about performance considerations, see [Performance considerations](#performance-considerations) later in this article.

For a columnstore index, the locking behavior is different because it's internally divided into multiple rowsets. Each thread loads data exclusively into each rowset by taking an exclusive (X) lock on the rowset allowing parallel data load with concurrent data load sessions. The use of `TABLOCK` option causes the thread to take an exclusive lock on the table (unlike the bulk update (BU) lock for traditional rowsets) which prevents other concurrent threads from loading data concurrently.

#### KEEPIDENTITY

`KEEPIDENTITY` isn't supported for `BULK INSERT` in Fabric Data Warehouse.

> **Note**
> `BULK INSERT` can't load user-specified values into an identity column. This limitation applies even when `SET IDENTITY_INSERT <tableName> ON` is enabled for the session. To preserve source identity values, use [COPY INTO with `IDENTITY_INSERT`](<../copy_into_transact_sql/_index.md>). 

Using `BULK INSERT` to load data into a table that includes an identity column is supported, as long as Fabric Data Warehouse generates the identity values. In this case, use a [format file](#formatfile) to explicitly map source fields to destination columns. Explicit mapping prevents ordinal shifts, especially when the source file omits the identity column or when the identity column appears in the middle of the table schema.

### Input file format options

#### FORMAT

**Applies to**: SQL Server 2017 (14.x) and later versions.

Specifies a comma-separated values file compliant to the [RFC 4180](https://tools.ietf.org/html/rfc4180) standard.

```sql
BULK INSERT bing_covid_19_data
FROM 'curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
WITH (DATA_SOURCE = 'pandemicdatalake', FORMAT = 'CSV');
```

In Fabric Data Warehouse, the `BULK INSERT` statement supports the same formats as the `COPY INTO` statement, so `FORMAT = 'PARQUET'` is also supported.

#### FIELDQUOTE

**Applies to**: SQL Server 2017 (14.x) and later versions.

Specifies a character to use as the quote character in the CSV file. If not specified, the quote character (`"`) is used as the quote character, as defined in the [RFC 4180](https://tools.ietf.org/html/rfc4180) standard.

#### FORMATFILE

Specifies the full path of a format file. A format file describes the data file that contains stored responses created by using the **bcp** utility on the same table or view.

```sql
BULK INSERT bing_covid_19_data
FROM 'curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
WITH (DATA_SOURCE = 'pandemicdatalake',
      FORMATFILE = 'https://<data-lake>.blob.core.windows.net/public/curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.fmt');
```

> **Note**
> Replace `<data-lake>.blob.core.windows.net` with an appropriate URL.

The format file should be used if:

- The data file contains greater or fewer columns than the table or view.
- The columns are in a different order.
- The column delimiters vary.
   - Varying column delimiters are not supported in Fabric Data Warehouse. In Fabric Data Warehouse, the first delimiter defined in the format file is applied to all columns.
- There are other changes in the data format. Format files are typically created by using the **bcp** utility and modified with a text editor as needed. For more information, see [bcp Utility](https://learn.microsoft.com/en-us/sql/tools/bcp-utility) and [Create a format file with bcp](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/create-a-format-file-sql-server).

Beginning with SQL Server 2017 (14.x), and in Azure SQL Database, `format_file_path` can be in Azure Storage.

#### FORMATFILE_DATA_SOURCE

**Applies to**: SQL Server 2017 (14.x) and later versions.

Specifies a named external data source pointing to the Azure Storage location of the format file to define the schema of imported data.

```sql
BULK INSERT bing_covid_19_data
FROM 'curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
WITH (
    DATA_SOURCE = 'pandemicdatalake',
    FORMATFILE = 'curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.fmt',
    FORMATFILE_DATA_SOURCE = 'pandemicdatalake'
);
```

#### FIELDTERMINATOR

Specifies the field terminator to be used for `char` and `widechar` data files. The default field terminator is `\t` (tab character). For more information, see [Specify field and row terminators](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/specify-field-and-row-terminators-sql-server).

```sql
BULK INSERT bing_covid_19_data
FROM '/curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
WITH (DATA_SOURCE = 'pandemicdatalake', FIELDTERMINATOR = ',', FIRSTROW = 2);
```

#### ROWTERMINATOR

Specifies the row terminator to be used for `char` and `widechar` data files.

```sql
BULK INSERT bing_covid_19_data
FROM '/curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv'
WITH (DATA_SOURCE = 'pandemicdatalake', ROWTERMINATOR = '\r\n', FIRSTROW = 2);
```

The default row terminator is `\r\n` (carriage return and newline character). For more information, see [Specify field and row terminators](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/specify-field-and-row-terminators-sql-server).
