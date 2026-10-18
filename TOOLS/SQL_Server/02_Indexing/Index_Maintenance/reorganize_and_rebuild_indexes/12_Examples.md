---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/reorganize_and_rebuild_indexes/12_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize index maintenance to improve query performance and reduce resource consumption - Examples

[← Limitations](<11_Limitations.md>) · [Related content →](<13_Related_content.md>) · section 12/13 of [Optimize index maintenance to improve query performance and reduce resource consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/13)** - This article describes index maintenance concepts, and a recommended strategy to maintain indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Check the fragmentation and page density of a rowstore index

The following example determines the average fragmentation and page density for all rowstore indexes in the current database. It uses the `SAMPLED` mode to return actionable results quickly. For more accurate results, use the `DETAILED` mode. This requires scanning all index pages, and can take a long time.

```sql
SELECT OBJECT_SCHEMA_NAME(ips.object_id) AS schema_name,
       OBJECT_NAME(ips.object_id) AS object_name,
       i.name AS index_name,
       i.type_desc AS index_type,
       ips.avg_fragmentation_in_percent,
       ips.avg_page_space_used_in_percent,
       ips.page_count,
       ips.alloc_unit_type_desc
FROM sys.dm_db_index_physical_stats(DB_ID(), DEFAULT, DEFAULT, DEFAULT, 'SAMPLED') AS ips
     INNER JOIN sys.indexes AS i
         ON ips.object_id = i.object_id
        AND ips.index_id = i.index_id
ORDER BY page_count DESC;
```

The previous statement returns a result set similar to the following:

```output
schema_name  object_name           index_name                               index_type    avg_fragmentation_in_percent avg_page_space_used_in_percent page_count  alloc_unit_type_desc
------------ --------------------- ---------------------------------------- ------------- ---------------------------- ------------------------------ ----------- --------------------
dbo          FactProductInventory  PK_FactProductInventory                  CLUSTERED     0.390015600624025            99.7244625648629               3846        IN_ROW_DATA
dbo          DimProduct            PK_DimProduct_ProductKey                 CLUSTERED     0                            89.6839757845318               497         LOB_DATA
dbo          DimProduct            PK_DimProduct_ProductKey                 CLUSTERED     0                            80.7132814430442               251         IN_ROW_DATA
dbo          FactFinance           NULL                                     HEAP          0                            99.7982456140351               239         IN_ROW_DATA
dbo          ProspectiveBuyer      PK_ProspectiveBuyer_ProspectiveBuyerKey  CLUSTERED     0                            98.1086236718557               79          IN_ROW_DATA
dbo          DimCustomer           IX_DimCustomer_CustomerAlternateKey      NONCLUSTERED  0                            99.5197553743514               78          IN_ROW_DATA
```

For more information, see [sys.dm_db_index_physical_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-index-physical-stats-transact-sql).

### Check the fragmentation of a columnstore index

The following example determines the average fragmentation for all columnstore indexes with compressed row groups in the current database.

```sql
WITH columnstore_row_group_partition
AS (SELECT object_id,
           index_id,
           partition_number,
           SUM(deleted_rows) AS partition_deleted_rows,
           SUM(total_rows) AS partition_total_rows
    FROM sys.dm_db_column_store_row_group_physical_stats
    WHERE state_desc = 'COMPRESSED'
    GROUP BY object_id, index_id, partition_number),
             /* For nonclustered columnstore, include rows in the delete buffer */
             columnstore_internal_partition
AS (SELECT object_id,
           index_id,
           partition_number,
           SUM(rows) AS delete_buffer_rows
    FROM sys.internal_partitions
    WHERE internal_object_type_desc = 'COLUMN_STORE_DELETE_BUFFER'
    GROUP BY object_id, index_id, partition_number)
SELECT OBJECT_SCHEMA_NAME(i.object_id) AS schema_name,
       OBJECT_NAME(i.object_id) AS object_name,
       i.name AS index_name,
       i.type_desc AS index_type,
       crgp.partition_number,
       100.0 * (ISNULL(crgp.partition_deleted_rows + ISNULL(cip.delete_buffer_rows, 0), 0)) / NULLIF (crgp.partition_total_rows, 0) AS avg_fragmentation_in_percent
FROM sys.indexes AS i
     INNER JOIN columnstore_row_group_partition AS crgp
         ON i.object_id = crgp.object_id
        AND i.index_id = crgp.index_id
     LEFT OUTER JOIN columnstore_internal_partition AS cip
         ON i.object_id = cip.object_id
        AND i.index_id = cip.index_id
        AND crgp.partition_number = cip.partition_number
ORDER BY schema_name, object_name, index_name, partition_number, index_type;
```

The previous statement returns a result set similar to the following output:

```output
schema_name  object_name            index_name                           index_type                avg_fragmentation_in_percent
------------ ---------------------- ------------------------------------ ------------------------- ----------------------------
Sales        InvoiceLines           NCCX_Sales_InvoiceLines              NONCLUSTERED COLUMNSTORE  0.000000000000000
Sales        OrderLines             NCCX_Sales_OrderLines                NONCLUSTERED COLUMNSTORE  0.000000000000000
Warehouse    StockItemTransactions  CCX_Warehouse_StockItemTransactions  CLUSTERED COLUMNSTORE     4.225346161484279
```

<a id="SSMSProcedureReorg"></a>

### Maintain indexes using SQL Server Management Studio

#### Reorganize or rebuild an index

1. In **Object Explorer**, expand the database that contains the table on which you want to reorganize an index.
1. Expand the **Tables** folder.
1. Expand the table on which you want to reorganize an index.
1. Expand the **Indexes** folder.
1. Right-click the index you want to reorganize and select **Reorganize**.
1. In the **Reorganize Indexes** dialog box, verify that the correct index is in the **Indexes to be reorganized** grid and select **OK**.
1. Select the **Compact large object column data** check box to specify that all pages that contain large object (LOB) data are also compacted.
1. Select **OK**.

#### Reorganize all indexes in a table

1. In **Object Explorer**, expand the database that contains the table on which you want to reorganize the indexes.
1. Expand the **Tables** folder.
1. Expand the table on which you want to reorganize the indexes.
1. Right-click the **Indexes** folder and select **Reorganize All**.
1. In the **Reorganize Indexes** dialog box, verify that the correct indexes are in the **Indexes to be reorganized**. To remove an index from the **Indexes to be reorganized** grid, select the index and then press the Delete key.
1. Select the **Compact large object column data** check box to specify that all pages that contain large object (LOB) data are also compacted.
1. Select **OK**.

<a id="TsqlProcedureReorg"></a>

### Maintain indexes using Transact-SQL

> **Note**
> For more examples about using Transact-SQL to rebuild or reorganize indexes, see [ALTER INDEX Examples - Rowstore Indexes](<../../Index_DDL_Reference/alter_index_transact_sql/12_Examples_Rowstore_indexes.md#examples-rowstore-indexes>) and [ALTER INDEX Examples - Columnstore Indexes](<../../Index_DDL_Reference/alter_index_transact_sql/11_Examples_Columnstore_indexes.md#examples-columnstore-indexes>).

#### Reorganize an index

The following example reorganizes the `IX_Employee_OrganizationalLevel_OrganizationalNode` index on the `HumanResources.Employee` table in the `AdventureWorks2025` database.

```sql
ALTER INDEX IX_Employee_OrganizationalLevel_OrganizationalNode
    ON HumanResources.Employee
    REORGANIZE;
```

The following example reorganizes the `IndFactResellerSalesXL_CCI` columnstore index on the `dbo.FactResellerSalesXL_CCI` table in the `AdventureWorksDW2025` database. This command forces all closed and open row groups into columnstore.

```sql
-- This command forces all closed and open row groups into columnstore.
ALTER INDEX IndFactResellerSalesXL_CCI
    ON FactResellerSalesXL_CCI
    REORGANIZE WITH (COMPRESS_ALL_ROW_GROUPS = ON);
```

#### Reorganize all indexes in a table

The following example reorganizes all indexes on the `HumanResources.Employee` table in the `AdventureWorks2025` database.

```sql
ALTER INDEX ALL
    ON HumanResources.Employee REORGANIZE;
```

#### Rebuild an index

The following example rebuilds a single index on the `Employee` table in the `AdventureWorks2025` database.

#### Rebuild all indexes in a table

The following example rebuilds all indexes associated with the table in the `AdventureWorks2025` database using the `ALL` keyword. Three options are specified.

For more information, see [ALTER INDEX](<../../Index_DDL_Reference/alter_index_transact_sql/_index.md>).
