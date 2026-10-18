---
id: "TOOLS/Databricks/MS_Learn/18_Compute/clusters_manage/04_Restart_a_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage classic compute - Restart a compute

[← Terminate a compute](<03_Terminate_a_compute.md>) · [Notebook example: Find long-running compute →](<05_Notebook_example_Find_long_running.md>) · section 4/9 of [Manage classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Learn how to manage Azure Databricks compute, including displaying, editing, starting, terminating, deleting, controlling access, and monitoring performance and logs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage](https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can restart a previously terminated compute from the compute list, the compute detail page, or a notebook. You can also invoke the [Clusters API](https://docs.databricks.com/api/workspace/clusters) endpoint to start a compute programmatically.

Azure Databricks identifies a compute using its unique [cluster ID](https://docs.databricks.com/api/workspace/clusters). When you start a terminated compute, Databricks re-creates the compute with the same ID, automatically installs all the libraries, and reattaches the notebooks.

Note

If you are using a [Trial workspace](https://learn.microsoft.com/en-us/azure/azure-databricks/quickstart-create-databricks-workspace-portal) and the trial has expired, you will not be able to start a compute.

### Restart a compute to update it with the latest images

When you restart a compute, it gets the latest images for the compute resource containers and the VM hosts. It is important to schedule regular restarts for long-running compute such as those used for processing streaming data.

It is your responsibility to restart all compute resources regularly to keep the image up-to-date with the latest image version.

Important

If you enable the [compliance security profile](<../../26_Security_compliance/security_profile.md>) for your account or your workspace, long-running compute is automatically restarted as needed during a scheduled maintenance window. This reduces the risk of an auto-restart disrupting a scheduled job. You can also force a restart during the maintenance window. See [Automatic cluster update](<../../25_Administration/automatic_cluster_update.md>).
