---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/unity_rest/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Databricks tables from Delta clients - Requirements

[← Create, read, and write using the Unity REST API](<01_Create_read_and_write_using_the_Un.md>) · [Limitations →](<03_Limitations.md>) · section 2/5 of [Access Databricks tables from Delta clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to create, read, and write to Databricks tables from external Delta clients using the Unity REST API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest](https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks supports Unity REST API access to tables as part of Unity Catalog. You must have Unity Catalog enabled in your workspace to use these endpoints.

You must also complete the following configuration steps to configure access to tables from Delta clients using the Unity REST API:

- Enable *External data access* for your metastore. See [Enable external data access on the metastore](<../admin.md#external-data-access>).
- Grant the principal accessing data externally the `EXTERNAL USE SCHEMA` privilege on the schema containing the objects. See [Grant a principal Unity Catalog privileges](<../admin.md#external-schema>).
- For external tables accessed by path: Grant the principal the `EXTERNAL USE LOCATION` privilege on the external location containing the table path. See [Grant a principal Unity Catalog privileges](<../admin.md#external-schema>).
- Make sure that the principal has relevant privileges:
  - `SELECT` on the table for reads
  - `MODIFY` on the table for writes
  - `CREATE` on the schema for table creation
  - For external writes to managed Delta tables, verify that the table being written to has [catalog commits](<../../21_Tables/catalog_commits.md>) enabled.
- Authenticate using one of the following methods:
  - Personal access token (PAT): See [Authorize access to Azure Databricks resources](<../../23_Developers/auth.md>).
  - OAuth machine-to-machine (M2M) authentication: Supports automatic credential and token refresh for long-running Spark jobs (>1 hour). See [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).
