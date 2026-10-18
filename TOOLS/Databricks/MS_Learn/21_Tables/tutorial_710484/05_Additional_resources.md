---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tutorial_710484/05_Additional_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Coordinate transactions across tables - Additional resources

[← Use with stored procedures and SQL Scripting](<04_Use_with_stored_procedures_and_SQL.md>) · [overview ↑](<_index.md>) · section 5/5 of [Tutorial: Coordinate transactions across tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Practice coordinating updates across multiple tables using transactions on Azure Databricks. Covers non-interactive (`BEGIN ATOMIC`) and interactive (`BEGIN TRANSACTION`) modes with hands-on examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial](https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Transactions](<../transactions/_index.md>): Overview of transaction support.
- [Transaction modes](<../transaction_modes/_index.md>): Detailed syntax and patterns for both modes.
- [Catalog commits](<../catalog_commits.md>): Enable transaction support on your tables.
- [Use transactions from different clients](<../transactions/_index.md>): Run transactions from JDBC, ODBC, and Python applications.
- [ATOMIC compound statement (non-interactive transactions)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin-atomic)
- [BEGIN TRANSACTION (interactive transactions)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin)
- [COMMIT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-commit)
- [ROLLBACK](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-rollback)
