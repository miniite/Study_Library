---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/upgrade"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade an Azure Databricks workspace to Unity Catalog

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to upgrade legacy Azure Databricks workspaces to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page gives an overview of how to upgrade a non-Unity Catalog workspace to Unity Catalog. It also gives instructions for migrating off of the legacy Hive metastore, DBFS, and unsupported Databricks Runtime versions.

## Sections (read in order)

1. [Overview of upgrade steps](<01_Overview_of_upgrade_steps.md>)
2. [Requirements](<02_Requirements.md>)
3. [Provision users, groups, and service principals to your account](<03_Provision_users_groups_and_service.md>)
4. [Upgrade tables in your Hive metastore to Unity Catalog tables](<04_Upgrade_tables_in_your_Hive_metast.md>)
5. [Update queries and jobs to work with your upgraded tables and paths to data](<05_Update_queries_and_jobs_to_work_wi.md>)
6. [Migrate files stored in DBFS](<06_Migrate_files_stored_in_DBFS.md>)
7. [Migrate workspace assets from DBFS](<07_Migrate_workspace_assets_from_DBFS.md>)
8. [Locate and migrate compute to supported Databricks Runtime versions and access modes](<08_Locate_and_migrate_compute_to_supp.md>)
9. [Disable access to legacy features in your workspaces](<09_Disable_access_to_legacy_features.md>)
