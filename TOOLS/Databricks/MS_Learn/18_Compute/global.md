---
id: "TOOLS/Databricks/MS_Learn/18_Compute/global"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/init-scripts/global"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Global init scripts

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/init-scripts/global)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use global init scripts to configure compute environments for all clusters in a workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/init-scripts/global](https://learn.microsoft.com/en-us/azure/databricks/init-scripts/global); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Databricks recommends configuring all init scripts as cluster-scoped init scripts and managing them across your workspace using cluster policies. See [Cluster-scoped init scripts](<cluster_scoped.md>).

A global init script runs on all clusters in your workspace configured with dedicated (formerly single user) or legacy no-isolation shared access mode. Only workspace admins can create global init scripts. You can create them using either the UI or REST API.

Important

Before using global init scripts, consider the following:

- Global init scripts do not run on SQL warehouses, [model serving clusters](<../15_Machine_learning/model_serving/_index.md>), or serverless compute, including Lakeflow pipelines. Only classic compute with dedicated or no-isolation shared access modes are supported.
- It is easy to add libraries or make other modifications that cause unexpected impacts. Whenever possible, use cluster-scoped init scripts instead.
- Any user who creates a cluster and enables cluster log delivery can view the `stderr` and `stdout` output from global init scripts. You should ensure that your global init scripts do not output any sensitive information.

You can troubleshoot global init scripts by configuring [cluster log delivery](<configure/_index.md>) and examining the init script log. See [Init script logging](<logs.md>).

## Add a global init script using the UI

To configure global init scripts using the admin settings:

1. Go to the admin settings and click the **Compute** tab.
2. Click **Manage** next to **Global init scripts**.
3. Click **+ Add**.
4. Name the script and enter it by typing, pasting, or dragging a text file into the **Script** field.

   Note

   The init script cannot be larger than 64KB. If a script exceeds that size, an error message appears when you try to save.
5. If you have more than one global init script configured for your workspace, set the order in which the new script will run.
6. If you want the script to be enabled for all new and restarted clusters after you save, toggle **Enabled**.

   Important

   When you add a global init script or make changes to the name, run order, or enablement of init scripts, those changes do not take effect until you restart the cluster.
7. Click **Add**.

## Add a global init script using Terraform

You can add a global init script by using the [Databricks Terraform provider](<../23_Developers/terraform/_index.md>) and [databricks\_global\_init\_script](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/global_init_script).

## Edit a global init script using the UI

1. Go to the admin settings and click the **Compute** tab.
2. Click **Manage** next to **Global init scripts**.
3. Click a script.
4. Edit the script.
5. Click **Confirm**.

## Configure a global init script using the API

Workspace admins can add, delete, re-order, and get information about the global init scripts in your workspace using the [Global Init Scripts API](https://docs.databricks.com/api/workspace/globalinitscripts).
