---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/bigquery/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Google BigQuery - Requirements

[← overview](<_index.md>) · [Required endpoints and connectivity checks →](<02_Required_endpoints_and_connectivit.md>) · section 1/8 of [Run federated queries on Google BigQuery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to configure Lakehouse Federation to run federated queries on Google BigQuery data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery](https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To run federated queries on BigQuery, create a connection to BigQuery and a foreign catalog that mirrors your BigQuery database. Then you can query and manage BigQuery data using Azure Databricks and Unity Catalog. Additional permission requirements are specified in each task-based section that follows.

Workspace requirements:

- Workspace enabled for Unity Catalog.

Compute requirements:

- Network connectivity from your compute resource to the required Google endpoints. See [Required endpoints and connectivity checks](#network-connectivity).
- Azure Databricks compute must use Databricks Runtime 16.1 or above and standard or dedicated access mode (formerly shared and single user).
- SQL warehouses must be pro or serverless.

Permission requirements:

- To create a connection, you must have the `CREATE CONNECTION` privilege on the Unity Catalog metastore attached to the workspace.
- To create a foreign catalog, you must have the `CREATE CATALOG` permission on the metastore and be either the owner of the connection or have the `CREATE FOREIGN CATALOG` privilege on the connection.
