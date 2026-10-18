---
id: "TOOLS/Databricks/MS_Learn/18_Compute/clusters_manage/01_View_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage classic compute - View compute

[← overview](<_index.md>) · [Compute permissions →](<02_Compute_permissions.md>) · section 1/9 of [Manage classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Learn how to manage Azure Databricks compute, including displaying, editing, starting, terminating, deleting, controlling access, and monitoring performance and logs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage](https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view your compute, click ![compute icon](<../../_media/compute_icon_ab0f0a_621374.png>) **Compute** in the workspace sidebar.

On the left side are two columns indicating if the compute has been pinned and the status of the compute. Hover over the status to get more information.

### View compute configuration as a JSON file

Sometimes it can be helpful to view your compute configuration as JSON. This is especially useful when you want to create similar compute using the [Clusters API](https://docs.databricks.com/api/workspace/clusters). When you view an existing compute, go to the **Configuration** tab, click **JSON** in the top right of the tab, copy the JSON, and paste it into your API call. JSON view is read-only.

## Pin a compute

30 days after a compute is terminated, it is permanently deleted. To keep an all-purpose compute configuration after a compute has been [terminated](#cluster-terminate) for more than 30 days, an administrator can pin the compute. Up to 100 compute resources can be pinned.

Admins can pin a compute from the compute list or the compute detail page by clicking the pin icon.

## Edit a compute

You can edit a compute's configuration from the compute details UI.

Note

- Notebooks and jobs that were attached to the compute remain attached after editing.
- Libraries installed on the compute remain installed after editing.
- If you edit any attribute of a running compute (except for the compute size and permissions), you must restart it. This can disrupt users who are currently using the compute.
- You can only edit a running or terminated compute. You can, however, update *permissions* for compute not in those states on the compute details page.

## Clone a compute

To clone an existing compute, select **Clone** from the compute's ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu.

After you select **Clone**, the compute creation UI opens pre-populated with the compute configuration. The following attributes are NOT included in the clone:

- Compute permissions
- Attached notebooks

If you don't want to include the previously installed libraries in the cloned compute, click the drop-down menu next to the **Create compute** button and select **Create without libraries**.
