---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transactions/01_Non_interactive"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions - Non-interactive

[← overview](<_index.md>) · [Transaction modes →](<02_Transaction_modes.md>) · section 1/10 of [Transactions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Run multiple SQL statements as a single atomic transaction on Unity Catalog tables on Azure Databricks. All changes succeed or roll back together, guaranteeing data consistency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/](https://learn.microsoft.com/en-us/azure/databricks/transactions/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

```sql
BEGIN ATOMIC
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
  INSERT INTO audit_log VALUES (1, 2, 100, current_timestamp());
END;
```

## Interactive

```sql
BEGIN TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
INSERT INTO audit_log VALUES (1, 2, 100, current_timestamp());
COMMIT;
```

All three statements commit together. If any statement fails, all changes roll back and Databricks terminates the transaction without side effects.

For hands-on practice with transactions, see [Tutorial: Coordinate transactions across tables](<../tutorial_710484/_index.md>).

## Requirements

To run transactions that span multiple statements or multiple tables:

- All tables written to must:
  - Be Unity Catalog managed tables (Delta Lake or Iceberg)
  - Have [Catalog commits](<../catalog_commits.md>) enabled
- Use supported compute:
  - For **non-interactive transactions**, use any SQL warehouse, [serverless compute](<../../18_Compute/serverless.md>), or [cluster](<../../18_Compute/compute.md>) running Databricks Runtime 18.0 and above.
  - For **interactive transactions**, use any SQL warehouse.
  - For **transactions on OpenSharing shared assets**, use Databricks Runtime 18.1 and above.
