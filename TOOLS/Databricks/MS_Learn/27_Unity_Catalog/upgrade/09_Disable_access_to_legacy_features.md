---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/upgrade/09_Disable_access_to_legacy_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade an Azure Databricks workspace to Unity Catalog - Disable access to legacy features in your workspaces

[← Locate and migrate compute to supported Databricks Runtime versions and access modes](<08_Locate_and_migrate_compute_to_supp.md>) · [overview ↑](<_index.md>) · section 9/9 of [Upgrade an Azure Databricks workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Learn how to upgrade legacy Azure Databricks workspaces to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you have completed the migration steps above, you can disable access to legacy features in your workspaces.

- **Disable DBFS root and mounts**: Once you have migrated all data and workflows that rely on DBFS root or mounts, and upgraded all jobs and clusters to Databricks Runtime 13.3 LTS or above, workspace admins can disable DBFS in existing workspaces. See [Disable access to DBFS root and mounts in your existing Azure Databricks workspace](<../../06_Data_guides/disable_dbfs_root_mounts/_index.md>).
- **Disable the Hive metastore**: When you have completed your Unity Catalog migration or federated your Hive metastore as a foreign catalog governed by Unity Catalog, workspace admins can prevent users from bypassing Unity Catalog and accessing tables registered in the Hive metastore. See [Disable access to the Hive metastore used by your Azure Databricks workspace](<../disable_hms.md>).
- **Disable no-isolation shared compute resources**: To prevent users from creating any new no-isolation shared compute resources, workspace admins can disable no-isolation shared compute resources in their workspaces. See [Enable admin protection for no isolation shared clusters in your account](<../../25_Administration/no_isolation_shared.md>).
