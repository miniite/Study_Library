---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/remote_queries/01_remote_query_compared_to_query_fed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query external databases using the remote_query function - `remote_query` compared to query federation

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/6 of [Query external databases using the remote_query function](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use the remote\_query table-valued function to run SQL queries directly on external databases using their native syntax.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries](https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table summarizes the key differences between the `remote_query` function and query federation:

| Attribute | `remote_query` function | Query federation |
| --- | --- | --- |
| Query syntax | Write queries using the native SQL dialect of the remote database (for example, Oracle PL/SQL, BigQuery SQL). | Write queries using Databricks SQL syntax. Databricks translates and pushes down compatible operations to the remote database. |
| Use case | - You have existing SQL queries written in the remote database's dialect that you want to run without modification. - You need to use database-specific functions or syntax that might not be available in Databricks SQL. - You want ad hoc access to remote data without creating foreign catalogs. | - You want to query external data using Databricks SQL syntax. - You need a long-term data access pattern with governed access through Unity Catalog foreign catalogs. - You want to combine data from multiple sources in a single query using consistent syntax. - You want to use the Genie assistant for writing queries. |
| Access control | Users need `USE CONNECTION` privilege on the connection. Permission can be delegated through views. | Users need table-level privileges on foreign catalog objects. Fine-grained control. |
