---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transactions_with_memory_optimized_tables/06_Cross_container_transaction"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions with memory-optimized tables - Cross-container transaction

[← Conflict detection and retry logic](<05_Conflict_detection_and_retry_logic.md>) · [overview ↑](<_index.md>) · section 6/6 of [Transactions with memory-optimized tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about transactions for memory-optimized tables and natively compiled stored procedures and how they differ from transactions for disk-based tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A transaction is a cross-container transaction if it:

- Accesses a memory-optimized table from interpreted Transact-SQL.
- Executes a native proc when a transaction is already open (`XACT_STATE() = 1`).

The term "cross-container" comes from the fact that the transaction runs across two transaction management containers. One container manages disk-based tables, and the other manages memory-optimized tables.

Within a single cross-container transaction, you can use different isolation levels for accessing disk-based and memory-optimized tables. You express this difference through explicit table hints such as `WITH (SERIALIZABLE)` or through the database option `MEMORY_OPTIMIZED_ELEVATE_TO_SNAPSHOT`. This option implicitly elevates the isolation level for memory-optimized table to snapshot if the `TRANSACTION ISOLATION LEVEL` is configured as `READ COMMITTED` or `READ UNCOMMITTED`.

In the following Transact-SQL code example:

- The disk-based table, `Table_D1`, is accessed using the `READ COMMITTED` isolation level.
- The memory-optimized table `Table_MO7` is accessed using the `SERIALIZABLE` isolation level. `Table_MO6` doesn't have a specific associated isolation level, since inserts are always consistent and executed essentially under serializable isolation.

```sql
-- Different isolation levels for
-- disk-based tables versus memory-optimized tables,
-- within one explicit transaction.
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
GO

BEGIN TRANSACTION;

-- Table_D1 is a traditional disk-based table, accessed using READ COMMITTED isolation.
SELECT *
FROM Table_D1;

-- Table_MO6 and Table_MO7 are memory-optimized tables.
-- Table_MO7 is accessed using SERIALIZABLE isolation,
-- while Table_MO6 does not have a specific isolation level.

INSERT INTO Table_MO6
SELECT *
FROM Table_MO7 WITH (SERIALIZABLE);

COMMIT TRANSACTION;
```

## Limitations

- Cross-database transactions aren't supported for memory-optimized tables. If a transaction accesses a memory-optimized table, the transaction can't access any other database, except for:

  - `tempdb` database.
  - Read-only access from the `master` database.

- Distributed transactions aren't supported: When you use `BEGIN DISTRIBUTED TRANSACTION`, the transaction can't access a memory-optimized table.

## Natively compiled stored procedures

- In a native proc, the `ATOMIC` block must declare the transaction isolation level for the whole block, such as:

  `... BEGIN ATOMIC WITH (TRANSACTION ISOLATION LEVEL = SNAPSHOT, ...) ...`

- You can't include explicit transaction control statements within the body of a native stored procedure. Statements like `BEGIN TRANSACTION` and `ROLLBACK TRANSACTION` are disallowed.

- For more information about transaction control with `ATOMIC` blocks, see [Atomic Blocks in Native Procedures](<../atomic_blocks_in_native_procedures.md>).

## Related content

- [SET IMPLICIT_TRANSACTIONS (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-implicit-transactions-transact-sql)
- [sys.sp_getapplock (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-getapplock-transact-sql)
- [Row Versioning-based Isolation Levels in the Database Engine](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2008-r2/ms177404(v=sql.105))
- [Control Transaction Durability](https://learn.microsoft.com/en-us/sql/relational-databases/logs/control-transaction-durability)
