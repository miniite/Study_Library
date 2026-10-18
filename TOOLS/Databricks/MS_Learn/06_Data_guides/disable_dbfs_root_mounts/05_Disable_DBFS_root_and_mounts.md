---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/disable_dbfs_root_mounts/05_Disable_DBFS_root_and_mounts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disable access to DBFS root and mounts in your existing Azure Databricks workspace - Disable DBFS root and mounts

[← Alternatives to DBFS root and mounts](<04_Alternatives_to_DBFS_root_and_moun.md>) · [overview ↑](<_index.md>) · section 5/5 of [Disable access to DBFS root and mounts in your existing Azure Databricks workspace](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to disable access to Databricks File System (DBFS) root and mounts in your existing Azure Databricks workspace, ensuring that all access and governance is provided by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts](https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can disable DBFS root and mounts in both existing and new workspaces.

As a workspace admin, follow these steps to disable DBFS root and mounts:

1. Log in to your Azure Databricks workspace.
2. Click your user profile icon in the upper-right corner, and select **Settings**.
3. Navigate to Workspace admin and click **Security**.
4. Set **Disable DBFS root and mounts** to **Disabled: DBFS root and mounts cannot be used**.
5. Wait up to 20 minutes for the setting to take effect.
6. Restart all running clusters.

   - **Propagation delay**: It can take up to 20 minutes for the DBFS root and mounts disablement to be propagated entirely.
   - **Cluster restart**: Any running all-purpose compute and SQL warehouses must be **MANUALLY** restarted, this must be done after the 20-minute propagation time for the changes to take effect. If they are not restarted, such clusters will continue to be able to access DBFS root and mounts.

   See [Notebook example: Find long-running compute](<../../18_Compute/clusters_manage/_index.md>) for an example to identify and restart long-running all-purpose compute.
