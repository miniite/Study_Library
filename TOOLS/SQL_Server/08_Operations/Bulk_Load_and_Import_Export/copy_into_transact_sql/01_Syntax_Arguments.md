---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/copy_into_transact_sql/01_Syntax_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# COPY INTO (Transact-SQL) - Syntax + Arguments

[← overview](<_index.md>) · [Remarks →](<02_Remarks.md>) · section 1/12 of [COPY INTO (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/12)** - Use the COPY statement in Azure Synapse Analytics and Warehouse in Microsoft Fabric to load data from Azure Storage and OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```syntaxsql
COPY INTO [ schema. ] table_name
[ (Column_list) ]
FROM '<external_location>' [ ,...n ]
WITH
 (
 [ FILE_TYPE = { 'CSV' | 'PARQUET' | 'ORC' } ]
 [ , FILE_FORMAT = EXTERNAL FILE FORMAT OBJECT ]
 [ , CREDENTIAL = (AZURE CREDENTIAL) ]
 [ , ERRORFILE = ' [ http(s)://storageaccount/container ] /errorfile_directory [ / ] ] '
 [ , ERRORFILE_CREDENTIAL = (AZURE CREDENTIAL) ]
 [ , MAXERRORS = max_errors ]
 [ , COMPRESSION = { 'Gzip' | 'DefaultCodec' | 'Snappy' } ]
 [ , FIELDQUOTE = 'string_delimiter' ]
 [ , FIELDTERMINATOR =  'field_terminator' ]
 [ , ROWTERMINATOR = 'row_terminator' ]
 [ , FIRSTROW = first_row ]
 [ , DATEFORMAT = 'date_format' ]
 [ , ENCODING = { 'UTF8' | 'UTF16' } ]
 [ , IDENTITY_INSERT = { 'ON' | 'OFF' } ]
 [ , AUTO_CREATE_TABLE = { 'ON' | 'OFF' } ]
)
```

#### schema_name

Optional if the default schema for the user performing the operation is the schema of the specified table. If you don't specify schema, and the default schema of the user performing the `COPY` operation is different from the schema of the specified table, the `COPY` operation is canceled and an error message is returned.

#### table_name

The name of the table to COPY data into. The target table can be a temporary or permanent table and must already exist in the database. For automatic schema detection mode, don't provide a column list.

#### (column_list)

An optional list of one or more columns used to map source data fields to target table columns for loading data.

Don't specify a *column_list* when `AUTO_CREATE_TABLE = 'ON'`.

*column_list* must be enclosed in parentheses and delimited by commas. The column list is of the following format:

[(Column_name [default Default_value] [Field_number] [,...n])]

- *Column_name* - the name of the column in the target table.
- *Default_value* - the default value that replaces any NULL value in the input file. Default value applies to all file formats. COPY attempts to load NULL from the input file when a column is omitted from the column list or when there's an empty input file field. Default value precedes the keyword 'default'
- *Field_number* - the input file field number that is mapped to the target column.
- The field indexing starts at 1.

When you don't specify a column list, `COPY` maps columns based on the source and target order: Input field 1 goes to target column 1, field 2 goes to column 2, and so on.

#### External locations

The location where the files containing the data are staged. Currently, Azure Data Lake Storage (ADLS) Gen2 and Azure Blob Storage are supported:

- *External location* for Blob Storage: `https://<account>.blob.core.windows.net/<container>/<path>`
- *External location* for ADLS Gen2: `https://<account>.dfs.core.windows.net/<container>/<path>`

> **Note**
> The `.blob` endpoint is available for ADLS Gen2 as well and currently yields the best performance. Use the `.blob` endpoint when `.dfs`  isn't required for your authentication method.

- *Account* - The storage account name

- *Container* - The blob container name

- *Path* - the folder or file path for the data. The location starts from the container. If you specify a folder, `COPY` retrieves all files from the folder and all its subfolders. `COPY` ignores hidden folders and doesn't return files that begin with an underline (`_`) or a period (`.`) unless explicitly specified in the path. This behavior is the same even when specifying a path with a wildcard.

You can include wildcards in the path where:

- Wildcard path name matching is case-sensitive
- You can escape a wildcard by using the backslash character (`\`)
- Wildcard expansion is applied recursively. For instance, all CSV files under `Customer1` (including subdirectories of `Customer1`) are loaded in the following example: `Account/Container/Customer1/*.csv`

> **Note**
> For best performance, avoid specifying wildcards that expand over a larger number of files. If possible, list multiple file locations instead of specifying wildcards.

You can specify multiple file locations only from the same storage account and container through a comma-separated list such as:

- `https://<account>.blob.core.windows.net/<container>/<path>`, `https://<account>.blob.core.windows.net/<container>/<path>`

#### FILE_TYPE = { 'CSV' | 'PARQUET' | 'ORC' }

`FILE_TYPE` specifies the format of the external data.

- CSV: Specifies a comma-separated values file compliant with the [RFC 4180](https://datatracker.ietf.org/doc/html/rfc4180) standard.
- PARQUET: Specifies a Parquet format.
- ORC: Specifies an Optimized Row Columnar (ORC) format.

> **Note**
> The 'Delimited Text' file type in PolyBase is replaced by the 'CSV' file format. You can configure the default comma delimiter through the `FIELDTERMINATOR` parameter.

#### FILE_FORMAT = external_file_format_name

`FILE_FORMAT` applies to Parquet and ORC files only. It specifies the name of the external file format object that stores the file type and compression method for the external data. To create an external file format, use [CREATE EXTERNAL FILE FORMAT](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql).

#### CREDENTIAL (IDENTITY = '', SECRET = '')

`CREDENTIAL` specifies the authentication mechanism to access the external storage account. Authentication methods are:

| | CSV | Parquet | ORC |
| :---: | :---: | :---: | :---: |
| **Azure Blob Storage** | SAS/MSI/SERVICE PRINCIPAL/KEY/Entra | SAS/KEY | SAS/KEY |
| **Azure Data Lake Gen2** | SAS/MSI/SERVICE PRINCIPAL/KEY/Entra | SAS (blob <sup>1</sup> )/MSI (dfs <sup>2</sup> )/SERVICE PRINCIPAL/KEY/Entra | SAS (blob <sup>1</sup> )/MSI (dfs <sup>2</sup> )/SERVICE PRINCIPAL/KEY/Entra |

<sup>1</sup> The `blob` endpoint (`.blob.core.windows.net`) in your external location path is required for this authentication method.

<sup>2</sup>  The `dfs` endpoint (`.dfs.core.windows.net`) in your external location path is required for this authentication method.

> **Note**
>  
> - When authenticating by using Microsoft Entra ID or to a public storage account, you don't need to specify `CREDENTIAL`.
> - If your storage account is associated with a VNet, you must authenticate by using a managed identity.

- Authenticating with Shared Access Signatures (SAS)

  - `IDENTITY`: A constant with a value of `Shared Access Signature`.
  - `SECRET`: The [shared access signature](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview) provides delegated access to resources in your storage account.

- Minimum permissions required: READ and LIST

- Authenticating with [*Service Principals*](https://learn.microsoft.com/en-us/azure/sql-data-warehouse/sql-data-warehouse-load-from-azure-data-lake-store#create-a-credential)

  - `IDENTITY`: `<ClientID>@<OAuth_2.0_Token_EndPoint>`
  - `SECRET`: Microsoft Entra application service principal key

- Minimum RBAC roles required: Storage blob data contributor, Storage blob data contributor, Storage blob data owner, or Storage blob data reader

- Authenticating with Storage account key

  - `IDENTITY`: A constant with a value of `Storage Account Key`
  - `SECRET`: Storage account key

- Authenticating with [Managed Identity](https://learn.microsoft.com/en-us/azure/sql-data-warehouse/load-data-from-azure-blob-storage-using-polybase#authenticate-using-managed-identities-to-load-optional) (VNet Service Endpoints)

  - `IDENTITY`: A constant with a value of `Managed Identity`

- Minimum RBAC roles required: Storage blob data contributor or Storage blob data owner for the Microsoft Entra registered [logical server in Azure](https://learn.microsoft.com/en-us/azure/azure-sql/database/logical-servers). When using a dedicated SQL pool (formerly SQL DW) that isn't associated with a Synapse Workspace, this RBAC role isn't required, but the managed identity requires Access Control List (ACL) permissions on the target objects to enable read access to the source files.

- Authenticating with a Microsoft Entra user

  - CREDENTIAL isn't required

- Minimum RBAC roles required: Storage blob data contributor or Storage blob data owner for the Microsoft Entra user

#### ERRORFILE = Directory location

`ERRORFILE` applies only to CSV. It specifies the directory within the `COPY` statement where the rejected rows and the corresponding error file are written. You can specify the full path from the storage account or the path relative to the container. If the specified path doesn't exist, the warehouse creates one. A child directory is created with the name `_rejectedrows`. The `_` character ensures that the directory is escaped for other data processing unless explicitly named in the location parameter.

> **Note**
> When you pass a relative path to `ERRORFILE`, make it relative to the container path you specify in *external_location*. 

Within this directory, the warehouse creates a folder based on the time of load submission in the format `YearMonthDay -HourMinuteSecond` (for example, `20180330-173205`). In this folder, the process writes two types of files: the reason (error) file and the data (row) file. Each file prepends the `queryID`, `distributionID`, and a file GUID. Because the data and the reason are in separate files, corresponding files have a matching prefix.

If `ERRORFILE` has the full path of the storage account defined, `COPY` uses `ERRORFILE_CREDENTIAL` to connect to that storage. Otherwise, it uses the value you specify for `CREDENTIAL`. When you use the same credential for the source data and `ERRORFILE`, restrictions that apply to `ERRORFILE_CREDENTIAL` also apply.

#### ERRORFILE_CREDENTIAL = (IDENTITY = '', SECRET = '')

`ERRORFILE_CREDENTIAL` applies only to CSV files. Supported data source and authentication methods are:

- Azure Blob Storage: SAS, service principal, or Microsoft Entra
- Azure Data Lake Gen2: SAS, MSI, service principal, or Microsoft Entra

- Authenticating with Shared Access Signatures (SAS)
  - `IDENTITY`: A constant with a value of `Shared Access Signature`.
  - `SECRET`: The [shared access signature](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview) provides delegated access to resources in your storage account.
- Minimum permissions required: READ, LIST, WRITE, CREATE, DELETE

- Authenticating with [*Service Principals*](https://learn.microsoft.com/en-us/azure/sql-data-warehouse/sql-data-warehouse-load-from-azure-data-lake-store#create-a-credential)
  - `IDENTITY`: `<ClientID>@<OAuth_2.0_Token_EndPoint>`
  - `SECRET`: Microsoft Entra application service principal key
- Minimum RBAC roles required: Storage blob data contributor or Storage blob data owner

> **Note**
> Use the OAuth 2.0 token endpoint **V1**

- Authenticating with [Managed Identity](https://learn.microsoft.com/en-us/azure/sql-data-warehouse/load-data-from-azure-blob-storage-using-polybase#authenticate-using-managed-identities-to-load-optional) (VNet Service Endpoints)
  - `IDENTITY`: A constant with a value of `Managed Identity`
- Minimum RBAC roles required: Storage blob data contributor or Storage blob data owner for the Microsoft Entra registered SQL Database server

- Authenticating with a Microsoft Entra user
  - `CREDENTIAL` isn't required
- Minimum RBAC roles required: Storage blob data contributor or Storage blob data owner for the Microsoft Entra user

Using a storage account key with `ERRORFILE_CREDENTIAL` isn't supported.  

> **Note**
> If you use the same storage account for your error file and specify the `ERRORFILE` path relative to the root of the container, you don't need to specify the `ERROR_CREDENTIAL`.

#### MAXERRORS = max_errors

`MAXERRORS` specifies the maximum number of reject rows allowed in the load before the `COPY` operation fails. Each row that the `COPY` operation can't import is ignored and counted as one error. If you don't specify a value for maximum number of errors, the default is `0`.

`MAXERRORS` can't be used with `AUTO_CREATE_TABLE`.

When `FILE_TYPE` is `PARQUET`, exceptions that are caused by data type conversion errors (for example, Parquet binary to SQL integer) still cause `COPY INTO` to fail, ignoring `MAXERRORS`. 

#### COMPRESSION = { 'DefaultCodec ' | 'Snappy' | 'GZIP' | 'NONE'}

`COMPRESSION` is optional and specifies the data compression method for the external data.

- CSV supports GZIP.
- Parquet supports GZIP and Snappy.
- ORC supports DefaultCodec and Snappy.
- Zlib is the default compression for ORC.

The COPY command autodetects the compression type based on the file extension when you don't specify this parameter:

- `.gz` - **GZIP**
- `.snappy` - **Snappy**
- `.deflate` - **DefaultCodec**  (Parquet and ORC only)

The COPY command requires that gzip files don't contain any trailing garbage to operate normally. The gzip format strictly requires that files be composed of valid members without any additional information before, between, or after them. Any deviation from this format, such as the presence of trailing non-gzip data, results in the failure of the COPY command. To ensure COPY runs successfully, make sure to verify there's no trailing garbage at the end of gzip files.

#### FIELDQUOTE = '*field_quote*'

*FIELDQUOTE* applies to CSV and specifies a single character that's used as the quote character (string delimiter) in the CSV file. If you don't specify this value, the quote character (`"`) is used as the quote character as defined in the RFC 4180 standard. Hexadecimal notation is also supported for `FIELDQUOTE`. Extended ASCII and multibyte characters aren't supported with UTF-8 for `FIELDQUOTE`.

> **Note**
> FIELDQUOTE characters are escaped in string columns where there's a presence of a double FIELDQUOTE (delimiter).

#### FIELDTERMINATOR = '*field_terminator*'

`FIELDTERMINATOR` only applies to CSV. Specifies the field terminator that's used in the CSV file. You can specify the field terminator by using hexadecimal notation. The field terminator can be multicharacter. The default field terminator is a (`,`). Extended ASCII and multibyte characters aren't supported with UTF-8 for `FIELDTERMINATOR`.

#### ROWTERMINATOR = '*row_terminator*'

`ROWTERMINATOR` only applies to CSV. Specifies the row terminator that's used in the CSV file. You can specify the row terminator by using hexadecimal notation. The row terminator can be multicharacter. By default, the row terminator is `\r\n`.

The COPY command prefixes the `\r` character when specifying `\n` (newline) resulting in `\r\n`. To specify only the `\n` character, use hexadecimal notation (`0x0A`). When specifying multicharacter row terminators in hexadecimal, don't specify `0x` between each character.

Extended ASCII and multibyte characters aren't supported with UTF-8 for `ROWTERMINATOR`.

#### FIRSTROW = First_row_int

`FIRSTROW` applies to CSV and specifies the row number that's read first in all files for the COPY command. Values start from `1`, which is the default value. If you set the value to `2`, the first row in every file (header row) is skipped when the data is loaded. Rows are skipped based on the existence of row terminators.

#### DATEFORMAT = { 'mdy' | 'dmy' | 'ymd' | 'ydm' | 'myd' | 'dym' }

DATEFORMAT only applies to CSV and specifies the date format of the date mapping to SQL Server date formats. For an overview of all Transact-SQL date and time data types and functions, see [Date and Time Data Types and Functions (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/date-and-time-data-types-and-functions-transact-sql). DATEFORMAT within the COPY command takes precedence over [DATEFORMAT configured at the session level](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-dateformat-transact-sql).

#### ENCODING = { 'UTF8' | 'UTF16' }

`ENCODING` only applies to CSV. Default is UTF8. Specifies the data encoding standard for the files loaded by the COPY command.

#### IDENTITY_INSERT = { 'ON' | 'OFF' }

`IDENTITY_INSERT` specifies whether the identity value or values in the imported data file are to be used for the identity column. If `IDENTITY_INSERT` is `OFF` (default), the identity values for this column are verified, but not imported. Note the following behavior with the COPY command:

- If `IDENTITY_INSERT` is OFF, and table has an identity column
  - You must specify a column list that doesn't map an input field to the identity column.
- If `IDENTITY_INSERT` is ON, and table has an identity column
  - If you pass a column list, it must map an input field to the identity column.
- Default value isn't supported for the IDENTITY column in the column list.
- You can set `IDENTITY_INSERT` for only one table at a time.

Azure Synapse Analytics automatically assigns unique values based on the seed and increment values specified during table creation. 

#### AUTO_CREATE_TABLE = { 'ON' | 'OFF' }

*AUTO_CREATE_TABLE* specifies if the table can be automatically created by working alongside automatic schema discovery. *AUTO_CREATE_TABLE* is available only for Parquet files in Azure Synapse Analytics.

- ON: Enables automatic table creation. The `COPY INTO` process automatically creates a new table by discovering the structure of the file to be loaded. You can also use it with preexisting tables to take advantage of automatic schema discovery of Parquet files.
- OFF: Automatic table creation isn't enabled. Default.

> **Note**
> The automatic table creation works alongside automatic schema discovery. The automatic table creation isn't enabled by default.

### Permissions

The user running the COPY command must have the following permissions:

- [ADMINISTER DATABASE BULK OPERATIONS](https://learn.microsoft.com/en-us/sql/t-sql/statements/grant-database-permissions-transact-sql#remarks)
- [INSERT](https://learn.microsoft.com/en-us/sql/t-sql/statements/grant-database-permissions-transact-sql#remarks)

Requires INSERT and ADMINISTER BULK OPERATIONS permissions. In Azure Synapse Analytics, you need INSERT and ADMINISTER DATABASE BULK OPERATIONS permissions.

If the user running the COPY command also wants to create a new table and load data into it, they need CREATE TABLE and ALTER ON SCHEMA permissions.

For example, to allow `mike@contoso.com` to use COPY to create a new table in the `HR` schema and insert data from a Parquet file, use the following Transact-SQL sample:

```sql
GRANT ADMINISTER DATABASE BULK OPERATIONS to [mike@contoso.com];
GRANT INSERT to [mike@contoso.com];

GRANT CREATE TABLE to [mike@contoso.com];
GRANT ALTER on SCHEMA::HR to [mike@contoso.com];
```
