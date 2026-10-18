---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/query"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query data

**Learn page, split into 4 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to query data from the lakehouse and external systems from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/](https://learn.microsoft.com/en-us/azure/databricks/query/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Querying data is the foundational step for performing nearly all data-driven tasks in Azure Databricks. Regardless of the language or tool used, workloads start by defining a query against a table or other data source and then performing actions to gain insights from the data. This article outlines the core concepts and procedures for running queries across various Azure Databricks product offerings, and includes code examples you can adapt for your use case.

You can query data interactively using:

- Notebooks
- SQL editor
- File editor
- Dashboards

You can also run queries as part of Lakeflow pipelines or jobs.

For an overview of streaming queries on Azure Databricks, see [Query streaming data](<../streaming.md>).

## Sections (read in order)

1. [What data can you query with Azure Databricks?](<01_What_data_can_you_query_with_Azure.md>)
2. [Query tables by name](<02_Query_tables_by_name.md>)
3. [Query data by path](<03_Query_data_by_path.md>)
4. [Query data using all purpose compute or jobs compute](<04_Query_data_using_all_purpose_compu.md>)
