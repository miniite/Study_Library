---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/privileges_e21d18"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage identities, permissions, and privileges for Lakeflow Jobs

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges)

<!-- explainer:start -->
> **From Microsoft Learn** - Manage identities, permissions, and privileges for Lakeflow Jobs: job privileges, the Run as user, Unity Catalog access, and governance best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges](https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow Jobs use two sets of permissions: *job privileges* that control who can view, run, and manage a job, and *Run as* privileges that determine the identity a job uses to access data and other resources. This article explains both, along with governance best practices.

Note

[Secrets](<../../26_Security_compliance/secrets/_index.md>) are not redacted from the classic compute resource's Spark driver's `stdout` and `stderr` streams. To protect sensitive data, by default, Spark driver logs are viewable only by users with CAN MANAGE permission on job compute and all-purpose compute on dedicated or standard access mode. The same default applies to compute resources created from a pool. To allow users with CAN ATTACH TO or CAN RESTART permission to view the logs, set the following property in the compute's [Spark config field](<../../18_Compute/configure/10_Advanced_settings.md#spark-configuration>): `spark.databricks.acl.needAdminPermissionToViewLogs false`.

On legacy compute with No isolation shared access mode, the Spark driver logs can be viewed by users with [CAN VIEW (beta)](<../../26_Security_compliance/access_control/_index.md>), CAN ATTACH TO, CAN RESTART, or CAN MANAGE permission. To limit who can read the logs to only users with the CAN MANAGE permission, set `spark.databricks.acl.needAdminPermissionToViewLogs` to `true`.

Because `spark.databricks.acl.needAdminPermissionToViewLogs` is a compute-level Spark property, you must set it on each compute that needs it. For ephemeral job runs submitted via `jobs/runs/submit`, such as those triggered by an external orchestrator, set the property in `new_cluster.spark_conf` at submission time, along with any `access_control_list` entries.

## Sections (read in order)

1. [Job privileges and the Run-as user](<01_Job_privileges_and_the_Run_as_user.md>)
2. [Default privileges for jobs](<02_Default_privileges_for_jobs.md>)
3. [How jobs interact with Unity Catalog permissions](<03_How_jobs_interact_with_Unity_Catal.md>)
4. [Best practices for jobs governance](<04_Best_practices_for_jobs_governance.md>)
5. [Control access to a job](<05_Control_access_to_a_job.md>)
