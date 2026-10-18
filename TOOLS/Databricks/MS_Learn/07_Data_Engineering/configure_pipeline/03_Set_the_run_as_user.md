---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_pipeline/03_Set_the_run_as_user"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure pipelines - Set the run-as user

[← Compute configuration options](<02_Compute_configuration_options.md>) · [Other configuration considerations →](<04_Other_configuration_considerations.md>) · section 3/4 of [Configure pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Configure Lakeflow pipelines in the workspace UI: source code, target catalog and schema, compute, run-as identity, product edition, and pipeline mode.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline](https://learn.microsoft.com/en-us/azure/databricks/ldp/configure-pipeline); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Run-as user allows you to change the identity that a pipeline uses to run, and the ownership of the tables it creates or updates. This is useful in situations where the original user who created the pipeline has been deactivated, for example, if they left the company. In those cases, the pipeline can stop working, and the tables it published can become inaccessible to others. By updating the pipeline to run as a different identity, such as a service principal, and reassigning ownership of the published tables, you can restore access and ensure the pipeline continues to function. Running pipelines as service principals is considered a best practice because they are not tied to individual users, making them more secure, stable, and reliable for automated workloads.

### Required permissions

**For the user making the change:**

- **CAN\_MANAGE** permissions on the pipeline
- **CAN\_USE** role on the service principal (if setting run-as to a service principal)
- Membership in the group, or **Assume** permission on the group (if setting run-as to a group). See [Set the run-as identity to a group](#run-as-group).

**For the run-as user, service principal, or group:**

- **Workspace Access:**

  - **Workspace access** permission to operate within the workspace
  - **Can use** permission on cluster policies used by the pipeline
  - Compute creation permission in the workspace
- **Source Code Access:**

  - **Can read** permission on all notebooks included in the pipeline source code
  - **Can read** permission on workspace files if the pipeline uses them
- **Unity Catalog Permissions** (for pipelines using Unity Catalog):

  - `USE CATALOG` on the target catalog
  - `USE SCHEMA` and `CREATE TABLE` on the target schema
  - `MODIFY` permission on existing tables that the pipeline updates
  - `CREATE SCHEMA` permission if the pipeline creates new schemas
- **Legacy Hive metastore Permissions** (for pipelines using Hive metastore):

  - `SELECT` and `MODIFY` permissions on target databases and tables
- **Additional Cloud Storage Access** (if applicable):

  - Permissions to read from source storage locations
  - Permissions to write to target storage locations

### How to set the run-as user

You can set the `run-as` user through the pipeline settings from the pipeline monitoring page or the pipeline editor. To change the user from the pipeline monitoring page:

1. Click **Jobs & Pipelines** to open the list of pipelines, and select the name of the pipeline you wish to edit.
2. On the pipeline monitoring page, click **Settings**.
3. In the **Pipeline settings** sidebar, click **![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) Edit** next to **Run as**.
4. In the edit widget, select one of the following options:
   - Your own user account
   - A service principal for which you have **CAN\_USE** permission
   - An account group that you are a member of, or that you have **Assume** permission on. See [Set the run-as identity to a group](#run-as-group).
5. Click **Save** to apply the changes.

When you successfully update the run-as user:

- The pipeline identity changes to use the new user, service principal, or group for all future runs
- In Unity Catalog pipelines, the owner of tables published by the pipeline is updated to match the new run-as identity
- Future pipeline updates use the permissions and credentials of the new run-as identity
- Like any settings change, the new identity applies to the next pipeline update: continuous pipelines automatically restart with the new identity, while triggered pipelines apply it on their next run. The run-as change can interrupt an active update. See [How configuration changes take effect](#config-changes-take-effect).

Note

If the update of run-as fails, you receive an error message explaining the reason for the failure. Common issues include insufficient permissions on the service principal.

### Set the run-as identity to a group

Setting a pipeline's **Run as** identity to an account group works the same way as setting it to a user or a service principal. Pipeline updates run with the group's permissions, and in Unity Catalog pipelines the tables the pipeline publishes are owned by the group. Use a group when you want a team to own an automated pipeline rather than tying it to one person's account, so the pipeline keeps working as team membership changes.

In Azure Databricks, a role is implemented as a group, so a pipeline whose **Run as** is set to a group runs as that role. See [Role-based access control (RBAC)](<../../26_Security_compliance/rbac.md>).

Setting **Run as** to a group does not change who owns the pipeline. Ownership and the run-as identity are separate settings. To change the owner, see [Change the pipeline owner](<../privileges.md#change-owner>).

To configure **Run as** to a group, you must either:

- Be a member of the group, or
- Have **Assume** permission on the group, if the group is being used for [exclusive access](<../../26_Security_compliance/exclusive_access/_index.md>).

The group must be an account group that is assigned to the workspace. Workspace-local groups cannot be used as a run-as identity, and neither can the broad built-in groups `admins`, `users`, and `account users`.

Grant the group every permission the pipeline needs, as listed in [Required permissions](#required-permissions). Because updates run as the group, granting yourself access to the pipeline's source code and data is not enough.

To set **Run as** to a group in the workspace UI, follow the steps in [How to set the run-as user](#how-to-set-the-run-as-user) and search for the group in the edit widget. Groups appear alongside users and service principals. To confirm the change, reopen the **Pipeline settings** sidebar and check that **Run as** shows the group.

To set a group as the run-as identity with the REST API, set `run_as.group_name` to the group's name. To create a pipeline that runs as a group, run the following:

```json
{
  "name": "sales-etl",
  "run_as": {
    "group_name": "Test Group"
  }
}
```

For the full request, see [Create a pipeline](https://docs.databricks.com/api/workspace/pipelines/create). When you update an existing pipeline definition, set `updated_run_as.group_name` instead.

To set a group as the run-as identity in a Declarative Automation Bundles bundle, set `group_name` in the pipeline resource's `run_as` mapping:

```yaml
resources:
  pipelines:
    sales_etl:
      name: sales-etl
      run_as:
        group_name: Test Group
```

A `SET OWNER TO` SQL statement cannot set a group as the owner of a materialized view or streaming table. Use the workspace UI for that. See [Use `ALTER` statements with pipeline datasets](<../using_alter_sql.md>).

Jobs support the same run-as group configuration. See [Set Run as to a group](<../privileges_e21d18/_index.md>).
