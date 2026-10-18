---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/storage/01_Design_workspace_storage_architect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 5: Design storage architecture - Design workspace storage architecture

[← overview](<_index.md>) · [Design Unity Catalog storage architecture →](<02_Design_Unity_Catalog_storage_archi.md>) · section 1/7 of [Phase 5: Design storage architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Design storage architecture for Azure Databricks workspaces and Unity Catalog, including workspace storage, Unity Catalog storage, and encryption strategies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The workspace storage account/bucket is a mandatory part of a Azure Databricks workspace and is used for several purposes:

- Storage for the default Unity Catalog catalog created for this workspace.
- Other internally-generated data used by different services on the platform, such as the default storage location for MLflow experiments, MLflow registry models, and Lakeflow pipelines, as well as Cloud Fetch.

### Workspace storage patterns

Using a customer-managed virtual network gives you more control over the workspace system bucket. You create the root bucket first and then assign it to a Azure Databricks workspace, retaining full control over the bucket policy while ensuring the workspace can still access it.

**Best practices for workspace storage**

- Use Unity Catalog external locations to override default workspace storage locations.
- Disallow uploads from the web app unless absolutely necessary (configure from the admin page).
- Do not use the workspace root bucket (DBFS) for production customer data.
- Understand the risks and workarounds for the root bucket.

### DBFS migration

DBFS (Databricks File System) should not be used for new production data. For existing deployments:

- **Structured data**: Migrate DBFS tables to Unity Catalog managed tables.
- **Unstructured data**: Migrate files from DBFS to Unity Catalog volumes for POSIX-style file access.
- **Workspace files**: Continue using workspace storage (not DBFS) for notebooks, libraries, and cluster logs.
