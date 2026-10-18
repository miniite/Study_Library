---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/access_control/02_Compute_ACLs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access control lists - Compute ACLs

[← Access control lists overview](<01_Access_control_lists_overview.md>) · [Database instance ACLs →](<03_Database_instance_ACLs.md>) · section 2/9 of [Access control lists](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Learn how to manage access to Azure Databricks securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

CAN VIEW is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use CAN VIEW, the **Can view compute permission** workspace preview must be enabled. Workspace admins can manage this preview from the **Previews** page. See  [Manage workspace-level previews](<../../25_Administration/manage_previews.md#workspace>).

Important

On compute resources that use the legacy access mode **No isolation shared**, users with CAN VIEW or CAN ATTACH TO permission can view the service account
keys in the log4j file. Use caution when granting this permission. For more detail on this mode and how to restrict it, see [What are no isolation shared clusters?](<../../25_Administration/no_isolation_shared.md#what-are-no-isolation-shared-clusters>).

| Ability | NO PERMISSIONS | CAN VIEW | CAN ATTACH TO | CAN RESTART | CAN MANAGE |
| --- | --- | --- | --- | --- | --- |
| Attach notebook to compute |  |  | ✓ | ✓ | ✓ |
| View Spark UI |  | ✓ | ✓ | ✓ | ✓ |
| View compute metrics |  | ✓ | ✓ | ✓ | ✓ |
| Terminate compute |  |  |  | ✓ | ✓ |
| Start and restart compute |  |  |  | ✓ | ✓ |
| View driver logs |  |  |  |  | ✓ [(see note)](#log-access-note) |
| Edit compute |  |  |  |  | ✓ |
| Attach library to compute |  |  |  |  | ✓ |
| Resize compute |  |  |  |  | ✓ |
| Modify permissions |  |  |  |  | ✓ |

Note

[Secrets](<../secrets/_index.md>) are not redacted from the classic compute resource's Spark driver's `stdout` and `stderr` streams. To protect sensitive data, by default, Spark driver logs are viewable only by users with CAN MANAGE permission on job compute and all-purpose compute on dedicated or standard access mode. The same default applies to compute resources created from a pool. To allow users with CAN ATTACH TO or CAN RESTART permission to view the logs, set the following property in the compute's [Spark config field](<../../18_Compute/configure/10_Advanced_settings.md#spark-configuration>): `spark.databricks.acl.needAdminPermissionToViewLogs false`.

On legacy compute with No isolation shared access mode, the Spark driver logs can be viewed by users with [CAN VIEW (beta)](<_index.md>), CAN ATTACH TO, CAN RESTART, or CAN MANAGE permission. To limit who can read the logs to only users with the CAN MANAGE permission, set `spark.databricks.acl.needAdminPermissionToViewLogs` to `true`.

Because `spark.databricks.acl.needAdminPermissionToViewLogs` is a compute-level Spark property, you must set it on each compute that needs it. For ephemeral job runs submitted via `jobs/runs/submit`, such as those triggered by an external orchestrator, set the property in `new_cluster.spark_conf` at submission time, along with any `access_control_list` entries.

## Dashboard ACLs

| Ability | NO PERMISSIONS | CAN VIEW/CAN READ\* | CAN RUN | CAN EDIT | CAN MANAGE |
| --- | --- | --- | --- | --- | --- |
| View dashboard, results, and datasets |  | ✓ | ✓ | ✓ | ✓ |
| Interact with widgets |  | ✓ | ✓ | ✓ | ✓ |
| Refresh the dashboard |  | ✓ | ✓ | ✓ | ✓ |
| Edit dashboard |  |  |  | ✓ | ✓ |
| Clone dashboard |  | ✓ | ✓ | ✓ | ✓ |
| Publish dashboard snapshot |  |  |  | ✓ | ✓ |
| Modify permissions |  |  |  |  | ✓ |
| Delete dashboard |  |  |  |  | ✓ |

\* The workspace UI refers to view-only access as CAN VIEW, while the Permissions API uses CAN READ to represent the same level of access.
