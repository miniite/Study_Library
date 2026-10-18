---
id: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking/optimized_locking/06_Lock_after_qualification_LAQ"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized locking - Lock after qualification (LAQ)

[← Transaction ID (TID) locking](<05_Transaction_ID_TID_locking.md>) · [Diagnostic additions for optimized locking →](<07_Diagnostic_additions_for_optimized.md>) · section 6/9 of [Optimized locking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Learn about the optimized locking enhancement to the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Building on the TID infrastructure, the LAQ component of optimized locking changes how DML statements such as `INSERT`, `UPDATE`, and `DELETE` acquire locks.

Without optimized locking, query predicates are checked row by row in a scan by first taking an update (`U`) row lock. If the predicate is satisfied, an exclusive (`X`) row lock is taken before updating the row and held until the end of transaction.

With optimized locking, and when the `READ COMMITTED` snapshot isolation level (RCSI) is enabled, predicates can be optimistically checked on the latest committed version of the row without taking any locks. If the predicate doesn't satisfy, the query moves to the next row in the scan. If the predicate is satisfied, an `X` row lock is taken to update the row.

In other words, the lock is taken *after qualification* of the row for modification. The `X` row lock is released as soon as the row update is complete, before the end of the transaction.

Since predicate evaluation is performed without acquiring any locks, concurrent queries modifying different rows don't block each other.

For example:

```sql
/* Confirm that optimized locking and read committed snapshot isolation (RCSI) are both enabled on this database. */
SELECT database_id,
       name,
       is_accelerated_database_recovery_on,
       is_optimized_locking_on,
       is_read_committed_snapshot_on
FROM sys.databases
WHERE name = DB_NAME();

CREATE TABLE t1
(
a int NOT NULL,
b int NULL
);

INSERT INTO t1
VALUES (1,10),(2,20),(3,30);
GO
```

| **Session 1** | **Session 2** |
| --- | --- |
| `BEGIN TRANSACTION;`<br />`UPDATE t1`<br />`SET b = b + 10`<br />`WHERE a = 1;` | |
| | `BEGIN TRANSACTION;`<br />`UPDATE t1`<br />`SET b = b + 10`<br />`WHERE a = 2;` |
| `COMMIT TRANSACTION;` | |
| | `COMMIT TRANSACTION;` |

Without optimized locking, session 2 is blocked because session 1 holds a `U` lock on the row session 2 needs to update. However, with optimized locking, session 2 isn't blocked because `U` locks aren't taken, and because in the latest committed version of row 1, column `a` equals to 1, which doesn't satisfy the predicate of session 2.

LAQ is performed optimistically on the assumption that a row isn't modified after checking the predicate. If the predicate is satisfied and the row hasn't been modified after checking the predicate, it's modified by the current transaction.

Because the `U` locks aren't taken, a concurrent transaction might modify the row after the predicate has been evaluated. If there's an active transaction holding an `X` TID lock on the row, the database engine waits for it to complete. If the row has changed after the predicate was evaluated previously, the database engine reevaluates (requalifies) the predicate again before modifying the row. If the predicate is still satisfied, the row is modified.

Predicate requalification is supported by a subset of the query engine operators. If predicate reevaluation is needed, but the query plan uses an operator that doesn't support predicate requalification, the database engine internally aborts statement processing and restarts it without LAQ. When such an abort occurs, the `lock_after_qual_stmt_abort` extended event fires.

Some statements, for example `UPDATE` statements with variable assignment and statements with the [OUTPUT](https://learn.microsoft.com/en-us/sql/t-sql/queries/output-clause-transact-sql) clause, can't be aborted and restarted without changing their semantics. For such statements, LAQ isn't used.

In the following example, the predicate is re-evaluated because another transaction has changed the row:

```sql
CREATE TABLE t3
(
a int NOT NULL,
b int NULL
);

INSERT INTO t3 VALUES (1,10),(2,20),(3,30);
GO
```

| **Session 1** | **Session 2** |
| --- | --- |
| `BEGIN TRANSACTION;`<br />`UPDATE t3`<br />`SET b = b + 10`<br />`WHERE a = 1;` | |
| | `BEGIN TRANSACTION;`<br />`UPDATE t3`<br />`SET b = b + 10`<br />`WHERE a = 1;` |
| `COMMIT TRANSACTION;` | |
| | `COMMIT TRANSACTION;` |

### Skip index locks (SIL)

With TID locking, short-duration exclusive (`X`) row locks and intent-exclusive (`IX`) page locks are used to modify rows. When RCSI and LAQ are used, these locks are only necessary if there could be other queries accessing the row and expecting it to be stable. Examples of such queries are those running under the `REPEATABLE READ` or `SERIALIZABLE` isolation levels, or using the corresponding locking hints. Such queries are known as *row locking queries* (RLQ).

When there are no RLQ queries accessing a row, the database engine can skip taking row and page locks when modifying a row, and use only an exclusive page [latch](<../../Latches/diagnose_resolve_latch_contention/02_How_does_SQL_Server_use_latches.md#how-does-sql-server-use-latches>). This optimization reduces the locking overhead while preserving ACID transaction semantics. Skipping row and page locks particularly benefits transactions modifying a large number of rows.

Currently, the SIL optimization is used in the following cases only:

- `INSERT` statements on heaps.
  - `IX` page locks are skipped.
- `UPDATE` statements on clustered indexes, nonclustered indexes, and heaps.
  - `IX` page locks and `X` row locks are skipped.

The SIL optimization isn't currently used in the following cases:

- `DELETE` statements.
- `UPDATE` statements on heaps if the row contains existing forwarding pointers or if new forwarding pointers are added by the update.
- If the modified row has any columns using the LOB data types, such as `varchar(max)`, `nvarchar(max)`, `varbinary(max)`, and `json`.
- For rows on pages that were split in the same transaction.

### LAQ heuristics

As described in [Lock after qualification (LAQ)](#lock-after-qualification-laq), when LAQ is used, statements using query operators that don't support predicate requalification might be internally restarted and processed without LAQ. If this happens frequently, the overhead of reprocessing might become significant. To minimize the overhead, optimized locking uses a heuristics-based feedback mechanism that disables LAQ if the overhead exceeds thresholds.

For the purposes of the feedback mechanism, the work done by a statement is measured in the number of logical reads. If the database engine is modifying a row that was modified by another transaction after statement processing started, then the work done by the statement is treated as potentially wasted because the statement might need to be reprocessed.

As statements execute, the database engine maintains LAQ feedback data that tracks the potentially wasted work, the occurrences of statement reprocessing, and the total work done by the statements that might be reprocessed.

LAQ is disabled if the ratio of the potentially wasted work to the total work, or the ratio of the number of reprocessed statements to the total number of statements exceed their respective thresholds. If both of these ratios fall below thresholds, LAQ is reenabled.

LAQ feedback data is tracked at two levels:

- For a **query plan**.
  - The database engine starts tracking LAQ feedback for a plan on the first occurrence of statement reprocessing.
  - If a query is captured in [Query Store](<../../../04_Query_Processing/Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>), LAQ feedback is captured in Query Store as well. The database engine uses this feedback to keep LAQ enabled or disabled for the plan if the database restarts.
  - Query plans with captured LAQ feedback have a row with a matching `plan_id` value in the [sys.query_store_plan_feedback](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-plan-feedback) catalog view. The `feature_id` and `feature_desc` columns are set to 4 and `LAQ Feedback` respectively.

- For a **database**.
  - Feedback is aggregated for all statements that don't have query plan level feedback, for example if a query isn't captured in Query Store.
  - Feedback is tracked since database startup and is recreated after each startup.

When deciding whether to use LAQ for a statement, the system uses the query plan feedback if available. Otherwise, it uses the database level feedback. This means that some statements might execute with LAQ, and some might execute without LAQ. For example, LAQ might be disabled for a query plan, but enabled for the database, and vice versa.

### LAQ limitations

Lock after qualification is not used in the following scenarios:

- When disabled by [LAQ heuristics](#laq-heuristics).
- When conflicting locking hints, such as `UPDLOCK`, `READCOMMITTEDLOCK`, `XLOCK`, or `HOLDLOCK` are used.
- When the transaction isolation level is other than `READ COMMITTED`, or when the `READ_COMMITTED_SNAPSHOT` database option is disabled.
- When the table being modified has a columnstore index.
- When the DML statement includes variable assignment.
- When the DML statement has an `OUTPUT` clause that inserts data into a table variable or returns a result set.
- When the DML statement uses more than one index seek or scan operator to read the rows being modified.
- In `MERGE` statements.

<a id="behavior"></a>

### Query behavior changes with optimized locking and RCSI

Concurrent workloads under read committed snapshot isolation (RCSI) that rely on strict execution order of transactions might experience differences in query behavior when optimized locking is enabled.

Consider the following example where transaction T2 is updating table `t4` based on column `b` that was updated during transaction T1.

```sql
CREATE TABLE t4
(
a int NOT NULL,
b int NULL
);

INSERT INTO t4
VALUES (1,1);
GO
```

| **Session 1** | **Session 2** |
| --- | --- |
| `BEGIN TRANSACTION T1;`<br />`UPDATE t4`<br />`SET b = 2`<br />`WHERE a = 1;` | |
| | `BEGIN TRANSACTION T2;`<br />`UPDATE t4`<br />`SET b = 3`<br />`WHERE b = 2;` |
| `COMMIT TRANSACTION;` | |
| | `COMMIT TRANSACTION;` |

Let's evaluate the outcome of the previous scenario with and without lock after qualification (LAQ).

**Without LAQ**

Without LAQ, the `UPDATE` statement in transaction T2 is blocked, waiting for transaction T1 to complete. Once T1 completes, T2 updates the row setting column `b` to `3` because its predicate is satisfied.

After both transactions commit, table `t4` contains the following rows:

```output
 a | b
 1 | 3
```

**With LAQ**

With LAQ, transaction T2 uses the latest committed version of the row where column `b` equals to `1` to evaluate its predicate (`b = 2`). The row doesn't qualify; hence it's skipped and the statement completes without having been blocked by transaction T1. In this example, LAQ removes blocking but leads to different results.

After both transactions commit, table `t4` contains the following rows:

```output
 a | b
 1 | 2
```

> **Important**
> Even without LAQ, applications shouldn't assume that the database engine guarantees strict ordering without using locking hints when row versioning based isolation levels are used. Our general recommendation for customers running concurrent workloads under RCSI that rely on strict execution order of transactions (as shown in the previous example) is to [use stricter isolation levels](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-transaction-isolation-level-transact-sql) such as `REPEATABLE READ` and `SERIALIZABLE`.
