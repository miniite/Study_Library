---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transactions/02_Transaction_modes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions - Transaction modes

[← Non-interactive](<01_Non_interactive.md>) · [Supported operations →](<03_Supported_operations.md>) · section 2/10 of [Transactions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Run multiple SQL statements as a single atomic transaction on Unity Catalog tables on Azure Databricks. All changes succeed or roll back together, guaranteeing data consistency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/](https://learn.microsoft.com/en-us/azure/databricks/transactions/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks supports two transaction modes:

| Mode | Syntax | Commit | Rollback | Best for |
| --- | --- | --- | --- | --- |
| Non-interactive | [ATOMIC compound statement](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin-atomic) | Automatic on success | Automatic on error | Fixed sequences, scheduled jobs |
| Interactive | [BEGIN TRANSACTION](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin); [COMMIT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-commit); | Manual | Manual | Conditional logic, validation and debugging, JDBC, ODBC, PyODBC |

For detailed syntax, examples, and usage patterns for both modes, see [Transaction modes](<../transaction_modes/_index.md>).
