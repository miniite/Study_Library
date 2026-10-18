---
id: "TOOLS/Databricks/MS_Learn/18_Compute/clusters_manage/02_Compute_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage classic compute - Compute permissions

[← View compute](<01_View_compute.md>) · [Terminate a compute →](<03_Terminate_a_compute.md>) · section 2/9 of [Manage classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Learn how to manage Azure Databricks compute, including displaying, editing, starting, terminating, deleting, controlling access, and monitoring performance and logs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage](https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are five permission levels a user or group can have on a compute resource: NO PERMISSIONS, CAN VIEW (Beta), CAN ATTACH TO, CAN RESTART, and CAN MANAGE. CAN VIEW requires your workspace to be enabled for the **Can view compute permission** preview. See [Compute ACLs](<../../26_Security_compliance/access_control/_index.md>).

Note

[Secrets](<../../26_Security_compliance/secrets/_index.md>) are not redacted from the classic compute resource's Spark driver's `stdout` and `stderr` streams. To protect sensitive data, by default, Spark driver logs are viewable only by users with CAN MANAGE permission on job compute and all-purpose compute on dedicated or standard access mode. The same default applies to compute resources created from a pool. To allow users with CAN ATTACH TO or CAN RESTART permission to view the logs, set the following property in the compute's [Spark config field](<../configure/10_Advanced_settings.md#spark-configuration>): `spark.databricks.acl.needAdminPermissionToViewLogs false`.

On legacy compute with No isolation shared access mode, the Spark driver logs can be viewed by users with [CAN VIEW (beta)](<../../26_Security_compliance/access_control/_index.md>), CAN ATTACH TO, CAN RESTART, or CAN MANAGE permission. To limit who can read the logs to only users with the CAN MANAGE permission, set `spark.databricks.acl.needAdminPermissionToViewLogs` to `true`.

Because `spark.databricks.acl.needAdminPermissionToViewLogs` is a compute-level Spark property, you must set it on each compute that needs it. For ephemeral job runs submitted via `jobs/runs/submit`, such as those triggered by an external orchestrator, set the property in `new_cluster.spark_conf` at submission time, along with any `access_control_list` entries.

### Configure compute permissions

This section describes how to manage permissions using the workspace UI. You can also use the [Permissions API](https://docs.databricks.com/api/workspace/permissions) or [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>).

You must have the CAN MANAGE permission on a compute to configure compute permissions.

1. In the sidebar, click **Compute**.
2. On the row for the compute, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) on the right, and select **Edit permissions**.
3. In **Permission Settings**, click the **Select user, group or service principal…** drop-down menu and select a user, group, or service principal.
4. Select a permission from the permission drop-down menu.
5. Click **Add** and click **Save**.
