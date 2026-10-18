---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transactions_with_memory_optimized_tables/02_Transaction_initiation_modes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions with memory-optimized tables - Transaction initiation modes

[← Pessimistic versus optimistic](<01_Pessimistic_versus_optimistic.md>) · [Isolation levels →](<03_Isolation_levels.md>) · section 2/6 of [Transactions with memory-optimized tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn about transactions for memory-optimized tables and natively compiled stored procedures and how they differ from transactions for disk-based tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server uses the following modes for transaction initiation:

- **Autocommit**. A simple query or DML statement implicitly opens a transaction at the start, and the end of the statement implicitly commits the transaction. **Autocommit** is the default.

  In autocommit mode, you usually don't need to code a table hint about the transaction isolation level on the memory-optimized table in the `FROM` clause.

- **Explicit**. Your Transact-SQL contains the code `BEGIN TRANSACTION`, along with an eventual `COMMIT TRANSACTION`. You can corral two or more statements into the same transaction.

  In explicit mode, you must either use the database option `MEMORY_OPTIMIZED_ELEVATE_TO_SNAPSHOT` or code a table hint about the transaction isolation level on the memory-optimized table in the `FROM` clause.

- **Implicit**. Initiated when `SET IMPLICIT_TRANSACTION ON` is in force. This option implicitly performs the equivalent of an explicit `BEGIN TRANSACTION` before each `UPDATE` statement if `@@TRANCOUNT` is `0`. Therefore, it's up to your T-SQL code to eventually issue an explicit `COMMIT TRANSACTION`.

- **ATOMIC block**. All statements in `ATOMIC` blocks always run as part of a single transaction. Either the actions of the atomic block as a whole are committed on success, or the actions are all rolled back when a failure occurs. Each natively compiled stored procedure requires an `ATOMIC` block.

### Code example with explicit mode

The following interpreted Transact-SQL script uses:

- An explicit transaction.
- A memory-optimized table, named `dbo.Order_mo`.
- The `READ COMMITTED` transaction isolation level context.

Therefore, you need to add a table hint on the memory-optimized table. The hint must be for `SNAPSHOT` or an even more isolating level. In the case of the code example, the hint is `WITH (SNAPSHOT)`. If you remove this hint, the script encounters error 41368, for which an automated retry isn't appropriate:

#### Error 41368

Accessing memory optimized tables by using the `READ COMMITTED` isolation level is supported only for autocommit transactions. It's not supported for explicit or implicit transactions. Provide a supported isolation level for the memory-optimized table by using a table hint, such as `WITH (SNAPSHOT)`.

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

BEGIN TRANSACTION; -- Explicit transaction.

-- Order_mo is a memory-optimized table.
SELECT *
FROM dbo.Order_mo AS o WITH (SNAPSHOT) -- Table hint.
     INNER JOIN dbo.Customer AS c
         ON c.CustomerId = o.CustomerId;

COMMIT TRANSACTION;
```

You can avoid the need for the `WITH (SNAPSHOT)` hint by using the database option `MEMORY_OPTIMIZED_ELEVATE_TO_SNAPSHOT`. When you set this option to `ON`, access to a memory-optimized table under a lower isolation level automatically elevates to `SNAPSHOT` isolation.

```sql
ALTER DATABASE CURRENT
    SET MEMORY_OPTIMIZED_ELEVATE_TO_SNAPSHOT = ON;
```

## Row versioning

Memory-optimized tables use a highly sophisticated row versioning system that makes the optimistic approach efficient, even at the most strict isolation level of `SERIALIZABLE`. For more information, see [Introduction to Memory-Optimized Tables](<../introduction_to_memory_optimized_tables/_index.md>).

Disk-based tables indirectly have a row versioning system when `READ_COMMITTED_SNAPSHOT` or the `SNAPSHOT` isolation level is in effect. This system is based on `tempdb`, while memory-optimized data structures have row versioning built in, for maximum efficiency.
