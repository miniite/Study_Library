---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/upgrade/08_Locate_and_migrate_compute_to_supp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade an Azure Databricks workspace to Unity Catalog - Locate and migrate compute to supported Databricks Runtime versions and access modes

[← Migrate workspace assets from DBFS](<07_Migrate_workspace_assets_from_DBFS.md>) · [Disable access to legacy features in your workspaces →](<09_Disable_access_to_legacy_features.md>) · section 8/9 of [Upgrade an Azure Databricks workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Learn how to upgrade legacy Azure Databricks workspaces to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This section includes queries that access the `system.compute.clusters` table. To access this system table, you must be a Azure Databricks account admin or have been granted `USE` and `SELECT` permissions on the `compute` system schema. See [Grant access to system tables](<../../25_Administration/system_tables/_index.md>).

As part of Unity Catalog migration, Databricks recommends upgrading all compute and jobs to Databricks Runtime 13.3 LTS or above and to use Unity Catalog access modes.

To manually review the compute in your workspace, navigate to the workspace's **Compute** page. In the **All-purpose compute** section, review each compute's Databricks Runtime version. Sort or filter by version to identify clusters running versions below 13.3 LTS. Repeat for the **Job compute** section, because jobs can also be configured to use a particular Databricks Runtime version.

To programmatically find compute running versions below 13.3 LTS, query the `system.compute.clusters` table. For example:

```sql
SELECT
  workspace_id,
  cluster_id,
  dbr_version
FROM system.compute.clusters
WHERE
  TRY_CAST(SPLIT(dbr_version, '\\.')[0] AS INT) < 13
  OR (
    TRY_CAST(SPLIT(dbr_version, '\\.')[0] AS INT) = 13
    AND TRY_CAST(SPLIT(dbr_version, '\\.')[1] AS INT) < 3
  );
```

This will return a list of all-purpose compute and job compute resources running versions below 13.3 LTS.

### Upgrade compute to supported access modes

If you still have compute running in no-isolation shared access mode, you can upgrade it to supported access modes. See [Access modes](<../../18_Compute/configure/_index.md>). To query for compute running in no-isolation shared access mode, query the `system.compute.clusters` table. For example:

```sql
SELECT
  workspace_id,
  cluster_id,
  dbr_version,
  data_security_mode
FROM system.compute.clusters
WHERE data_security_mode IN ('NONE','NO_ISOLATION')
LIMIT 100;
```
