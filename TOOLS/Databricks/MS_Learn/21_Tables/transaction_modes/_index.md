---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transaction_modes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction modes

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes)

<!-- explainer:start -->
> **From Microsoft Learn** - Transactions on Azure Databricks support two modes: non-interactive (`BEGIN ATOMIC`) for automatic commit/rollback in jobs, and interactive (`BEGIN TRANSACTION`) for manual control in SQL editors and JDBC clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes](https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Transactions that write to Unity Catalog managed Iceberg tables are in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To join this preview, submit the [managed Iceberg tables preview enrollment form](https://docs.google.com/forms/d/e/1FAIpQLSeafqJ7ZLlE4BFXivZQwZWAghGC8wD78tH-9nA-VaO1TYcFTw/viewform?usp=header).

Transactions on Azure Databricks support two modes:

- **Non-interactive** (`BEGIN ATOMIC`): Automatically commits or rolls back. Best for scheduled jobs and fixed statement sequences.
- **Interactive** (`BEGIN TRANSACTION`): Gives you manual control over commit and rollback. Best for validation, debugging, and JDBC clients.

For requirements and an overview of transactions, see [Transactions](<../transactions/_index.md>). For hands-on practice with both modes, see [Tutorial: Coordinate transactions across tables](<../tutorial_710484/_index.md>).

Note

All tables written to in a multi-statement, multi-table transaction must:

- Be Unity Catalog managed tables (Delta or Iceberg)
- Have [Catalog commits](<../catalog_commits.md>) enabled

## Sections (read in order)

1. [Non-interactive transactions](<01_Non_interactive_transactions.md>)
2. [Interactive transactions](<02_Interactive_transactions.md>)
3. [Additional resources](<03_Additional_resources.md>)
