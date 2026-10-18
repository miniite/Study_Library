---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/configure_parallel_index_operations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/configure-parallel-index-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure parallel index operations

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/configure-parallel-index-operations)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the max degree of parallelism and learn how to modify this setting in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/configure-parallel-index-operations](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/configure-parallel-index-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article defines max degree of parallelism and explains how to modify this setting in SQL Server by using SQL Server Management Studio or Transact-SQL.

On multiprocessor systems that are running SQL Server Enterprise or higher, index statements might use multiple processors (CPUs) to perform the scan, sort, and index operations associated with the index statement just like other queries do. The number of CPUs used to run a single index statement is determined by the [max degree of parallelism](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option) server configuration option, the current workload, and the index statistics.

The max degree of parallelism option determines the maximum number of processors to use in parallel plan execution. If the SQL Server Database Engine detects that the system is busy, the degree of parallelism of the index operation is automatically reduced before statement execution starts. The Database Engine can also reduce the degree of parallelism if the leading key column of a non-partitioned index has a limited number of distinct values or the frequency of each distinct value varies significantly. For more information, see [Query Processing Architecture Guide](<../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/27_Parallel_query_processing.md#parallel-query-processing>).

> **Note**
> Parallel index operations aren't available in every SQL Server edition. For a list of features supported by the editions in SQL Server, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025).

## Limitations

- The number of processors that are used by the query optimizer typically provides optimal performance. However, operations such as creating, rebuilding, or dropping very large indexes are resource intensive and can cause insufficient resources for other applications and database operations for the duration of the index operation.

  When this problem occurs, you can manually configure the maximum number of processors that are used to run the index statement by limiting the number of processors to use for the index operation.

- The `MAXDOP` index option overrides the max degree of parallelism configuration option only for the query specifying this option. The following table lists the valid integer values that can be specified with the max degree of parallelism configuration option and the `MAXDOP` index option.

  | Value | Description |
  | --- | --- |
  | 0 | Specifies that the server determines the number of CPUs that are used, depending on the current system workload. This is the default value and recommended setting. |
  | 1 | Suppresses parallel plan generation. The operation is executed serially. |
  | 2-64 | Limits the number of processors to the specified value. Fewer processors might be used depending on the current workload. If a value larger than the number of available CPUs is specified, the actual number of available CPUs is used. |

- Parallel index execution and the `MAXDOP` index option apply to the following Transact-SQL statements:

  - [CREATE INDEX](<../Index_DDL_Reference/create_index_transact_sql/_index.md>)
  - [ALTER INDEX (...) REBUILD](<../Index_DDL_Reference/alter_index_transact_sql/_index.md>)
  - [DROP INDEX](<../Index_DDL_Reference/drop_index_transact_sql/_index.md>) (This applies to clustered indexes only.)
  - [ALTER TABLE ADD (index) CONSTRAINT](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-table-constraint-transact-sql)
  - [ALTER TABLE DROP (clustered index) CONSTRAINT](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-table-constraint-transact-sql)

- The `MAXDOP` index option can't be specified in the `ALTER INDEX (...) REORGANIZE` statement.

- Memory requirements for partitioned index operations that require sorting can be greater if the Query Optimizer applies degrees of parallelism to the build operation. The higher the degrees of parallelism, the greater the memory requirement is. For more information, see [Partitioned tables and indexes](<../Partitioned_Indexes/partitioned_tables_and_indexes/_index.md>).

## Permissions

Requires `ALTER` permission on the table or view.

<a id="SSMSProcedure"></a>

## Use SQL Server Management Studio

#### Set max degree of parallelism on an index

1. In Object Explorer, select the plus sign to expand the database that contains the table on which you want to set max degree of parallelism for an index.

1. Expand the **Tables** folder.
1. Select the plus sign to expand the table on which you want to set max degree of parallelism for an index.
1. Expand the **Indexes** folder.
1. Right-click the index for which you want to set the max degree of parallelism and select **Properties**.
1. Under **Select a page**, select **Options**.
1. Select **Maximum degree of parallelism**, and then enter some value between 1 and 64.
1. Select **OK**.

<a id="TsqlProcedure"></a>

## Use Transact-SQL

### Set max degree of parallelism on an existing index

1. In **Object Explorer**, connect to an instance of Database Engine.

1. On the Standard bar, select **New Query**.

1. Copy and paste the following example into the query window and select **Execute**. This code alters the `IX_ProductVendor_VendorID` index on the `Purchasing.ProductVendor` table so that, if the server has eight or more processors, the Database Engine limits the execution of the index operation to eight or fewer processors.

   ```sql
   USE AdventureWorks2022;
   GO

   ALTER INDEX IX_ProductVendor_VendorID
       ON Purchasing.ProductVendor REBUILD WITH(MAXDOP = 8);
   GO
   ```

For more information, see [ALTER INDEX](<../Index_DDL_Reference/alter_index_transact_sql/_index.md>).

### Specify max degree of parallelism when creating a new index

1. In **Object Explorer**, connect to an instance of Database Engine.

1. On the Standard bar, select **New Query**.

1. Copy and paste the following example into the query window and select **Execute**.

   ```sql
   USE AdventureWorks2022;
   GO

   CREATE INDEX IX_ProductVendor_NewVendorID
       ON Purchasing.ProductVendor(BusinessEntityID) WITH (MAXDOP = 8);
   GO
   ```

## Related content

- [Query Processing Architecture Guide](<../../04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/27_Parallel_query_processing.md#parallel-query-processing>)
- [CREATE INDEX (Transact-SQL)](<../Index_DDL_Reference/create_index_transact_sql/_index.md>)
- [ALTER INDEX (Transact-SQL)](<../Index_DDL_Reference/alter_index_transact_sql/_index.md>)
- [DROP INDEX (Transact-SQL)](<../Index_DDL_Reference/drop_index_transact_sql/_index.md>)
- [ALTER TABLE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql)
- [ALTER TABLE table_constraint (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-table-constraint-transact-sql)
- [ALTER TABLE index_option (Transact-SQL)](<../Index_DDL_Reference/alter_table_index_option_transact_sql/_index.md>)
