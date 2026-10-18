---
id: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking/optimized_locking/05_Transaction_ID_TID_locking"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized locking - Transaction ID (TID) locking

[← Locking overview](<04_Locking_overview.md>) · [Lock after qualification (LAQ) →](<06_Lock_after_qualification_LAQ.md>) · section 5/9 of [Optimized locking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Learn about the optimized locking enhancement to the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When [row versioning](<../../Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/_index.md>) based isolation levels are in use or when ADR is enabled, every row in the database internally contains a transaction ID (TID). TID is persisted with the row. Every transaction modifying a row stamps the row with its TID.

With TID locking, instead of taking the lock on the key of the row, a lock is taken on the TID of the row. The modifying transaction holds an `X` lock on its TID. Other transactions acquire an `S` lock on the TID to wait until the first transaction completes. With TID locking, page and row locks continue to be taken for modifications, but each page and row lock is released as soon as each row is modified. The only lock held until the end of transaction is the single `X` lock on the TID resource, replacing multiple page and row (key) locks.

Consider the following example that shows locks for the current session while a write transaction is active:

```sql
/* Is optimized locking is enabled? */
SELECT DATABASEPROPERTYEX(DB_NAME(), 'IsOptimizedLockingOn') AS is_optimized_locking_enabled;

CREATE TABLE t0
(
a int PRIMARY KEY,
b int NULL
);

INSERT INTO t0 VALUES (1,10),(2,20),(3,30);
GO

BEGIN TRANSACTION;

UPDATE t0
SET b = b + 10;

SELECT *
FROM sys.dm_tran_locks
WHERE request_session_id = @@SPID
      AND
      resource_type IN ('PAGE','RID','KEY','XACT');

COMMIT TRANSACTION;
GO

DROP TABLE IF EXISTS t0;
```

If optimized locking is enabled, the request holds only a single `X` lock on the `XACT` (transaction) resource.

![Screenshot of the result set of a query on sys.dm_tran_locks for a single session shows only one lock when optimized locking is enabled.](<../../../_media/sys_dm_tran_locks_with_optimized_locking_802451.png>)

If optimized locking isn't enabled, the same request holds four locks - one `IX` (intent exclusive) lock on the page containing the rows, and three `X` key locks on each row:

![Screenshot of the result set of a query on sys.dm_tran_locks for a single session shows three locks when optimized locking isn't enabled.](<../../../_media/sys_dm_tran_locks_without_optimized_lock_a34efa.png>)

The [sys.dm_tran_locks](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-locks-transact-sql) dynamic management view (DMV) is useful in examining or troubleshooting locking issues. Here it is used to observe optimized locking in action.
