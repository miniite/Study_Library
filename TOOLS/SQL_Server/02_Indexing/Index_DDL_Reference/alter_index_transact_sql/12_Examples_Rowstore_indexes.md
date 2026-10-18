---
id: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference/alter_index_transact_sql/12_Examples_Rowstore_indexes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_DDL_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ALTER INDEX (Transact-SQL) - Examples: Rowstore indexes

[← Examples: Columnstore indexes](<11_Examples_Columnstore_indexes.md>) · [Related content →](<13_Related_content.md>) · section 12/13 of [ALTER INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/13)** - Modifies an existing table or view index (rowstore, columnstore, or XML) by disabling, rebuilding, or reorganizing the index; or by setting options on the index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. Rebuild an index

The following example rebuilds a single index on the `Employee` table in the `AdventureWorks2025` database.

```sql
ALTER INDEX PK_Employee_EmployeeID ON HumanResources.Employee REBUILD;
```

### B. Rebuild all indexes on a table and specify options

The following example specifies the keyword `ALL`. This rebuilds all indexes associated with the table `Production.Product` in the `AdventureWorks2025` database. Three options are specified.

```sql
ALTER INDEX ALL ON Production.Product
REBUILD WITH (FILLFACTOR = 80, SORT_IN_TEMPDB = ON, STATISTICS_NORECOMPUTE = ON);
```

The following example adds the ONLINE option including the low priority lock option, and adds the row compression option.

**Applies to**: SQL Server 2014 (12.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

```sql
ALTER INDEX ALL ON Production.Product
REBUILD WITH
(
    FILLFACTOR = 80,
    SORT_IN_TEMPDB = ON,
    STATISTICS_NORECOMPUTE = ON,
    ONLINE = ON ( WAIT_AT_LOW_PRIORITY ( MAX_DURATION = 4 MINUTES, ABORT_AFTER_WAIT = BLOCKERS ) ),
    DATA_COMPRESSION = ROW
);
```

### C. Reorganize an index with LOB compaction

The following example reorganizes a single clustered index in the `AdventureWorks2025` database. Because the index contains a LOB data type in the leaf level, the statement also compacts all pages that contain the large object data. Specifying the `WITH (LOB_COMPACTION = ON)` option isn't required because the default value is ON.

```sql
ALTER INDEX PK_ProductPhoto_ProductPhotoID ON Production.ProductPhoto REORGANIZE WITH (LOB_COMPACTION = ON);
```

### D. Set options on an index

The following example sets several options on the index `AK_SalesOrderHeader_SalesOrderNumber` in the `AdventureWorks2025` database.

```sql
ALTER INDEX AK_SalesOrderHeader_SalesOrderNumber ON
    Sales.SalesOrderHeader
SET (
    STATISTICS_NORECOMPUTE = ON,
    IGNORE_DUP_KEY = ON,
    ALLOW_PAGE_LOCKS = ON
    ) ;
GO
```

### E. Disable an index

The following example disables a nonclustered index on the `Employee` table in the `AdventureWorks2025` database.

```sql
ALTER INDEX IX_Employee_ManagerID ON HumanResources.Employee DISABLE;
```

### F. Disable constraints

The following example disables a `PRIMARY KEY` constraint by disabling the `PRIMARY KEY` index in the `AdventureWorks2025` database. The `FOREIGN KEY` constraint on the underlying table is automatically disabled and warning message is displayed.

```sql
ALTER INDEX PK_Department_DepartmentID ON HumanResources.Department DISABLE;
```

The result set returns this warning message.

```output
Warning: Foreign key 'FK_EmployeeDepartmentHistory_Department_DepartmentID'
on table 'EmployeeDepartmentHistory' referencing table 'Department'
was disabled as a result of disabling the index 'PK_Department_DepartmentID'.
```

### G. Enable constraints

The following example enables the `PRIMARY KEY` and `FOREIGN KEY` constraints that were disabled in Example F.

The `PRIMARY KEY` constraint is enabled by rebuilding the `PRIMARY KEY` index.

```sql
ALTER INDEX PK_Department_DepartmentID ON HumanResources.Department REBUILD;
```

The `FOREIGN KEY` constraint is then enabled.

```sql
ALTER TABLE HumanResources.EmployeeDepartmentHistory
CHECK CONSTRAINT FK_EmployeeDepartmentHistory_Department_DepartmentID;
GO
```

### H. Rebuild a partitioned index

The following example rebuilds a single partition, partition number `5`, of the partitioned index `IX_TransactionHistory_TransactionDate` in the `AdventureWorks2025` database. Partition 5 is rebuilt with `ONLINE=ON` and the 10 minutes wait time for the low priority lock applies separately to every lock acquired by index rebuild operation. If during this time the lock can't be obtained to complete index rebuild, the rebuild operation statement itself is aborted, due to `ABORT_AFTER_WAIT = SELF`.

**Applies to**: SQL Server 2014 (12.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

```sql
-- Verify the partitioned indexes.
SELECT *
FROM sys.dm_db_index_physical_stats (DB_ID(),OBJECT_ID(N'Production.TransactionHistory'), NULL , NULL, NULL);
GO
--Rebuild only partition 5.
ALTER INDEX IX_TransactionHistory_TransactionDate
ON Production.TransactionHistory
REBUILD Partition = 5
   WITH (ONLINE = ON (WAIT_AT_LOW_PRIORITY (MAX_DURATION = 10 minutes, ABORT_AFTER_WAIT = SELF)));
GO
```

### I. Change the compression setting of an index

The following example rebuilds an index on a nonpartitioned rowstore table.

```sql
ALTER INDEX IX_INDEX1
ON T1
REBUILD
WITH (DATA_COMPRESSION = PAGE);
GO
```

### J. Change the setting of an index with XML compression

**Applies to**: SQL Server 2022 (16.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance.

The following example rebuilds an index on a nonpartitioned rowstore table.

```sql
ALTER INDEX IX_INDEX1
ON T1
REBUILD
WITH (XML_COMPRESSION = ON);
GO
```

For more data compression examples, see [Data compression](https://learn.microsoft.com/en-us/sql/relational-databases/data-compression/data-compression).

### K. Online resumable index rebuild

**Applies to**: SQL Server 2017 (14.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance

The following examples show how to use online resumable index rebuild.

Execute an online index rebuild as resumable operation with `MAXDOP = 1`. Executing the same command again after an index operation was paused, automatically resumes the index rebuild operation.

```sql
ALTER INDEX test_idx on test_table REBUILD WITH (ONLINE = ON, MAXDOP = 1, RESUMABLE = ON);
```

Execute an online index rebuild as resumable operation with `MAX_DURATION` set to 240 minutes.

```sql
ALTER INDEX test_idx on test_table REBUILD WITH (ONLINE = ON, RESUMABLE = ON, MAX_DURATION = 240);
```

Pause a running resumable online index rebuild.

```sql
ALTER INDEX test_idx on test_table PAUSE;
```

Resume an online index rebuild for an index rebuild that was executed as resumable operation specifying a new value for `MAXDOP` set to 4.

```sql
ALTER INDEX test_idx on test_table RESUME WITH (MAXDOP = 4);
```

Resume an online index rebuild operation for an index online rebuild that was executed as resumable. Set `MAXDOP` to 2, set the execution time for the index being running as resumable to 240 minutes, and if an index is being blocked on the lock, wait 10 minutes and after that kill all blockers.

```sql
ALTER INDEX test_idx on test_table
    RESUME WITH (MAXDOP = 2, MAX_DURATION = 240 MINUTES,
    WAIT_AT_LOW_PRIORITY (MAX_DURATION = 10, ABORT_AFTER_WAIT = BLOCKERS));
```

Abort resumable index rebuild operation that is running or paused.

```sql
ALTER INDEX test_idx on test_table ABORT;
```
