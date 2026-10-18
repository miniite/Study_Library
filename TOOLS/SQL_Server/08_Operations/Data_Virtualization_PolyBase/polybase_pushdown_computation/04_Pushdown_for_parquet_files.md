---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_pushdown_computation/04_Pushdown_for_parquet_files"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pushdown computations in PolyBase - Pushdown for parquet files

[← Syntax that prevents pushdown](<03_Syntax_that_prevents_pushdown.md>) · [overview ↑](<_index.md>) · section 4/4 of [Pushdown computations in PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Enable pushdown computation to improve performance of queries on your Hadoop cluster. You can select a subset of rows/columns in an external table for pushdown.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-pushdown-computation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Starting in SQL Server 2022 (16.x), PolyBase introduced support for parquet files. SQL Server is capable of performing both row and column elimination when performing pushdown with parquet.

### Supported external data sources

Parquet pushdown is supported for the following external data sources:

- S3-compatible object storage
- Azure Blob Storage
- Azure Data Lake Storage Gen2

For configuration details, see:
- [Configure PolyBase to access external data in S3-compatible object storage](<../polybase_configure_s3_compatible/_index.md>)
- [Virtualize parquet file in a S3-compatible object storage with PolyBase](<../polybase_virtualize_parquet_file.md>)

### Pushdown operations

SQL Server can push down these operations with parquet files:

- Binary comparison operators (>, >=, <=, <) for numeric, date, and time values.
- Combination of comparison operators (> AND <, >= AND <, > AND <=, <= AND >=).
- In list filter (col1 = val1 OR col1 = val2 OR vol1 = val3).
- IS NOT NULL over a column.

These items prevent pushdown for parquet files:

- Virtual columns.
- Column comparison.
- Parameter type conversion.

### Supported data types

- **bit**
- **tinyint**
- **smallint**
- **bigint**
- **real**
- **float**
- **varchar** (Bin2Collation, CodePageConversion, BinCollation)
- **nvarchar** (Bin2Collation, BinCollation)
- **binary**
- **datetime2** (default and 7-digit precision)
- **date**
- **time** (default and 7-digit precision)
- **numeric** \*

\* Supported when parameter scale aligns with column scale, or when parameter is explicitly cast to **decimal**.

### Data types that prevent parquet pushdown

- **money**
- **smallmoney**
- **datetime**
- **smalldatetime**

### Partition elimination with folder structures

PolyBase can use folder structures for partition elimination, reducing the amount of data scanned during queries. When you organize parquet files in hierarchical folders (such as by year, month, or other partitioning keys), PolyBase can skip entire folders that don't match your query predicates.

For example, if you structure your data as:

```
/data/year=2024/month=01/*.parquet
/data/year=2024/month=02/*.parquet
/data/year=2025/month=01/*.parquet
```

You can query specific partitions using wildcards in `OPENROWSET` or external table locations:

```sql
-- Query only January 2025 data
SELECT *
FROM OPENROWSET(
    BULK '/data/year=2025/month=01/*.parquet',
    DATA_SOURCE = 's3_ds',
    FORMAT = 'PARQUET'
) AS [data];
```

For dynamic folder elimination, query a broader folder path and use `filepath()` predicates to eliminate partitions at runtime:

```sql
SELECT
    r.filepath(1) AS [year],
    r.filepath(2) AS [month],
    COUNT_BIG(*) AS [rows]
FROM OPENROWSET(
    BULK '/data/year=*/month=*/*.parquet',
    DATA_SOURCE = 's3_ds',
    FORMAT = 'PARQUET'
) WITH (
    customer_id INT,
    amount DECIMAL(10, 2)
) AS [r]
WHERE
    r.filepath(1) = '2025'
    AND r.filepath(2) = '01'
GROUP BY
    r.filepath(1),
    r.filepath(2);
```

This approach combines folder-level partition elimination with parquet file-level pushdown for optimal query performance. For a complete tutorial on querying parquet files with folder patterns, see [Virtualize parquet file in a S3-compatible object storage with PolyBase](<../polybase_virtualize_parquet_file.md>).

## Examples

### Force pushdown

```sql
SELECT * FROM [dbo].[SensorData]
WHERE Speed > 65
OPTION (FORCE EXTERNALPUSHDOWN);
```

### Disable pushdown

```sql
SELECT * FROM [dbo].[SensorData]
WHERE Speed > 65
OPTION (DISABLE EXTERNALPUSHDOWN);
```

## Related content

- [PolyBase overview](<../overview/_index.md>)
- [How to tell if external pushdown occurred](<../polybase_how_to_tell_pushdown_computation/_index.md>)
- [Configure PolyBase to access external data in S3-compatible object storage](<../polybase_configure_s3_compatible/_index.md>)
- [Virtualize parquet file in a S3-compatible object storage with PolyBase](<../polybase_virtualize_parquet_file.md>)
