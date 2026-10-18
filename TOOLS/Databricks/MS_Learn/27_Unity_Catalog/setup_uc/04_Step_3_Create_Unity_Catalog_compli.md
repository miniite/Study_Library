---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/setup_uc/04_Step_3_Create_Unity_Catalog_compli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog setup guide - Step 3: Create Unity Catalog-compliant compute

[← Step 2: Manage workspace access and identities](<03_Step_2_Manage_workspace_access_and.md>) · [Step 4: Create catalogs and schemas →](<05_Step_4_Create_catalogs_and_schemas.md>) · section 4/8 of [Unity Catalog setup guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to set up Unity Catalog in a new Azure Databricks workspace. Configure admin roles, users, compute, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To run Unity Catalog workloads, compute resources must meet Unity Catalog security requirements. The following table shows which compute types are compliant:

| Compute type | UC-compliant |
| --- | --- |
| SQL warehouse | Yes |
| Serverless compute (notebooks, jobs, pipelines) | Yes |
| Cluster — Single user access mode | Yes |
| Cluster — Shared access mode | Yes |
| Cluster — No isolation shared access mode | No |

To create UC-compliant compute:

- **SQL warehouse**: See [Create a SQL warehouse](<../../18_Compute/create/_index.md>).
- **Serverless compute**: See [Connect to serverless compute](<../../18_Compute/serverless.md>).
- **Cluster**: When configuring a cluster, select **Single user** or **Shared** as the access mode. See [Access modes](<../../18_Compute/configure/10_Advanced_settings.md#access-modes>).

As a workspace admin, you can restrict cluster creation to admins only, or use cluster policies to let users create their own Unity Catalog-compliant clusters. See [Compute permissions](<../../18_Compute/clusters_manage/_index.md>) and [Create and manage compute policies](<../../25_Administration/policies/_index.md>).
