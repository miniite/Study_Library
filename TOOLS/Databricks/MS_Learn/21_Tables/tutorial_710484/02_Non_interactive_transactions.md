---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tutorial_710484/02_Non_interactive_transactions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Coordinate transactions across tables - Non-interactive transactions

[← Requirements + Set up sample tables](<01_Requirements_Set_up_sample_tables.md>) · [Interactive transactions →](<03_Interactive_transactions.md>) · section 2/5 of [Tutorial: Coordinate transactions across tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Practice coordinating updates across multiple tables using transactions on Azure Databricks. Covers non-interactive (`BEGIN ATOMIC`) and interactive (`BEGIN TRANSACTION`) modes with hands-on examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial](https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Non-interactive transactions use [`BEGIN ATOMIC ... END;`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin-atomic) syntax. All statements run as a single atomic unit. If every statement succeeds, Azure Databricks commits automatically. If any statement fails, Azure Databricks rolls back all changes automatically. For detailed syntax and usage patterns, see [non-interactive transactions](<../transaction_modes/_index.md>).

### Run a successful transaction

Update both tables atomically:

```sql
BEGIN ATOMIC
  -- Update Alice's account balance
  UPDATE sample_accounts
  SET balance = balance + 100.00
  WHERE id = 1;

  -- Record the deposit transaction
  INSERT INTO sample_transactions
  VALUES (2, 1, 'deposit', 100.00);
END;
```

Verify Alice's balance is now 1100.00:

```sql
SELECT * FROM sample_accounts WHERE id = 1;
```

Verify two transaction records now exist:

```sql
SELECT * FROM sample_transactions;
```

Both the balance update and the transaction record were created together. If either statement had failed, neither change would have committed, and Databricks would have terminated the transaction without side effects.

### Use SIGNAL to fail a transaction on a condition

You can use [`SIGNAL`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/control-flow/signal-stmt) inside a [`BEGIN ATOMIC ... END;`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin-atomic) block to fail the transaction when a user-defined condition is not met. This example inserts an account with a negative balance, then uses `SIGNAL` to fail the transaction if the balance check fails:

```sql
BEGIN ATOMIC
  INSERT INTO sample_accounts VALUES (3, 'Charlie', -50.00);

  IF (SELECT balance FROM sample_accounts WHERE id = 3) < 0 THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Account balance cannot be negative';
  END IF;
END;
```

The `SIGNAL` raises an error, which causes the entire transaction to roll back automatically. This returns zero rows because the insert was rolled back:

```sql
SELECT * FROM sample_accounts WHERE id = 3;
```

### See automatic rollback on failure

Run a transaction where the first statement is valid but the second references a table that does not exist:

```sql
BEGIN ATOMIC
  -- Valid
  INSERT INTO sample_accounts VALUES (4, 'David', 300.00);
  -- Invalid
  INSERT INTO non_existent_table VALUES (1, 2, 3);
END;
```

The transaction fails with an error. This returns 0 rows because the entire transaction was rolled back:

```sql
SELECT * FROM sample_accounts WHERE id = 4;
```

Even though the first `INSERT` statement was valid, it was rolled back because the second statement failed. This demonstrates the all-or-nothing guarantee of transactions.
