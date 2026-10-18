---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transactions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions

**Learn page, split into 10 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/transactions/)

<!-- explainer:start -->
> **From Microsoft Learn** - Run multiple SQL statements as a single atomic transaction on Unity Catalog tables on Azure Databricks. All changes succeed or roll back together, guaranteeing data consistency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/](https://learn.microsoft.com/en-us/azure/databricks/transactions/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Transactions that write to Unity Catalog managed Iceberg tables are in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To join this preview, submit the [managed Iceberg tables preview enrollment form](https://docs.google.com/forms/d/e/1FAIpQLSeafqJ7ZLlE4BFXivZQwZWAghGC8wD78tH-9nA-VaO1TYcFTw/viewform?usp=header).

Transactions allow you to coordinate operations across multiple SQL statements and tables. All changes succeed together or roll back together, ensuring data consistency across your operations and tables. Transactions include ACID properties: atomicity, consistency, isolation, and durability. See [What are ACID guarantees on Azure Databricks?](<../../17_Architecture/acid.md>).

Transactions can be used with [stored procedures](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-procedure) and [SQL Scripting](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-scripting) to build mission-critical warehousing workloads.

The following example shows a transaction:

## Sections (read in order)

1. [Non-interactive](<01_Non_interactive.md>)
2. [Transaction modes](<02_Transaction_modes.md>)
3. [Supported operations](<03_Supported_operations.md>)
4. [Read from non-transactional sources](<04_Read_from_non_transactional_source.md>)
5. [Transaction isolation](<05_Transaction_isolation.md>)
6. [Error handling and rollback](<06_Error_handling_and_rollback.md>)
7. [Best practices](<07_Best_practices.md>)
8. [Use transactions from different clients](<08_Use_transactions_from_different_cl.md>)
9. [Limitations](<09_Limitations.md>)
10. [Additional resources](<10_Additional_resources.md>)
