---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tutorial_710484/03_Interactive_transactions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Coordinate transactions across tables - Interactive transactions

[← Non-interactive transactions](<02_Non_interactive_transactions.md>) · [Use with stored procedures and SQL Scripting →](<04_Use_with_stored_procedures_and_SQL.md>) · section 3/5 of [Tutorial: Coordinate transactions across tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Practice coordinating updates across multiple tables using transactions on Azure Databricks. Covers non-interactive (`BEGIN ATOMIC`) and interactive (`BEGIN TRANSACTION`) modes with hands-on examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial](https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Interactive transactions give you explicit control over when to commit or roll back. Use [BEGIN TRANSACTION](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin) to start, then [COMMIT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-commit) to save changes or [ROLLBACK](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-rollback) to discard them.

### Commit changes

Start a transaction:

```sql
BEGIN TRANSACTION;
```

Make changes (not yet committed):

```sql
INSERT INTO sample_accounts VALUES (5, 'Eve', 850.00);
UPDATE sample_accounts SET balance = balance + 50.00 WHERE id = 2;
```

Commit to make changes permanent:

```sql
COMMIT;
```

Verify Eve's account is now visible:

```sql
SELECT * FROM sample_accounts WHERE id = 5;
```

Verify Bob's balance is now `550.00`:

```sql
SELECT * FROM sample_accounts WHERE id = 2;
```

### Roll back changes

Start a new transaction:

```sql
BEGIN TRANSACTION;
```

Make a change:

```sql
INSERT INTO sample_accounts VALUES (6, 'Frank', 600.00);
```

Verify the change is visible in your session (the row is not visible to other sessions until committed):

```sql
SELECT * FROM sample_accounts WHERE id = 6;
```

Roll back to discard the change:

```sql
ROLLBACK;
```

This returns zero rows because the insert was rolled back:

```sql
SELECT * FROM sample_accounts WHERE id = 6;
```
