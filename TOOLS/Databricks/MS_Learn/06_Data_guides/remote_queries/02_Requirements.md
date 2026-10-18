---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/remote_queries/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query external databases using the remote_query function - Requirements

[← `remote_query` compared to query federation](<01_remote_query_compared_to_query_fed.md>) · [Create a connection →](<03_Create_a_connection.md>) · section 2/6 of [Query external databases using the remote_query function](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to use the remote\_query table-valued function to run SQL queries directly on external databases using their native syntax.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries](https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workspace requirements:

- Workspace enabled for Unity Catalog.

Compute requirements:

- Network connectivity from your Databricks Runtime cluster or SQL warehouse to the target database systems. See [Networking recommendations for Lakehouse Federation](<../networking.md>).
- Azure Databricks clusters must use Databricks Runtime 18.3 or above.
- SQL warehouses must be Pro or Serverless and use version 2025.35 or above.

Permissions required:

- To create a connection, you must have the `CREATE CONNECTION` privilege on the Unity Catalog metastore.
- To use the `remote_query` function, you must have the `USE CONNECTION` privilege on the connection or the `SELECT` privilege on a view that wraps the function. Single-user clusters also require the `MANAGE` permission on the connection.
