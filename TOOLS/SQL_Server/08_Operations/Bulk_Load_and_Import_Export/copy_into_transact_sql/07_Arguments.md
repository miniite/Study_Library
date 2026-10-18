---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/copy_into_transact_sql/07_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# COPY INTO (Transact-SQL) - Arguments

[← Syntax](<06_Syntax.md>) · [Use COPY INTO with OneLake →](<08_Use_COPY_INTO_with_OneLake.md>) · section 7/12 of [COPY INTO (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - Use the COPY statement in Azure Synapse Analytics and Warehouse in Microsoft Fabric to load data from Azure Storage and OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### warehouse_name

Optional if the current warehouse for the user performing the operation is the warehouse of the specified table. If you don't specify *warehouse*, and the specified schema and table don't exist on the current warehouse, `COPY` fails, and an error message is returned.

#### schema_name

Optional if the default schema for the user performing the operation is the schema of the specified table. If you don't specify *schema*, and the default schema of the user performing the `COPY` operation is different from the schema of the specified table, `COPY` is canceled, and an error message is returned.

#### table_name

The name of the table to `COPY` data into. The target table must already exist in the warehouse.

#### (column_list)

An optional list of columns used to map source data fields to target table columns during data load.

*column_list* must be enclosed in parentheses and delimited by commas. The syntax is:

[(Column_name [default Default_value] [Field_number | JSON_path] [,...n])]

- *Column_name* - the name of the column in the target table.
- *Default_value* - the default value that replaces any `NULL` value in the input file. Default value applies to all file formats. `COPY` attempts to load `NULL` from the input file when a column is omitted from the column list or when there's an empty input file field. Default value is preceded by the keyword 'default'
- *Field_number* - Applies to CSV files only. Specifies the ordinal position of the field in the input data. The field indexing starts at 1.
- *JSON_path* - Applies to JSONL files only. Specifies a JSON path expression that identifies the field to extract from each JSON object (for example, `$.CustomerName`).

When you don't specify *column_list*, `COPY` maps columns based on the source and target order: Input field 1 goes to target column 1, field 2 goes to column 2, and so on.

> **Note**
> When working with Parquet files on Warehouse in Microsoft Fabric, column names must match exactly in the source and destination. If the name of the column in target table is different than that of the column name in the parquet file, the target table column is filled with NULL.

When you don't specify a column list, `COPY` maps columns based on the source and target order: Input field 1 goes to target column 1, field 2 goes to column 2, and so on.

#### External location

Specifies where the files containing the data are staged. Currently Azure Data Lake Storage (ADLS) Gen2, Azure Blob Storage, and OneLake are supported:

- *External location* for Blob Storage: `https://<account>.blob.core.windows.net/<container>/<path>`
- *External location* for ADLS Gen2: `https://<account>.dfs.core.windows.net/<container>/<path>`
- *External location* for OneLake: `https://onelake.dfs.fabric.microsoft.com/<workspaceId>/<lakehouseId>/Files/`

Azure Data Lake Storage (ADLS) Gen2 offers better performance than Azure Blob Storage (legacy). Consider using an ADLS Gen2 account whenever possible.

> **Note**
> The `.blob` endpoint is available for ADLS Gen2 as well and currently yields the best performance. Use the `blob` endpoint when `dfs` isn't required for your authentication method.

- *Account* - The storage account name

- *Container* - The blob container name

- *Path* - the folder or file path for the data. The location starts from the container. If you specify a folder, `COPY` retrieves all files from the folder and all its subfolders. `COPY` ignores hidden folders and doesn't return files that begin with an underline (`_`) or a period (`.`) unless explicitly specified in the path. This behavior is the same even when specifying a path with a wildcard.

You can specify multiple file locations only from the same storage account and container through a comma-separated list such as:

- `https://<account>.blob.core.windows.net/<container>/<path>, https://<account>.blob.core.windows.net/<container>/<path>`

##### Wildcards

Wildcards can be included in the path:

- Wildcard path name matching is case-sensitive.
- You can escape a wildcard by using the backslash character (`\`).

> **Note**
> For best performance, avoid specifying wildcards that expand over a larger number of files. If possible, list multiple file locations instead of specifying wildcards.

##### External locations behind firewall

To access files on Azure Data Lake Storage (ADLS) Gen2 and Azure Blob Storage locations that are behind a firewall, the following prerequisites apply:

- A **workspace identity** for the Fabric workspace hosting your warehouse must be provisioned. For more information on how to set up a workspace identity, see [Workspace identity](https://learn.microsoft.com/en-us/fabric/security/workspace-identity).
- To impersonate the Fabric Workspace Identity, your Microsoft Entra ID account must be a member of a workspace role. Item permissions alone don't grant access to use the workspace identity.
- Grant access to the underlying files through [Azure role-based access control (RBAC)](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access?tabs=portal) or [data lake ACLs](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-access-control). Grant this access to the executing user when you don't specify a credential or to the workspace identity when you specify Workspace Identity.
- Your Fabric workspace hosting the warehouse must be added as a **resource instance rule**. For more information on how to add your Fabric workspace with a resource instance rule, see [Resource instance rule](https://learn.microsoft.com/en-us/fabric/security/security-trusted-workspace-access).

#### FILE_TYPE = { 'CSV' | 'JSONL' | 'PARQUET' }

`FILE_TYPE` specifies the format of the external data.

- CSV: Specifies a comma-separated values file compliant with the [RFC 4180](https://datatracker.ietf.org/doc/html/rfc4180) standard.
- JSONL: Specifies a newline-delimited JSON (JSON Lines) file, where each line is a valid JSON object.
- PARQUET: Specifies a Parquet format.

#### CREDENTIAL (IDENTITY = '', SECRET = '')

`CREDENTIAL` specifies the credential that `COPY INTO` uses when authorizing access to the external storage account or OneLake source. It doesn't change the current SQL security context or the identity that executes the statement.

In Fabric Data Warehouse:

- For public Azure Blob Storage and ADLS Gen2 accounts, the supported authentication mechanisms are Microsoft Entra ID, Shared Access Signature (SAS), and Storage Account Key (SAK).
- For Azure Blob Storage and ADLS Gen2 accounts protected by a firewall, Microsoft Entra ID and Workspace Identity are supported.
- For OneLake sources, Microsoft Entra ID and Workspace Identity are supported.

The executing user's Microsoft Entra identity is the default credential for source access. No credential needs to be specified.

- Authenticating with Shared Access Signature (SAS)
  - `IDENTITY`: A constant with a value of `Shared Access Signature`.
  - `SECRET`: The [shared access signature](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview) provides delegated access to resources in your storage account.
  - Minimum permissions required: READ and LIST.
- Authenticating with Storage Account Key
  - `IDENTITY`: A constant with a value of `Storage Account Key`.
  - `SECRET`: Storage account key.
- Use Fabric Workspace Identity
  - `IDENTITY`: A constant with a value of `Workspace Identity`.
  - `SECRET`: Not required.
  - The statement continues to run in the current user's SQL security context. The `CREDENTIAL` clause allows `COPY INTO` to impersonate the workspace identity only when authorizing access to the source. The executing user doesn't need direct permission on the source data.
  - For Azure Blob Storage and ADLS Gen2, find the workspace identity by the workspace name, and assign the **Storage Blob Data Reader** role on the storage account or container. For ADLS Gen2 directory-level access, grant the required ACL permissions.
  - For OneLake, find the workspace identity by the workspace name, add it to the workspace that contains the source data, and assign at least the Contributor workspace role.

#### ERRORFILE = Directory location

`ERRORFILE` applies to CSV and JSONL. Specifies the directory where the rejected rows and the corresponding error file should be written. You can specify the full path from the storage account or the path relative to the container. If the specified path doesn't exist, the system creates one on your behalf. A child directory is created with the name `_rejectedrows`. The `_` character ensures that the directory is escaped for other data processing unless explicitly named in the location parameter.

> **Note**
> When you pass a relative path to `ERRORFILE`, make it relative to the container path you specify in *external_location*. 

Within this directory, the warehouse creates a folder based on the time of load submission in the format `YearMonthDay -HourMinuteSecond` (for example, `20180330-173205`). In this folder, the warehouse creates a folder with the statement ID, and under that folder, two types of files are written: an error.Json file containing the reject reasons, and a row.csv file containing the rejected rows.

If `ERRORFILE` has the full path of the storage account defined, then the `ERRORFILE_CREDENTIAL` is used to connect to that storage. Otherwise, the value mentioned for `CREDENTIAL` is used. When the same credential that is used for the source data is used for `ERRORFILE`, restrictions that apply to `ERRORFILE_CREDENTIAL` also apply.

When using a firewall protected Azure Storage Account, the error file is created in the same container specified in the storage account path. When considering using the `ERRORFILE` option in this scenario, it is also required to specify the `MAXERROR` parameter. If `ERRORFILE` has the full path of the storage account defined, then the `ERRORFILE_CREDENTIAL` is used to connect to that storage. Otherwise, the value mentioned for `CREDENTIAL` is used. 

#### ERRORFILE_CREDENTIAL = (IDENTITY = '', SECRET = '')

`ERRORFILE_CREDENTIAL` applies to CSV and JSONL files. On Warehouse in Microsoft Fabric, the only supported authentication mechanism is Shared Access Signature (SAS).

- Authenticating with Shared Access Signatures (SAS)
  - `IDENTITY`: A constant with a value of `Shared Access Signature`.
  - `SECRET`: The [shared access signature](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview) provides delegated access to resources in your storage account.
- Minimum permissions required: READ, LIST, WRITE, CREATE, DELETE

> **Note**
> If you use the same storage account for your error file and specify the `ERRORFILE` path relative to the root of the container, you don't need to specify the `ERROR_CREDENTIAL`.

#### MAXERRORS = max_errors

`MAXERRORS` applies to CSV and JSONL. Specifies the maximum number of reject rows allowed in the load before the `COPY` operation fails. Each row that the `COPY` operation can't import is ignored and counted as one error. If you don't specify a maximum number of errors, the default is `0`.

In Fabric Data Warehouse, you can't use `MAXERRORS` when `FILE_TYPE` is `PARQUET`.  

#### COMPRESSION = { 'Snappy' | 'GZIP' | 'NONE'}

`COMPRESSION` is optional and specifies the data compression method for the external data.

- CSV supports GZIP.
- Parquet supports GZIP and Snappy.
- Not supported for JSONL

The `COPY` command autodetects the compression type based on the file extension when this parameter isn't specified:

- `.gz` - **GZIP**

Loading compressed files is currently only supported with parser version 1.0. 

The `COPY` command requires that gzip files don't contain any trailing garbage to operate normally. The gzip format strictly requires that files be composed of valid members without any additional information before, between, or after them. Any deviation from this format, such as the presence of trailing non-gzip data, results in the failure of the `COPY` command. To ensure `COPY` runs successfully, make sure to verify there's no trailing garbage at the end of gzip files.

#### FIELDQUOTE = '*field_quote*'

`FIELDQUOTE` only applies to CSV. Specifies a single character that is used as the quote character (string delimiter) in the CSV file. If you don't specify `FIELDQUOTE`, the quote character (`"`) is used as the quote character as defined in the RFC 4180 standard. Hexadecimal notation is also supported for `FIELDQUOTE`. Extended ASCII and multibyte characters aren't supported with UTF-8 for `FIELDQUOTE`.

> **Note**
> FIELDQUOTE characters are escaped in string columns where there's a presence of a double FIELDQUOTE (delimiter).

#### FIELDTERMINATOR = '*field_terminator*'

`FIELDTERMINATOR` only applies to CSV. Specifies the field terminator that is used in the CSV file. You can also specify the field terminator using hexadecimal notation. The field terminator can be multicharacter. The default field terminator is a (,). Extended ASCII and multibyte characters aren't supported with UTF-8 for FIELDTERMINATOR.

#### ROWTERMINATOR = '*row_terminator*'

`ROWTERMINATOR` only applies to CSV. Specifies the row terminator that is used in the CSV file. You can specify the row terminator using hexadecimal notation. The row terminator can be multicharacter. The default terminators are `\r\n`, `\n`, and `\r`.

The `COPY` command prefixes the `\r` character when specifying `\n` (newline) resulting in `\r\n`. To specify only the `\n` character, use hexadecimal notation (`0x0A`). When specifying multicharacter row terminators in hexadecimal, don't specify 0x between each character.

Extended ASCII and multibyte characters aren't supported with UTF-8 for `ROWTERMINATOR`.

#### FIRSTROW = First_row_int

`FIRSTROW` only applies to CSV. Specifies the row number that is read first in all files for the `COPY` command. Values start from `1`, which is the default value. If you set the value to `2`, the first row in every file (header row) is skipped when the data is loaded. Rows are skipped based on the existence of row terminators.

#### DATEFORMAT = { 'mdy' | 'dmy' | 'ymd' | 'ydm' | 'myd' | 'dym' }

DATEFORMAT applies to CSV and JSONL. Specifies the date format of the date mapping to SQL Server date formats. For an overview of all Transact-SQL date and time data types and functions, see [Date and Time Data Types and Functions (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/date-and-time-data-types-and-functions-transact-sql). DATEFORMAT within the `COPY` command takes precedence over [DATEFORMAT configured at the session level](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-dateformat-transact-sql).

#### ENCODING = { 'UTF8' | 'UTF16' }

`ENCODING` applies to CSV and JSONL. Default is UTF8. Specifies the data encoding standard for the files loaded by the `COPY` command.

#### PARSER_VERSION = { '1.0' | '2.0' }

`PARSER_VERSION` only applies to CSV files. The default value is 2.0. `PARSER_VERSION` specifies the file parser used for ingestion when the source file type is CSV. The 2.0 parser offers improved performance for ingestion of CSV files.  

Parser version 2.0 has the following limitations: 

- Compressed CSV files aren't supported.
- Files with UTF-16 encoding aren't supported.
- Multicharacter or multibyte `ROWTERMINATOR`, `FIELDTERMINATOR`, or `FIELDQUOTE` isn't supported. However, `\r\n` is accepted as a default `ROWTERMINATOR`.

When you use parser version 1.0 with UTF-8 files, multibyte and multicharacter terminators aren't supported for `FIELDTERMINATOR`. 

Parser version 1.0 is available for backward compatibility only. Use it only when you encounter these limitations.  

> **Note**
> When you use `COPY INTO` with compressed CSV files or files with UTF-16 encoding, `COPY INTO` automatically switches to `PARSER_VERSION` 1.0, without user action required. For multicharacter terminators on `FIELDTERMINATOR` or `ROWTERMINATOR`, the `COPY INTO` statement fails. Use `PARSER_VERSION = '1.0'` if you need multicharacter separators.

#### MATCH_COLUMN_COUNT = { 'ON' | 'OFF' }

`MATCH_COLUMN_COUNT` only applies to CSV files. The default value is `OFF`. It specifies if the `COPY` command should check if the column count rows in source files match the column count of the destination table. The following behavior applies: 

- If `MATCH_COLUMN_COUNT` is `OFF`:
  - The command ignores exceeding columns from source rows.
    - The command inserts `NULL` values in nullable columns for rows with fewer columns.
  - If a value isn't provided to a non-nullable column, the `COPY` command fails.
- If `MATCH_COLUMN_COUNT` is `ON`:
  - The `COPY` command checks if the column count on each row in each file from the source matches the column count of the destination table.
- If there's a column count mismatch, the `COPY` command fails.

> **Note**
> `MATCH_COLUMN_COUNT` works independently from `MAXERRORS`. A column count mismatch causes `COPY INTO` to fail regardless of `MAXERRORS`.

#### IDENTITY_INSERT = { 'ON' | 'OFF' }

`IDENTITY_INSERT` specifies whether the identity value or values in the imported data file are to be used for the identity column. If `IDENTITY_INSERT` is `OFF` (default), the identity values for this column are not imported. Note the following behavior with the COPY command:

- If `IDENTITY_INSERT` is OFF, and table has an identity column
  - You must specify a column list that doesn't map an input field to the identity column.
- If `IDENTITY_INSERT` is ON, and table has an identity column
  - If you pass a column list, it must map an input field to the identity column.
- Default value isn't supported for the IDENTITY column in the column list.
- You can set `IDENTITY_INSERT` for only one table at a time.

For more information about IDENTITY columns in Fabric Data Warehouse, refer to [IDENTITY columns in Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/identity).
