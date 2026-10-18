---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/privileges_e21d18/02_Default_privileges_for_jobs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage identities, permissions, and privileges for Lakeflow Jobs - Default privileges for jobs

[← Job privileges and the Run-as user](<01_Job_privileges_and_the_Run_as_user.md>) · [How jobs interact with Unity Catalog permissions →](<03_How_jobs_interact_with_Unity_Catal.md>) · section 2/5 of [Manage identities, permissions, and privileges for Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Manage identities, permissions, and privileges for Lakeflow Jobs: job privileges, the Run as user, Unity Catalog access, and governance best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges](https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Jobs have the following privileges set by default:

- The creator of the job is granted the IS OWNER permission on the job.
- Workspace admins are granted the CAN MANAGE permission on the job.
- The creator of the job is set for **Run as**.
- The **Run as** user's permissions are used when running the job (including the tasks within the job).

Because the default is to set the creator to both the owner and the **Run as** user, the creator's privileges are used when running the job by default. Databricks recommends changing the **Run as** user to a service principal, so that privileges can be controlled separately from the owner's privileges, and so that jobs do not break when the owner leaves or has changed privileges.

### Admin permissions for jobs

By default, workspace admins can change the job owner or **Run as** configuration to any user or service principal in the workspace. Account admins can configure the `RestrictWorkspaceAdmins` setting to change this behavior. See [Restrict workspace admins](<../../25_Administration/restrict_workspace_admins.md>).
