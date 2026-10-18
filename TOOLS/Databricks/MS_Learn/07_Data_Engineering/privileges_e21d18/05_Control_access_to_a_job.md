---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/privileges_e21d18/05_Control_access_to_a_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage identities, permissions, and privileges for Lakeflow Jobs - Control access to a job

[← Best practices for jobs governance](<04_Best_practices_for_jobs_governance.md>) · [overview ↑](<_index.md>) · section 5/5 of [Manage identities, permissions, and privileges for Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Manage identities, permissions, and privileges for Lakeflow Jobs: job privileges, the Run as user, Unity Catalog access, and governance best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges](https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Job access control enables job owners and administrators to grant fine-grained permissions on jobs. The following permissions are available:

Note

Each permission includes the grants of permissions below it in the following table.

| Permission | Grant |
| --- | --- |
| IS OWNER | The identity used for **Run as** by default. You can set the **Run as** user to override this. |
| CAN MANAGE | Can edit the job definition, including configuration, tasks, and permissions. Can pause and resume a schedule. |
| CAN MANAGE RUN | Can trigger and cancel job runs. |
| CAN VIEW | Can view job run results, including details, history, and status. |

- The creator of a job has the IS OWNER permission by default.
- A job cannot have more than one owner.
- A group cannot be assigned the IS OWNER permission as an owner.
- Jobs triggered through **Run Now** assume the permissions of the **Run as** user (the owner, by default) and not the user who issued **Run Now**.
- Jobs access control applies to jobs displayed in the **Jobs & Pipelines** UI and their runs. It doesn't apply to:
  - [Notebook workflows](<../../20_Notebooks/notebook_workflows/_index.md>) that run modular or linked code. These use the permissions of the notebook itself. If the notebook comes from Git, a new copy is created and its files inherit the permissions of the user who triggered the run.
  - [Jobs submitted by API](https://docs.databricks.com/api/workspace/jobs). These use the notebook's default permissions unless you explicitly set the `access_control_list` in the API request.

For information on job permission levels, see [Job ACLs](<../../26_Security_compliance/access_control/_index.md>).

### Configure job permissions

To configure permissions for a job in the workspace UI, select an existing job using the following steps:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Optionally, select the **Jobs** and **Owned by me** filters.
3. Click your job's **Name** link.
4. In the **Job details** pane, click **Edit permissions**. The **Permission Settings** dialog appears.
5. Click the **Select User, Group or Service Principal…** field and start typing a user, group, or service principal. The field searches all available identities in the workspace.
6. Click **Add**.
7. Click **Save**.

To change or remove an existing permission, click **Edit permissions** to open the **Permission Settings** dialog. To change a permission, select a different level in the drop-down next to the identity. To remove a permission, click the **x** next to the identity.

### Manage the job owner

Only workspace admins can edit the job owner. Exactly one job owner must be assigned. Job owners can be users or service principals.

## Notebook tasks and API access

When you run a notebook task through the UI, the output (within the notebook) is only accessible if the user has access to the underlying notebook. However, when the same job is run through the API, the run output is visible to the API, even if the API user only has access to the job itself, not the notebook.
