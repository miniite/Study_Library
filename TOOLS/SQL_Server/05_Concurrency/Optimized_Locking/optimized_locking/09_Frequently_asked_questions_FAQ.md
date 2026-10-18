---
id: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking/optimized_locking/09_Frequently_asked_questions_FAQ"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized locking - Frequently asked questions (FAQ)

[← Best practices with optimized locking](<08_Best_practices_with_optimized_lock.md>) · [overview ↑](<_index.md>) · section 9/9 of [Optimized locking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Learn about the optimized locking enhancement to the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Is optimized locking on by default in both new and existing databases?

In Azure SQL Database, Azure SQL Managed Instance<sup>[AUTD](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy#always-up-to-date-update-policy)</sup>, and SQL database in Microsoft Fabric, yes. In SQL Server 2025 (17.x) optimized locking is disabled by default but can be enabled on any user database that has accelerated database recovery enabled.

### How can I detect if optimized locking is enabled?

See [Is optimized locking enabled?](#is-optimized-locking-enabled)

### What if I want to force queries to block despite optimized locking?

If RCSI is enabled, use the `READCOMMITTEDLOCK` table hint to force blocking between two queries when optimized locking is enabled.

### Is optimized locking used on read-only secondary replicas?

No, because DML statements can't run on read-only replicas, and the corresponding row and page locks aren't taken.

### Is optimized locking used when modifying data in tempdb and in temporary tables?

Not at this time.

## Related content

- [Transaction locking and row versioning guide](<../../Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/_index.md>)
- [Read committed snapshot isolation (RCSI)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#read_committed_snapshot--on--off-)
- [sys.dm_tran_locks (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-locks-transact-sql)
- [Accelerated database recovery](https://learn.microsoft.com/en-us/sql/relational-databases/accelerated-database-recovery-concepts)
