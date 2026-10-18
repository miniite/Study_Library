---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/alter_index_transact_sql/11_Examples_Columnstore_indexes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ALTER INDEX (Transact-SQL) - Examples: Columnstore indexes

[← Data compression](<10_Data_compression.md>) · [Examples: Rowstore indexes →](<12_Examples_Rowstore_indexes.md>) · section 11/13 of [ALTER INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/13)** - Modifies an existing table or view index (rowstore, columnstore, or XML) by disabling, rebuilding, or reorganizing the index; or by setting options on the index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These examples apply to columnstore indexes.

### A. REORGANIZE demo

This example demonstrates how the `ALTER INDEX REORGANIZE` command works. It creates a table that has multiple rowgroups, and then demonstrates how `REORGANIZE` merges the rowgroups.

```sql
-- Create a database
CREATE DATABASE [columnstore];
GO

-- Create a rowstore staging table
CREATE TABLE [staging] (
    AccountKey INT NOT NULL,
    AccountDescription NVARCHAR(50),
    AccountType NVARCHAR(50),
    AccountCodeAlternateKey INT
);

-- Insert 10 million rows into the staging table.
DECLARE @loop INT;
DECLARE @AccountDescription VARCHAR(50);
DECLARE @AccountKey INT;
DECLARE @AccountType VARCHAR(50);
DECLARE @AccountCode INT;

SELECT @loop = 0

BEGIN TRANSACTION

WHILE (@loop < 300000)
BEGIN
    SELECT @AccountKey = CAST(RAND() * 10000000 AS INT);
    SELECT @AccountDescription = 'accountdesc ' + CONVERT(VARCHAR(20), @AccountKey);
    SELECT @AccountType = 'AccountType ' + CONVERT(VARCHAR(20), @AccountKey);
    SELECT @AccountCode = CAST(RAND() * 10000000 AS INT);

    INSERT INTO staging
    VALUES (
        @AccountKey,
        @AccountDescription,
        @AccountType,
        @AccountCode
     );

    SELECT @loop = @loop + 1;
END

COMMIT

-- Create a table for the clustered columnstore index
CREATE TABLE cci_target (
    AccountKey INT NOT NULL,
    AccountDescription NVARCHAR(50),
    AccountType NVARCHAR(50),
    AccountCodeAlternateKey INT
);

-- Convert the table to a clustered columnstore index named inxcci_cci_target;
CREATE CLUSTERED COLUMNSTORE INDEX idxcci_cci_target ON cci_target;
```

Use the TABLOCK option to insert rows in parallel. Starting with SQL Server 2016 (13.x), the `INSERT INTO` operation can run in parallel when `TABLOCK` is used.

```sql
INSERT INTO cci_target WITH (TABLOCK)
SELECT TOP 300000 * FROM staging;
```

Run this command to see the `OPEN` delta rowgroups. The number of rowgroups depends on the degree of parallelism.

```sql
SELECT *
FROM sys.dm_db_column_store_row_group_physical_stats
WHERE object_id  = object_id('cci_target');
```

Run this command to force all `CLOSED` and `OPEN` rowgroups into the columnstore.

```sql
ALTER INDEX idxcci_cci_target ON cci_target REORGANIZE WITH (COMPRESS_ALL_ROW_GROUPS = ON);
```

Run this command again and you see that smaller rowgroups are merged into one compressed rowgroup.

```sql
ALTER INDEX idxcci_cci_target ON cci_target REORGANIZE WITH (COMPRESS_ALL_ROW_GROUPS = ON);
```

### B. Compress CLOSED delta rowgroups into the columnstore

This example uses the `REORGANIZE` option to compress each `CLOSED` delta rowgroup into the columnstore as a compressed rowgroup. This isn't necessary, but is useful when the tuple-mover isn't compressing `CLOSED` rowgroups fast enough.

You can run both example in the `AdventureWorksDW2025` sample database.

This sample runs `REORGANIZE` on all partitions.

```sql
ALTER INDEX cci_FactInternetSales2 ON FactInternetSales2 REORGANIZE;
```

This sample runs `REORGANIZE` on a specific partition.

```sql
-- REORGANIZE a specific partition
ALTER INDEX cci_FactInternetSales2 ON FactInternetSales2 REORGANIZE PARTITION = 0;
```

### C. Compress all OPEN AND CLOSED delta rowgroups into the columnstore

**Applies to:** SQL Server 2016 (13.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

The command `REORGANIZE WITH (COMPRESS_ALL_ROW_GROUPS = ON)` compresses each `OPEN` and `CLOSED` delta rowgroup into the columnstore as a compressed rowgroup. This empties the deltastore and forces all rows to get compressed into the columnstore. This is useful especially after performing many insert operations since these operations store the rows in one or more delta rowgroups.

`REORGANIZE` combines rowgroups to fill rowgroups up to a maximum number of rows <= 1,024,576. Therefore, when you compress all `OPEN` and `CLOSED` rowgroups you don't end up with lots of compressed rowgroups that only have a few rows in them. You want rowgroups to be as full as possible to reduce the compressed size and improve query performance.

The following examples use the `AdventureWorksDW2025` database.

This example moves all `OPEN` and `CLOSED` delta rowgroups into the columnstore index.

```sql
ALTER INDEX cci_FactInternetSales2 ON FactInternetSales2 REORGANIZE WITH (COMPRESS_ALL_ROW_GROUPS = ON);
```

This example moves all `OPEN` and `CLOSED` delta rowgroups into the columnstore index for a specific partition.

```sql
ALTER INDEX cci_FactInternetSales2 ON FactInternetSales2 REORGANIZE PARTITION = 0 WITH (COMPRESS_ALL_ROW_GROUPS = ON);
```

### D. Defragment a columnstore index online

**Doesn't apply to**: SQL Server 2012 (11.x) and SQL Server 2014 (12.x).

Starting with SQL Server 2016 (13.x), `REORGANIZE` does more than compress delta rowgroups into the columnstore. It also performs online defragmentation. First, it reduces the size of the columnstore by physically removing deleted rows when 10% or more of the rows in a rowgroup have been deleted. Then, it combines rowgroups together to form larger rowgroups that have up to the maximum of 1,024,576 rows per rowgroups. All rowgroups that are changed get recompressed.

> **Note**
> Starting with SQL Server 2016 (13.x), rebuilding a columnstore index is no longer necessary in most situations since `REORGANIZE` physically removes deleted rows and merges rowgroups. The `COMPRESS_ALL_ROW_GROUPS` option forces all `OPEN` or `CLOSED` delta rowgroups into the columnstore which previously could only be done with a rebuild. `REORGANIZE` is online and occurs in the background so queries can continue as the operation happens.

The following example performs a `REORGANIZE` to defragment the index by physically removing rows that have been logically deleted from the table, and merging rowgroups.

```sql
ALTER INDEX cci_FactInternetSales2 ON FactInternetSales2 REORGANIZE;
```

### E. Rebuild a clustered columnstore index offline

Applies to: SQL Server, Azure SQL Database, and Azure SQL Managed Instance

> **Tip**
> Starting with SQL Server 2016 (13.x) and in Azure SQL Database, we recommend using `ALTER INDEX REORGANIZE` instead of `ALTER INDEX REBUILD` for columnstore indexes.

> **Note**
> In SQL Server 2012 (11.x) and SQL Server 2014 (12.x), `REORGANIZE` is only used to compress `CLOSED` rowgroups into the columnstore. The only way to perform defragmentation operations and to force all delta rowgroups into the columnstore is to rebuild the index.

This example shows how to rebuild a clustered columnstore index and force all delta rowgroups into the columnstore. This first step prepares a table `FactInternetSales2` in the `AdventureWorksDW2025` database with a clustered columnstore index, and inserts data from the first four columns.

```sql
CREATE TABLE dbo.FactInternetSales2 (
    ProductKey [int] NOT NULL,
    OrderDateKey [int] NOT NULL,
    DueDateKey [int] NOT NULL,
    ShipDateKey [int] NOT NULL);

CREATE CLUSTERED COLUMNSTORE INDEX cci_FactInternetSales2
ON dbo.FactInternetSales2;

INSERT INTO dbo.FactInternetSales2
SELECT ProductKey, OrderDateKey, DueDateKey, ShipDateKey
FROM dbo.FactInternetSales;

SELECT * FROM sys.column_store_row_groups;
```

The results show one `OPEN` rowgroup, which means SQL Server waits for more rows to be added before it closes the rowgroup and moves the data to the columnstore. This next statement rebuilds the clustered columnstore index, which forces all rows into the columnstore.

```sql
ALTER INDEX cci_FactInternetSales2 ON FactInternetSales2 REBUILD;
SELECT * FROM sys.column_store_row_groups;
```

The results of the `SELECT` statement show the rowgroup is `COMPRESSED`, which means the column segments of the rowgroup are now compressed and stored in the columnstore.

### F. Rebuild a partition of a clustered columnstore index offline

**Applies to**: SQL Server 2012 (11.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

To rebuild a partition of a large clustered columnstore index, use `ALTER INDEX REBUILD` with the partition option. This example rebuilds partition 12. Starting with SQL Server 2016 (13.x), we recommend replacing `REBUILD` with `REORGANIZE`.

```sql
ALTER INDEX cci_fact3
ON fact3
REBUILD PARTITION = 12;
```

### G. Change a clustered columnstore index to use archival compression

**Doesn't apply to**: SQL Server 2012 (11.x)

You can choose to reduce the size of a clustered columnstore index even further by using the `COLUMNSTORE_ARCHIVE` data compression option. This is practical for older data that you want to keep on cheaper storage. We recommend only using this on data that isn't accessed often since decompress is slower than with the normal `COLUMNSTORE` compression.

The following example rebuilds a clustered columnstore index to use archival compression, and then shows how to remove the archival compression. The final result uses only columnstore compression.

First, prepare the example by creating a table with a clustered columnstore index. Then, compress the table further by using archival compression.

```sql
--Prepare the example by creating a table with a clustered columnstore index.
CREATE TABLE SimpleTable (
    ProductKey [int] NOT NULL,
    OrderDateKey [int] NOT NULL,
    DueDateKey [int] NOT NULL,
    ShipDateKey [int] NOT NULL
);

CREATE CLUSTERED INDEX cci_SimpleTable ON SimpleTable (ProductKey);

CREATE CLUSTERED COLUMNSTORE INDEX cci_SimpleTable
ON SimpleTable
WITH (DROP_EXISTING = ON);

--Compress the table further by using archival compression.
ALTER INDEX cci_SimpleTable ON SimpleTable
REBUILD
WITH (DATA_COMPRESSION = COLUMNSTORE_ARCHIVE);
GO
```

This sample removes the archive compression, and only uses columnstore compression.

```sql
ALTER INDEX cci_SimpleTable ON SimpleTable
REBUILD
WITH (DATA_COMPRESSION = COLUMNSTORE);
GO
```
