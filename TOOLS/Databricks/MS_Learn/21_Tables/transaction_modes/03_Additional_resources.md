---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transaction_modes/03_Additional_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction modes - Additional resources

[← Interactive transactions](<02_Interactive_transactions.md>) · [overview ↑](<_index.md>) · section 3/3 of [Transaction modes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Transactions on Azure Databricks support two modes: non-interactive (`BEGIN ATOMIC`) for automatic commit/rollback in jobs, and interactive (`BEGIN TRANSACTION`) for manual control in SQL editors and JDBC clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes](https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Tutorial: Coordinate transactions across tables](<../tutorial_710484/_index.md>)
- [Transactions](<../transactions/_index.md>)
- [Catalog commits](<../catalog_commits.md>)
- [Isolation levels and write conflicts](<../isolation.md>)
- [ATOMIC compound statement (non-interactive transactions)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin-atomic): Run multiple SQL statements as a single atomic transaction with automatic commit and rollback.
- [BEGIN TRANSACTION (interactive transactions)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin): Begin an interactive transaction with manual commit and rollback control.
- [COMMIT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-commit): Commit an interactive transaction and make all changes permanent.
- [ROLLBACK](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-rollback): Roll back an interactive transaction and discard all changes.
