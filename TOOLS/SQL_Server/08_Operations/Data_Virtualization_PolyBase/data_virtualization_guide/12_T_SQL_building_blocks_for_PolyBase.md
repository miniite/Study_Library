---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/12_T_SQL_building_blocks_for_PolyBase"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - T-SQL building blocks for PolyBase - Useful metadata functions

[← T-SQL building blocks for PolyBase - BULK INSERT vs. OPENROWSET(BULK): Which one should I use?](<11_T_SQL_building_blocks_for_PolyBase.md>) · [Performance, troubleshooting, and best practices →](<13_Performance_troubleshooting_and_be.md>) · section 12/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you query external files by using `OPENROWSET` or external tables, use the built-in functions and procedures to inspect file metadata, discover schemas, and implement partition-aware queries.

#### filepath() and filename()

The `filepath()` and `filename()` functions return parts of the file path or the file name for each row in the result set. They're especially useful for:

- **Partition elimination**: Filter on folder segments (for example, year/month/day partitions) so the engine reads only the matching files instead of scanning everything.

- **Exposing source metadata**: Include the originating file name or path as a column in the query results, which is helpful for auditing or debugging.

| Function | Returns | Example |
| --- | --- | --- |
| `filename()` | The file name (including extension) of the source file for each row | `sales_2025_01.parquet` |
| `filepath(N)` | The *N*th folder segment from the wildcard (`*`) in the `BULK` path, where *N* starts at 1 | For path `sales/2025/01/*.parquet`, `filepath(1)` returns `2025`, `filepath(2)` returns `01` |

**Applies to**: Azure SQL Database, Azure SQL Managed Instance, SQL Server 2022 (16.x) and later versions, SQL database in Fabric.

This example query uses `filepath()` for partition elimination and `filename()` to identify source files. It only reads files under the `/2025/` folder, and only reads files under the `/06/` subfolder.

```sql
SELECT result.filename() AS SourceFile,
       result.filepath(1) AS [Year],
       result.filepath(2) AS [Month],
       *
FROM OPENROWSET (
    BULK 'abs://mycontainer@mystorageaccount.blob.core.windows.net/data/sales/*/*/*.parquet',
    FORMAT = 'PARQUET'
) AS result
WHERE result.filepath(1) = '2025' 
      AND result.filepath(2) = '06';
```

> **Tip**
> Place `filepath()` filters in the `WHERE` clause rather than in a subquery or CTE. When the filter is in the `WHERE` clause, the engine can perform partition elimination at the file scan level, which significantly reduces I/O.

#### sp_describe_first_result_set - discover OPENROWSET column types

When you use `OPENROWSET` with Parquet files, the engine infers column data types automatically (schema inference). The inferred types might be larger than necessary. For example, character columns are often inferred as **varchar(8000)** because Parquet metadata doesn't include a maximum length. This choice can degrade performance and consume more memory.

Use `sp_describe_first_result_set` to inspect the inferred schema *before* you finalize your query. After you see the inferred types, specify narrower types in a `WITH` clause to improve performance.

- **Step 1**: Inspect the inferred schema.

  ```sql
  EXECUTE sp_describe_first_result_set N'
  SELECT *
  FROM OPENROWSET(
      BULK ''abs://mycontainer@mystorageaccount.blob.core.windows.net/data/sales/*.parquet'',
      FORMAT = ''PARQUET''
  ) AS result';
  ```

  The output shows each column's name, inferred data type, max length, precision, and scale. If you see **varchar(8000)** where a **varchar(100)** would suffice, override it.

- **Step 2**: Use explicit types for better performance.

  ```sql
  SELECT TOP 100 *
  FROM OPENROWSET (
      BULK 'abs://mycontainer@mystorageaccount.blob.core.windows.net/data/sales/*.parquet',
      FORMAT = 'PARQUET'
  ) WITH (
      OrderId INT,
      OrderDate DATE,
      Amount DECIMAL (18, 2),
      Customer VARCHAR (100) -- much narrower than the inferred varchar(8000)
  ) AS result;
  ```

Schema inference only works with Parquet files. For CSV files, always specify column definitions either in a `WITH` clause (for `OPENROWSET`) or in the `CREATE EXTERNAL TABLE` statement. `sp_describe_first_result_set` is a general SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric procedure, but it's especially useful for `OPENROWSET` queries. For more information, see [sp_describe_first_result_set](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-describe-first-result-set-transact-sql).
