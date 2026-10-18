---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/remote_queries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query external databases using the remote_query function

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the remote\_query table-valued function to run SQL queries directly on external databases using their native syntax.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries](https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `remote_query` table-valued function (TVF) enables you to run SQL queries directly against external databases and data warehouses from within Azure Databricks, using the native SQL syntax of the remote system. This function provides a flexible alternative to query federation, allowing you to run queries written in the remote database's dialect without needing to translate them to Databricks SQL.

## Sections (read in order)

1. [`remote_query` compared to query federation](<01_remote_query_compared_to_query_fed.md>)
2. [Requirements](<02_Requirements.md>)
3. [Create a connection](<03_Create_a_connection.md>)
4. [Use the `remote_query` function](<04_Use_the_remote_query_function.md>)
5. [Examples](<05_Examples.md>)
6. [Troubleshooting](<06_Troubleshooting.md>)
