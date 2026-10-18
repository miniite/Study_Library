---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transactions/05_Transaction_isolation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions - Transaction isolation

[← Read from non-transactional sources](<04_Read_from_non_transactional_source.md>) · [Error handling and rollback →](<06_Error_handling_and_rollback.md>) · section 5/10 of [Transactions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Run multiple SQL statements as a single atomic transaction on Unity Catalog tables on Azure Databricks. All changes succeed or roll back together, guaranteeing data consistency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/](https://learn.microsoft.com/en-us/azure/databricks/transactions/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Transactions allow repeatable reads across all statements. When you access a table in a transaction, Azure Databricks captures a consistent snapshot of that table at first access. All subsequent reads of that table use this snapshot, so your reads remain consistent even if other users concurrently modify the same tables.

In the following example, the first query to `products` in the transaction captures a consistent snapshot:

### Non-interactive

```sql
BEGIN ATOMIC
  SELECT * FROM products WHERE product_id = 1001;
  SELECT * FROM products WHERE product_id = 1001;
END;
```

### Interactive

```sql
BEGIN TRANSACTION;
SELECT * FROM products WHERE product_id = 1001;
SELECT * FROM products WHERE product_id = 1001;
COMMIT;
```

Then, assume another user concurrently updates the row for `product_id = 1001` before the second query begins:

```sql
UPDATE products SET price = 29.99 WHERE product_id = 1001;
```

Because the snapshot was captured at first access, the second query to `products` returns the original row, not the updated one.

### Conflict detection and concurrency

Azure Databricks uses optimistic concurrency control. Transactions proceed without locking, and conflicts are detected at commit time. When you commit, Azure Databricks checks each table written by the transaction to determine whether other transactions modified the same data after your transaction began. If conflicts exist, your transaction fails. For non-interactive transactions, the rollback also happens automatically. For interactive transactions, you must explicitly run `ROLLBACK` to clear the transaction state before beginning a new transaction.

Non-interactive transactions support row-level concurrency. Two transactions can modify different rows in the same data file without conflicting when [Row-level concurrency](<../row_level_concurrency/_index.md>) is enabled on the target tables.

Interactive transactions support table-level concurrency.

### Conflict scenarios

| Scenario | Description |
| --- | --- |
| Write-write conflicts | Two transactions update or delete the same rows. |
| Write-read conflicts | On a table written by the transaction, another transaction modified rows that your transaction read. Applies to Serializable isolation only. |
| Phantom read conflicts | Another transaction added new rows matching a predicate your transaction read. Applies to both WriteSerializable and Serializable isolation. |
| Metadata conflicts | Another transaction changed table schema or properties. |

For more details about isolation levels and conflict resolution for transactions, see [Transaction modes](<../transaction_modes/_index.md>). For information about isolation levels and write conflict behavior for Delta Lake tables on Azure Databricks, see [Optimization recommendations on Azure Databricks](<../optimizations.md>).

## How transactions appear in the Delta log

Each successful transaction appears as a single entry in the table's Delta log, regardless of how many individual statements ran within the transaction. This allows for a clean audit trail and simplifies rollback operations.

Individual operations within a transaction are available as JSON metadata in the Delta log entry for the transaction.
