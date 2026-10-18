---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tutorial_710484"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Coordinate transactions across tables

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Practice coordinating updates across multiple tables using transactions on Azure Databricks. Covers non-interactive (`BEGIN ATOMIC`) and interactive (`BEGIN TRANSACTION`) modes with hands-on examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial](https://learn.microsoft.com/en-us/azure/databricks/transactions/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Transactions that write to Unity Catalog managed Iceberg tables are in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To join this preview, submit the [managed Iceberg tables preview enrollment form](https://docs.google.com/forms/d/e/1FAIpQLSeafqJ7ZLlE4BFXivZQwZWAghGC8wD78tH-9nA-VaO1TYcFTw/viewform?usp=header).

In this tutorial, you use both transaction modes to coordinate updates across multiple statements and tables on Azure Databricks: non-interactive (`BEGIN ATOMIC`), which commits automatically, and interactive (`BEGIN TRANSACTION`), which gives you explicit control. The tutorial also demonstrates how to use transactions with stored procedures and SQL Scripting.

## Sections (read in order)

1. [Requirements + Set up sample tables](<01_Requirements_Set_up_sample_tables.md>)
2. [Non-interactive transactions](<02_Non_interactive_transactions.md>)
3. [Interactive transactions](<03_Interactive_transactions.md>)
4. [Use with stored procedures and SQL Scripting](<04_Use_with_stored_procedures_and_SQL.md>)
5. [Additional resources](<05_Additional_resources.md>)
