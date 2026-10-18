---
id: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking/optimized_locking/08_Best_practices_with_optimized_lock"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized locking - Best practices with optimized locking

[← Diagnostic additions for optimized locking](<07_Diagnostic_additions_for_optimized.md>) · [Frequently asked questions (FAQ) →](<09_Frequently_asked_questions_FAQ.md>) · section 8/9 of [Optimized locking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Learn about the optimized locking enhancement to the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Enable read committed snapshot isolation (RCSI)

To maximize the benefits of optimized locking, it's recommended to enable [read committed snapshot isolation (RCSI)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options#read_committed_snapshot--on--off-) on the database and use `READ COMMITTED` isolation as the default isolation level.

In Azure SQL Database and SQL database in Microsoft Fabric, RCSI is enabled by default and `READ COMMITTED` is the default isolation level. With RCSI enabled and when using `READ COMMITTED` isolation level, readers read a version of the row from the snapshot taken at the start of the statement. With LAQ, writers qualify rows per the predicate based on the latest committed version of the row and without acquiring `U` locks. With LAQ, a query waits only if the row qualifies and there's an active write transaction on that row. Qualifying based on the latest committed version and locking only the qualified rows reduces blocking and increases concurrency.

### Avoid locking hints

While [table and query hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql) such as `UPDLOCK`, `READCOMMITTEDLOCK`, `XLOCK`, `HOLDLOCK`, etc. are honored when optimized locking is enabled, they reduce the benefit of optimized locking. Lock hints force the database engine to take row or page locks and hold them until the end of the transaction, to honor the intent of the lock hints. Some applications have logic where lock hints are needed, for example when reading a row with the `UPDLOCK` hint and then updating it later. We recommend using lock hints only where needed.

With optimized locking, there are no restrictions on existing queries and queries don't need to be rewritten. Queries that aren't using hints benefit from optimized locking most.

A table hint on one table in a query doesn't disable optimized locking for other tables in the same query. Further, optimized locking only affects the locking behavior of tables being updated by a DML statement such as `INSERT`, `UPDATE`, `DELETE`, or `MERGE`. For example:

```sql
CREATE TABLE t5
(
a int NOT NULL,
b int NOT NULL
);

CREATE TABLE t6
(
a int NOT NULL,
b int NOT NULL
);
GO

INSERT INTO t5 VALUES (1,10),(2,20),(3,30);
INSERT INTO t6 VALUES (1,10),(2,20),(3,30);
GO

UPDATE t5 SET t5.b = t6.b
FROM t5
INNER JOIN t6 WITH (UPDLOCK)
ON t5.a = t6.a;
```

In the previous query example, only table `t6` is affected by the locking hint, while `t5` can still benefit from optimized locking.

```sql
UPDATE t5
    SET t5.b = t6.b
FROM t5 WITH (REPEATABLEREAD)
     INNER JOIN t6
         ON t5.a = t6.a;
```

In the previous query example, only table `t5` uses the `REPEATABLE READ` isolation level and hold locks until the end of the transaction. Other updates to `t5` can still benefit from optimized locking. The same applies to the `HOLDLOCK` hint.
