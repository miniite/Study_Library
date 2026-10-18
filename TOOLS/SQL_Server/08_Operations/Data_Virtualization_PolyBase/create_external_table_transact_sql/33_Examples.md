---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql/33_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL) - Examples

[← Limitations](<32_Limitations.md>) · [overview ↑](<_index.md>) · section 33/33 of [CREATE EXTERNAL TABLE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 33/33)** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. Create an external table targeting a Parquet file available on OneLake in Microsoft Fabric

```sql
CREATE EXTERNAL DATA SOURCE [MainLakeHouse]
WITH (
    LOCATION = 'abfss://<WorkspaceID>@<tenant>.dfs.fabric.microsoft.com/<Lakehouse_id'
);
GO

CREATE EXTERNAL FILE FORMAT [Parquetff]
WITH (
    FORMAT_TYPE = PARQUET
);
GO

CREATE EXTERNAL TABLE Customer_parquet
(
    CustomerKey INT,
    GeoAreaKey INT,
    StartDT DATETIME2,
    EndDT DATETIME2,
    Continent NVARCHAR (50),
    Gender NVARCHAR (10),
    Title NVARCHAR (10),
    GivenName NVARCHAR (100),
    MiddleInitial VARCHAR (2),
    Surname NVARCHAR (100),
    StreetAddress NVARCHAR (200),
    City NVARCHAR (100),
    State NVARCHAR (100),
    StateFull NVARCHAR (100),
    ZipCode NVARCHAR (20),
    Country_Region NCHAR (2),
    CountryFull NVARCHAR (100),
    Birthday DATETIME2,
    Age INT,
    Occupation NVARCHAR (100),
    Company NVARCHAR (100),
    Vehicle NVARCHAR (100),
    Latitude DECIMAL (10, 6),
    Longitude DECIMAL (10, 6)
)
WITH (
    DATA_SOURCE = MainLakeHouse,
    LOCATION = '/Files/parquet/customer.parquet',
    FILE_FORMAT = [parquetff]
);
GO

SELECT *
FROM Customer_parquet;
```

## Related content

- [Data virtualization (preview)](https://learn.microsoft.com/en-us/fabric/database/sql/data-virtualization)
- [CREATE DATABASE SCOPED CREDENTIAL (Transact-SQL)](<../../Security/create_database_scoped_credential_transact_sq/_index.md>)
- [CREATE EXTERNAL FILE FORMAT (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql)
