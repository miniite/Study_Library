---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/copy_into_transact_sql/12_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# COPY INTO (Transact-SQL) - Examples

[← COPY INTO source limitations](<11_COPY_INTO_source_limitations.md>) · [overview ↑](<_index.md>) · section 12/12 of [COPY INTO (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/12)** - Use the COPY statement in Azure Synapse Analytics and Warehouse in Microsoft Fabric to load data from Azure Storage and OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For more information on using `COPY INTO` on your Warehouse in Microsoft Fabric, see [Ingest data into your Warehouse in Microsoft Fabric using the COPY statement](https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data-copy).

### A. Load from a public storage account

The following example shows the simplest form of the `COPY` command, which loads data from a public storage account. For this example, the `COPY` statement's defaults match the format of the line item CSV file.

```sql
COPY INTO dbo.[lineitem]
FROM 'https://unsecureaccount.blob.core.windows.net/customerdatasets/folder1/lineitem.csv'
```

The default values of the `COPY` command are:

- `MAXERRORS = 0`
- `COMPRESSION` (default is uncompressed)
- `FIELDQUOTE = '"'`
- `FIELDTERMINATOR = ','`
- `ROWTERMINATOR = '\n'`

    > **Important**
    > `COPY` treats `\n` as `\r\n` internally. For more information, see the `ROWTERMINATOR` section.

- `FIRSTROW = 1`
- `ENCODING = 'UTF8'`
- `FILE_TYPE = 'CSV'`

<a id="b-load-authenticating-via-share-access-signature-sas"></a>

### B. Load authenticating via Shared Access Signature (SAS)

The following example loads files that use the line feed as a row terminator, such as a UNIX output. This example also uses a SAS key to authenticate to Azure Blob Storage.

```sql
COPY INTO test_1
FROM 'https://myaccount.blob.core.windows.net/myblobcontainer/folder1/'
WITH (
    FILE_TYPE = 'CSV',
    CREDENTIAL=(IDENTITY= 'Shared Access Signature', SECRET='<Your_SAS_Token>'),
    FIELDQUOTE = '"',
    FIELDTERMINATOR = ';',
    ROWTERMINATOR = '0X0A',
    ENCODING = 'UTF8',
    MAXERRORS = 10,
    ERRORFILE = '/errorsfolder'--path starting from the storage container
)
```

### C. Load with a column list with default values authenticating via Storage Account Key (SAK)

This example loads files specifying a column list with default values.

```sql
--Note when specifying the column list, input field numbers start from 1
COPY INTO test_1 (Col_one default 'myStringDefault' 1, Col_two default 1 3)
FROM 'https://myaccount.blob.core.windows.net/myblobcontainer/folder1/'
WITH (
    FILE_TYPE = 'CSV',
    CREDENTIAL=(IDENTITY= 'Storage Account Key', SECRET='<Your_account_key>'),
    FIELDQUOTE = '"',
    FIELDTERMINATOR=',',
    ROWTERMINATOR='0x0A',
    ENCODING = 'UTF8',
    FIRSTROW = 2
)
```

### D. Load Parquet

This example uses a wildcard to load all Parquet files under a folder by using the executing user's Entra ID.

```sql
COPY INTO test_parquet
FROM 'https://myaccount.blob.core.windows.net/myblobcontainer/folder1/*.parquet'
WITH (
    FILE_TYPE = 'PARQUET'
)
```

### E. Load JSONL

This example uses a wildcard to load all JSONL files under a folder by using the executing user's Entra ID.

```sql
COPY INTO test_jsonl
FROM 'https://myaccount.blob.core.windows.net/myblobcontainer/folder1/*.jsonl'
WITH (
    FILE_TYPE = 'JSONL'
)
```

### F. Map column names to field paths in JSONL documents

The following example shows a JSON Lines (JSONL) file, where each line represents a single JSON object:

```json
{"CountryKey": 0, "CountryName": "ALGERIA", "RegionID": 0, "Population": 34800000}
{"CountryKey": 1, "CountryName": "ARGENTINA", "RegionID": 1, "Population": 46044703}
{"CountryKey": 2, "CountryName": "BRAZIL", "RegionID": 1, "Population": 203080756}
```

In `COPY INTO`, you can map table columns to specific JSON fields by using JSON path expressions. This mapping lets you ingest only the required fields from the source data.

```sql 
COPY INTO Countries (
  CountryID '$.CountryKey', 
  CountryName '$.CountryName', 
  RegionID '$.RegionKey', 
  Population '$.Population'
)
FROM 'https://myaccount.blob.core.windows.net/myblobcontainer/folder1/countries.jsonl'
WITH (   
    FILE_TYPE = 'JSONL' 
)
```

### G. Load data by specifying wildcards and multiple files

```sql
COPY INTO t1
FROM
'https://myaccount.blob.core.windows.net/myblobcontainer/folder0/*.txt',
    'https://myaccount.blob.core.windows.net/myblobcontainer/folder1'
WITH (
    FILE_TYPE = 'CSV',
    CREDENTIAL=(IDENTITY= 'Shared Access Signature', SECRET='<Your_SAS_Token>')
    FIELDTERMINATOR = '|'
)
```

<a id="f-load-data-from-onelake"></a>

### H. Load data from OneLake

```sql
COPY INTO t1
FROM 'https://onelake.dfs.fabric.microsoft.com/<workspaceId>/<lakehouseId>/Files/*.csv'
WITH (
    FILE_TYPE = 'CSV',
    FIRSTROW = 2
);
```

### I. Load data from ADLS Gen2 using Fabric Workspace Identity

The following example runs `COPY INTO` in the current user's SQL security context and impersonates the Fabric Workspace Identity to access a CSV file in ADLS Gen2. Assign the workspace identity the **Storage Blob Data Reader** role on the source storage account or container. The executing user must have at least the Viewer workspace role and `INSERT` permission on the target table.

```sql
COPY INTO dbo.SalesOrders
FROM 'https://<storage-account>.dfs.core.windows.net/<container>/orders/*.csv'
WITH (
    FILE_TYPE = 'CSV',
    FIRSTROW = 2,
    CREDENTIAL = (IDENTITY = 'Workspace Identity')
);
```

### J. Load data from OneLake using Fabric Workspace Identity

The following example runs `COPY INTO` in the current user's SQL security context and impersonates the Fabric Workspace Identity to access a CSV file in OneLake. The executing user must have at least the Viewer workspace role and `INSERT` permission on the target table, but doesn't need direct permission on the source file.

```sql
COPY INTO dbo.SalesOrders
FROM 'https://onelake.dfs.fabric.microsoft.com/<workspace-id>/<item-id>/Files/orders/*.csv'
WITH (
    FILE_TYPE = 'CSV',
    FIRSTROW = 2,
    CREDENTIAL = (IDENTITY = 'Workspace Identity')
);
```

### K. Load data into IDENTITY columns with IDENTITY_INSERT

`COPY INTO` options override any session-level setting for `IDENTITY_INSERT`.

```sql
COPY INTO dbo.Employees (EmployeeID 1, FirstName 2, LastName 3)
FROM 'https://myaccount.blob.core.windows.net/myblobcontainer/folder1/'
WITH (
    FILE_TYPE = 'CSV',
    IDENTITY_INSERT = 'ON'
);
```

## Related content

- [Ingest data into your Warehouse in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data)
- [Ingest data into your Warehouse using the COPY statement](https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data-copy)
