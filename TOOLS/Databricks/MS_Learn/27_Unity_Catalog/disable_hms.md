---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/disable_hms"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/disable-hms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disable access to the Hive metastore used by your Azure Databricks workspace

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/disable-hms)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to disable direct access to Hive metastores from your workspace, ensuring that all access and governance is provided by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/disable-hms](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/disable-hms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to disable direct access to the legacy Hive metastore that is used by your Azure Databricks workspace, whether the workspace-local Hive metastore or an external Hive metastore. When you've completed your Unity Catalog migration or federated your Hive metastore as a foreign catalog that is governed by Unity Catalog, you can use a simple workspace admin setting to prevent users from bypassing Unity Catalog and accessing tables registered in the Hive metastore.

Data in Hive metastore is not governed by Unity Catalog. Disabling direct Hive metastore access is an important step in the process of migrating to Unity Catalog and ensuring that you take full advantage of Unity Catalog data governance. You can disable direct access and continue to query tables managed by your Hive metastore by taking advantage of Hive metastore federation. You can federate Hive metastore tables either before or after you disable direct workspace access to the Hive metastore. See [Upgrade Hive tables and views to Unity Catalog](<migrate/_index.md>) and [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<../06_Data_guides/hms_federation_concepts/_index.md>).

Note

Azure Databricks is progressively disabling direct Hive metastore access (enabling Unity Catalog-only mode) for workspaces that have no Hive metastore usage. If your workspace has no activity against the Hive metastore, legacy access might be disabled automatically on your behalf starting in July 2026.

Important

Even after migrating to Unity Catalog, Azure Databricks compute clusters connect to the Hive metastore by default unless you explicitly disable Hive metastore access. To prevent Hive metastore maintenance from affecting your Unity Catalog workloads, you can disable direct access to Hive metastore for all clusters and workloads at once ([Disable all direct access to the Hive metastore](#disable-hms-workspace)), or use a Spark configuration to disable access on a cluster-by-cluster basis ([Disable all direct access to the Hive metastore](#disable-hms-workspace)).

To disable access to the Hive metastore at the account level for new workspaces, use the [Disable legacy features](<../25_Administration/legacy_features.md>) account setting.

## Requirements

Before you disable the legacy Hive metastore, you should meet the following criteria:

- You're done migrating all tables registered in the legacy metastore to Unity Catalog, or you have always used Unity Catalog and never the legacy Hive metastore.
- You want to force your users to stop using tables registered in the legacy metastore.
- You have upgraded all jobs to Databricks Runtime 13.3 LTS or above.

## What happens when you disable the legacy metastore?

After you disable the legacy metastore:

- Any jobs running against tables registered to the Hive metastore will fail.
- [Fallback](<../06_Data_guides/hms_federation_concepts/_index.md>) is disabled.
- Jobs that run on Databricks Runtime versions below 13.3 will fail.

  Currently running jobs will continue to work until they are terminated, but restarts on those clusters will fail.
- The **Legacy** heading and `hive_metastore` catalog disappear from the Catalog Explorer browser pane.
- SQL commands that attempt to show the contents of the `hive_metastore` catalog will fail.

Note

After 30 days with the legacy metastore disabled, the workspace permanently becomes a Unity Catalog-only workspace. After this point, direct Hive metastore access can no longer be re-enabled for the workspace.

Note

Disabling legacy access does not prevent users from using cluster-level credentials, such as service principals, that are available on a cluster. Databricks recommends that you remove such credentials from your clusters.

*No Isolation shared* clusters do not respect the legacy Hive metastore disablement setting. To prevent users from creating and using such clusters, enable the *Enforce User Isolation* setting for the workspace. See [Enforce user isolation cluster types on a workspace](<../25_Administration/enforce_user_isolation.md>).

## Disable all direct access to the Hive metastore

Disable your workspace's legacy Hive metastore using the **Disable legacy access** workspace admin setting:

1. As a workspace admin, log in to your Azure Databricks workspace.
2. Click the user profile menu at the top right and select **Settings** from the menu.
3. Go to **Workspace admin > Security**.
4. Set **Disable legacy access** to **Disabled: legacy access features cannot be used**.
5. To ensure that the new setting has taken effect, wait approximately five minutes.
6. Restart all running clusters.

## Disable access for individual compute clusters

You can also disable direct access to the Hive metastore gradually, on a cluster-by-cluster basis. This approach can be useful during a Unity Catalog migration when you want to reduce reliance on Hive metastore incrementally until you can disable it for the entire workspace.

To disable direct access, set the following [Spark configurations](<../18_Compute/configure/10_Advanced_settings.md#spark-configuration>) on the cluster:

```
spark.databricks.unityCatalogOnlyMode True
spark.databricks.sql.initial.catalog.namespace <catalog-name>
```

Replace `<catalog-name>` with the name of a Unity Catalog catalog that exists in your metastore. When you enable Unity Catalog-only mode, you must also set an initial catalog because the cluster can no longer use `hive_metastore` as the [default catalog](<../06_Data_guides/default.md>).
