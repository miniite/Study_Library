---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sample_database_for_in_memory_oltp/05_Description_of_the_sample_tables_a"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sample database for in-memory OLTP - Description of the sample tables and procedures - Differences between original disk-based and the new memory-optimized tables

[← Description of the sample tables and procedures - Tables added by the sample](<04_Description_of_the_sample_tables_a.md>) · [Description of the sample tables and procedures - Stored procedures added by the sample →](<06_Description_of_the_sample_tables_a.md>) · section 5/9 of [Sample database for in-memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Learn about the In-Memory OLTP feature and its performance benefits. This sample shows memory-optimized tables and natively compiled stored procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Usually, the new tables introduced by this sample use the same columns and the same data types as the original tables. However, there are a few differences. We list the differences in this section, along with a rationale for the changes.

#### Sales.SalesOrderHeader_inmem

- *Default constraints* are supported for memory-optimized tables, and most default constraints we migrated as is. However, the original table `Sales.SalesOrderHeader` contains two default constraints that retrieve the current date, for the columns `OrderDate` and `ModifiedDate`. In a high throughput order processing workload with much concurrency, any global resource can become a point of contention. System time is such a global resource, and we have observed that it can become a bottleneck when running an In-Memory OLTP workload that inserts sales orders, in particular if the system time needs to be retrieved for multiple columns in the sales order header, and the sales order details. The problem is addressed in this sample by retrieving the system time only once for each sales order that is inserted, and use that value for the datetime columns in `SalesOrderHeader_inmem` and `SalesOrderDetail_inmem`, in the stored procedure `Sales.usp_InsertSalesOrder_inmem`.

- *Alias user-defined data types (UDTs)* - The original table uses two alias UDTs `dbo.OrderNumber` and `dbo.AccountNumber`, for the columns `PurchaseOrderNumber` and `AccountNumber`, respectively. SQL Server 2016 (13.x) doesn't support alias UDT for memory-optimized tables, thus the new tables use system data types nvarchar(25) and nvarchar(15), respectively.

- *Nullable columns in index keys* - In the original table, the column `SalesPersonID` is nullable, while in the new tables the column isn't nullable and has a default constraint with value (-1). This circumstance is because indexes on memory-optimized tables can't have nullable columns in the index key; -1 is a surrogate for NULL in this case.

- *Computed columns* - The computed columns `SalesOrderNumber` and `TotalDue` are omitted, as SQL Server 2016 (13.x) doesn't support computed columns in memory-optimized tables. The new view `Sales.vSalesOrderHeader_extended_inmem` reflects the columns `SalesOrderNumber` and `TotalDue`. Therefore, you can use this view if these columns are needed.

  - **Applies to:** SQL Server 2017 (14.x).
    Beginning with SQL Server 2017 (14.x), computed columns are supported in memory-optimized tables and indexes.

- *Foreign key constraints* are supported for memory-optimized tables in SQL Server 2016 (13.x), but only if the referenced tables are also memory-optimized. Foreign keys that reference tables that are also migrated to memory-optimized are kept in the migrated tables, while other foreign keys are omitted. In addition, `SalesOrderHeader_inmem` is a hot table in the example workload, and foreign keys constraints require extra processing for all DML operations, as it requires lookups in all the other tables referenced in these constraints. Therefore, the assumption is that the app ensures referential integrity for the `Sales.SalesOrderHeader_inmem` table, and referential integrity isn't validated when rows are inserted.

- *Rowguid* - The rowguid column is omitted. While uniqueidentifier is supported for memory-optimized tables, the option ROWGUIDCOL isn't supported in SQL Server 2016 (13.x). Columns of this kind are typically used for either merge replication or tables that have filestream columns. This sample includes neither.

#### Sales.SalesOrderDetail

- *Default constraints* - similar to `SalesOrderHeader`, the default constraint requiring the system date/time isn't migrated. Instead, the stored procedure inserting sales orders takes care of inserting the current system date/time on first insert.

- *Computed columns* - the computed column `LineTotal` wasn't migrated as computed columns aren't supported with memory-optimized tables in SQL Server 2016 (13.x). To access this column, use the `Sales.vSalesOrderDetail_extended_inmem` view.

- *Rowguid* - The `rowguid` column is omitted. For details see the description for the table `SalesOrderHeader`.

#### Production.Product

- *Alias UDTs* - the original table uses the user-defined data type `dbo.Flag`, which is equivalent to the system data type bit. The migrated table uses the bit data type instead.

- *Rowguid* - The `rowguid` column is omitted. For details see the description for the table `SalesOrderHeader`.

#### Sales.SpecialOffer

- *Rowguid* - The `rowguid` column is omitted. For details see the description for the table `SalesOrderHeader`.

#### Sales.SpecialOfferProduct

- *Rowguid* - The `rowguid` column is omitted. For details see the description for the table `SalesOrderHeader`.

#### Considerations for indexes on memory-optimized tables

The baseline index for memory-optimized tables is the NONCLUSTERED index, which supports point lookups (index seek on equality predicate), range scans (index seek in inequality predicate), full index scans, and ordered scans. In addition, NONCLUSTERED indexes support searching on leading columns of the index key. In fact memory-optimized NONCLUSTERED indexes support all the operations supported by disk-based NONCLUSTERED indexes, with the only exception being backward scans. Therefore, using NONCLUSTERED indexes is a safe choice for your indexes.

HASH indexes can be used to further optimize the workload. They are optimized for point lookups and row inserts. However, one must consider that they don't support range scans, ordered scans, or search on leading index key columns. Therefore, care needs to be taken when using these indexes. In addition, it's necessary to specify the `bucket_count` at create time. It should usually be set at between one and two times the number of index key values, but overestimating is usually not a problem.

For more information:

- [Guidelines for online index operations](<../../../02_Indexing/Index_Maintenance/guidelines_for_online_index_operations/_index.md>)
- [Choosing the right bucket_count](https://sqlserver-help.com/tag/bucket_count/)
- [Indexes on Memory-Optimized Tables](<../../../02_Indexing/Memory_Optimized_Indexes/indexes_for_memory_optimized_tables/_index.md>)

The indexes on the migrated tables were tuned for the demo sales order processing workload. The workload relies on inserts and point lookups in the tables `Sales.SalesOrderHeader_inmem` and `Sales`.`SalesOrderDetail_inmem`, and it also relies on point lookups on the primary key columns in the tables `Production.Product_inmem` and `Sales.SpecialOffer_inmem`.

`Sales.SalesOrderHeader_inmem` has three indexes, which are all HASH indexes for performance reasons, and because no ordered or range scans are needed for the workload.

- HASH index on (`SalesOrderID`): bucket_count is sized at 10 million (rounded up to 16 million), because the expected number of sales orders is 10 million

- HASH index on (`SalesPersonID`): bucket_count is 1 million. The data set provided doesn't have many sales persons. But this large bucket_count allows for future growth. Plus you don't pay a performance penalty for point lookups if the bucket_count is oversized.

- HASH index on (`CustomerID`): bucket_count is 1 million. The data set provided doesn't have a lot of customers, but this allows for future growth.

`Sales.SalesOrderDetail_inmem` has three indexes, which are all HASH indexes for performance reasons, and because no ordered or range scans are needed for the workload.

- HASH index on (`SalesOrderID`, `SalesOrderDetailID`): this is the primary key index, and even though lookups on (`SalesOrderID`, `SalesOrderDetailID`) are infrequent, using a hash index for the key speeds up row inserts. The bucket_count is sized at 50 million (rounded up to 67 million): the expected number of sales orders is 10 million, and this is sized to have an average of five items per order

- HASH index on (`SalesOrderID`): lookups by sales order are frequent: you want to find all the line items corresponding to a single order. bucket_count is sized at 10 million (rounded up to 16 million), because the expected number of sales orders is 10 million

- HASH index on (`ProductID`): bucket_count is 1 million. The data set provided doesn't have a lot of products, but this allows for future growth.

`Production.Product_inmem` has three indexes

- HASH index on (`ProductID`): lookups on `ProductID` are in the critical path for the demo workload, therefore this is a hash index

- NONCLUSTERED index on (`Name`): this allows ordered scans of product names

- NONCLUSTERED index on (`ProductNumber`): this allows ordered scans of product numbers

`Sales.SpecialOffer_inmem` has one HASH index on (`SpecialOfferID`): point lookups of special offers are in the critical part of the demo workload. The `bucket_count` is sized at 1 million to allow for future growth.

`Sales.SpecialOfferProduct_inmem` isn't referenced in the demo workload, and thus there's no apparent need to use hash indexes on this table to optimize the workload - the indexes on (`SpecialOfferID`, `ProductID`) and (`ProductID`) are NONCLUSTERED.

In the previous example, some of the bucket counts are oversized, but not the bucket counts for the indexes on `SalesOrderHeader_inmem` and `SalesOrderDetail_inmem`: they're sized for just 10 million sales orders. This was done to allow installing the sample on systems with low memory availability, although in those cases the demo workload fails with an out-of-memory error. If you do want to scale well beyond 10 million sales orders, feel free to increase the bucket counts accordingly.

#### Considerations for memory utilization

Memory utilization in the sample database, both before and after running the demo workload, is discussed in the Section [Memory utilization for the memory-optimized tables](#memory-utilization-for-the-memory-optimized-tables).
