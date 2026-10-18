---
id: "TOOLS/Databricks/MS_Learn/18_Compute/clusters_manage/03_Terminate_a_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage classic compute - Terminate a compute

[← Compute permissions](<02_Compute_permissions.md>) · [Restart a compute →](<04_Restart_a_compute.md>) · section 3/9 of [Manage classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn how to manage Azure Databricks compute, including displaying, editing, starting, terminating, deleting, controlling access, and monitoring performance and logs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage](https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To save compute resources, you can terminate a compute. The terminated compute's configuration is stored so that it can be [reused](#cluster-start) (or, in the case of jobs, [autostarted](#autostart-clusters)) at a later time. You can manually terminate a compute or configure the compute to terminate automatically after a specified period of inactivity.

Unless a compute is [pinned](#cluster-pin) or restarted, it is automatically and permanently deleted 30 days after termination. Because this deletion is performed by the system rather than a user or API action, it doesn't appear in audit logs.

Terminated compute appear in the compute list with a gray circle at the left of the compute name.

Note

When you run a job on a new Job compute (which is usually recommended), the compute terminates and is unavailable for restarting when the job is complete. On the other hand, if you schedule a job to run on an existing All-Purpose compute that has been terminated, that compute will [autostart](#autostart-clusters).

Important

If you are using a [Trial Premium workspace](https://learn.microsoft.com/en-us/azure/azure-databricks/quickstart-create-databricks-workspace-portal), all running compute resources are terminated:

- When you upgrade a workspace to full Premium.
- If the workspace is not upgraded and the trial expires.

### Manual termination

You can manually terminate a compute from the compute list (by clicking the square on the compute's row) or the compute detail page (by clicking **Terminate**).

### Automatic termination

You can also set auto termination for a compute. During compute creation, you can specify an inactivity period in minutes after which you want the compute to terminate.

If the difference between the current time and the last command run on the compute is more than the inactivity period specified, Azure Databricks automatically terminates that compute.

A compute is considered inactive when all commands on the compute, including Spark jobs, Structured Streaming, JDBC calls, and Azure Databricks web terminal activity have finished executing.

Warning

- Compute do not report activity resulting from the use of DStreams. This means that an auto-terminating compute may be terminated while it is running DStreams. Turn off auto termination for compute running DStreams or consider using Structured Streaming.
- Idle compute continue to accumulate DBU and cloud instance charges during the inactivity period before termination.

#### Configure automatic termination

You can configure automatic termination in the new compute UI. Ensure that the box is checked, and enter the number of minutes in the **Terminate after \_\_\_ of minutes of inactivity** setting.

The inactivity period must be between 10 and 10,000 minutes (about 7 days). The same limits apply to the `autotermination_minutes` field in the [Create cluster API](https://docs.databricks.com/api/workspace/clusters/create#autotermination_minutes).

You can opt out of auto termination by clearing the Auto Termination checkbox or by specifying an inactivity period of `0`.

Note

Auto termination is best supported in the latest Spark versions. Older Spark versions have known limitations which can result in inaccurate reporting of compute activity. For example, compute running JDBC, R, or streaming commands can report a stale activity time that leads to premature compute termination. Please upgrade to the most recent Spark version to benefit from bug fixes and improvements to auto termination.

### Unexpected termination

Sometimes a compute is terminated unexpectedly, not as a result of a manual termination or a configured automatic termination.

For a list of termination reasons and remediation steps, see the [Knowledge Base](https://learn.microsoft.com/en-us/azure/databricks/kb/clusters/termination-reasons).

## Delete a compute

Deleting a compute terminates the compute and removes its configuration. To delete a compute, select **Delete** from the compute's ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu.

Warning

You cannot undo this action.

To delete a pinned compute, it must first be unpinned by an administrator.

You can also invoke the [Clusters API](https://docs.databricks.com/api/workspace/clusters) endpoint to delete a compute programmatically.
