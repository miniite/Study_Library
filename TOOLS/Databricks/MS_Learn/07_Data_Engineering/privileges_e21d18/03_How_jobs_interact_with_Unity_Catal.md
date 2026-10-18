---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/privileges_e21d18/03_How_jobs_interact_with_Unity_Catal"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage identities, permissions, and privileges for Lakeflow Jobs - How jobs interact with Unity Catalog permissions

[← Default privileges for jobs](<02_Default_privileges_for_jobs.md>) · [Best practices for jobs governance →](<04_Best_practices_for_jobs_governance.md>) · section 3/5 of [Manage identities, permissions, and privileges for Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Manage identities, permissions, and privileges for Lakeflow Jobs: job privileges, the Run as user, Unity Catalog access, and governance best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges](https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Jobs run as the identity of the user in the **Run as** setting. When running tasks, this identity is evaluated against permission grants for the following resources that might be used in those tasks:

- Unity Catalog-managed assets, including tables, volumes, models, and views.
- Legacy table access control lists (ACLs) for assets registered in the legacy Hive metastore.
- ACLs for compute, notebooks, queries, and other workspace assets.
- Databricks secrets. See [Secret management](<../../26_Security_compliance/secrets/_index.md>).

Note

Unity Catalog grants and legacy table ACLs require compatible compute access modes. See [Configure compute for jobs](<../compute.md>).

### When privileges are evaluated

Job privileges are evaluated when a user performs an action on that job, such as editing or running the job.

**Run as** privileges are evaluated during a job run. So each task might check privileges when the task starts or during the run.

Note

Not all **Run as** privileges are verified at the beginning of a job run. If you change **Run as** user's privileges while a job is running, especially if you remove privileges, the job might fail before it completes.

### SQL tasks and permissions

The file task is the only SQL task type to respect the **Run as** user fully.

SQL queries and alerts respect configured sharing settings.

- **Run as owner**: Runs of the scheduled SQL task always use the identity of the owner of the configured SQL asset.
- **Run as viewer**: Runs of the scheduled SQL task always use the identity set in the job **Run as** field.

To learn more about query sharing settings, see [Configure query permissions](<../../09_Data_warehousing/queries.md#share>).

#### Example

The following scenario illustrates the interaction of SQL sharing settings and the job **Run as** setting:

- User A is the owner of the SQL query named `my_query`.
- User A configures `my_query` with the sharing setting **Run as owner**.
- User B schedules `my_query` as a task in a job named `my_job`.
- User B configures `my_job` to run with a service principal named `prod_sp`.
- When `my_job` runs, it uses the identity for User A to run `my_query`.

Now assume that User B does not want this behavior. Starting from the existing configuration, the following occurs:

- User A changes the sharing setting for `my_query` to **Run as viewer**.
- When `my_job` runs, it uses the identify `prod_sp`.

### Configure the Run as user for job runs

To change the **Run as** setting, you must have the CAN MANAGE or IS OWNER permission on the job.

You can set the **Run as** setting to yourself or any service principal in the workspace on which you have the **Service Principal User** entitlement.

To configure the **Run as** setting for a job in the workspace UI, select an existing job using the following steps:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Optionally, select the **Jobs** and **Owned by me** filters, to make it easier to find the job.
3. Click the name of the job in the list.
4. In the **Job details** pane, click the pencil icon next to the **Run as** field.
5. Search for and select a user or service principal.
6. Click **Save**.

For more information on working with service principals, see the following:

- [Service principals](<../../25_Administration/service_principals.md>)
- [Roles for managing service principals](<../../25_Administration/service_principal_acl/_index.md>)
- [List the service principals that you can use](<../../25_Administration/service_principal_acl/_index.md>).

### Set Run as to a group

Setting a job's **Run as** identity to a group works the same way as setting it to a user or service principal: the job runs with that identity's permissions. When the **Run as** identity is a group, all tasks run as the group, the group's permissions are used for data access, and audit logs record `identity_metadata.run_as` as the group. Because jobs are always run by the Jobs service's [application service principal](<../../25_Administration/service_principals.md#system-and-application-service-principals>), `identity_metadata.run_by` always records that identity. Workspace assets created during the run (notebooks, queries, files) are owned by the group.

You do not need to be assuming the group to set **Run as** to it. If you create a job while assuming the group, Azure Databricks sets both the job's **Owner** and **Run as** to the group automatically. You can also set **Run as** to the group manually. To configure **Run as** to a group manually, you must either:

- Be a member of the group, or
- Have **Assume** permission on the group, if the group is being used for [exclusive access](<../../26_Security_compliance/exclusive_access/_index.md>).

The group must be an account group that is assigned to the workspace. Workspace-local groups cannot be used as a run-as identity, and neither can the broad built-in groups `admins`, `users`, and `account users`.

Because the job runs as the group, the group needs access to everything the job uses, including read access to the job's notebooks and workspace files. Granting yourself access is not enough.

To configure **Run as** to a group:

#### Workspace UI

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Click the name of the job in the list.
3. In the **Job details** side pane, click the pencil icon next to the **Run as** field.
4. Search for and select the group.
5. Click **Save**.

#### REST API

Set `run_as.group_name` to the group's name. For example, the following request body creates a job that runs as a group:

```json
{
  "name": "sales-etl",
  "run_as": {
    "group_name": "Test Group"
  }
}
```

For the full request, see [Create a job](https://docs.databricks.com/api/workspace/jobs/create).

#### Bundles

Set `group_name` in the job resource's `run_as` mapping:

```yaml
resources:
  jobs:
    sales_etl:
      name: sales-etl
      run_as:
        group_name: Test Group
```

The top-level and target `run_as` mappings accept only `user_name` or `service_principal_name`. See [Specify a run identity for a Declarative Automation Bundles workflow](<../../23_Developers/run_as.md>).

By default, a bundle deploys its files to the deploying user's home folder, which the group cannot read. Set [workspace.root\_path](<../../23_Developers/reference_7081ff/_index.md>) to a shared location, such as a folder under `/Workspace/Shared`, and grant the group **CAN VIEW** on that folder. See [Folder ACLs](<../../26_Security_compliance/access_control/_index.md>).

Tasks run as the **Run as** group by default. If an individual task's compute is a dedicated access mode cluster assigned to a different principal, the task runs as the cluster-assigned principal instead.

For more on using groups as roles, see [Role-based access control (RBAC)](<../../26_Security_compliance/rbac.md>).
