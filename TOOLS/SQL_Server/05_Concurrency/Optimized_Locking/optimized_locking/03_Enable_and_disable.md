---
id: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking/optimized_locking/03_Enable_and_disable"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized locking - Enable and disable

[← Availability](<02_Availability.md>) · [Locking overview →](<04_Locking_overview.md>) · section 3/9 of [Optimized locking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn about the optimized locking enhancement to the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To enable or disable optimized locking for a SQL Server database, use the `ALTER DATABASE ... SET OPTIMIZED_LOCKING = ON | OFF` command. For more information, see [ALTER DATABASE SET options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#optimized_locking--on--off-).

Optimized locking builds on other database features:

- You must enable [accelerated database recovery (ADR)](https://learn.microsoft.com/en-us/sql/relational-databases/accelerated-database-recovery-concepts) on a database before you can enable optimized locking. Conversely, to disable ADR, you must disable optimized locking first if it's enabled.
- For the most benefit from optimized locking, [read committed snapshot isolation (RCSI)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#read_committed_snapshot--on--off-) should be enabled for the database. The [LAQ](#lock-after-qualification-laq) component of optimized locking is in effect only if RCSI is enabled.

ADR is always enabled in Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. RCSI is enabled by default in Azure SQL Database and SQL database in Microsoft Fabric.

To verify that these options are enabled for your current database, connect to the database and run the following T-SQL query:

```sql
SELECT database_id,
       name,
       is_accelerated_database_recovery_on,
       is_read_committed_snapshot_on,
       is_optimized_locking_on
FROM sys.databases
WHERE name = DB_NAME();
```

### Is optimized locking enabled?

Optimized locking is enabled per database. Connect to your database, then use the following query to check if optimized locking is enabled:

```sql
SELECT DATABASEPROPERTYEX(DB_NAME(), 'IsOptimizedLockingOn') AS is_optimized_locking_enabled;
```

| Result | Description |
| --- | --- |
| `0` | Optimized locking is disabled. |
| `1` | Optimized locking is enabled. |
| `NULL` | Optimized locking isn't available. |

You can also use the [sys.databases](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-databases-transact-sql) catalog view. For example, to see if optimized locking is enabled for all databases, execute the following query:

```sql
SELECT database_id,
       name,
       is_optimized_locking_on
FROM sys.databases;
```
