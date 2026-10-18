---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_project_permissions/02_Default_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage project permissions - Default permissions

[← Authentication architecture](<01_Authentication_architecture.md>) · [Grant project permissions →](<03_Grant_project_permissions.md>) · section 2/4 of [Manage project permissions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Grant and manage permissions for Lakebase Postgres projects to control who can access and manage project resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a Lakebase project, the following permissions are automatically assigned to identities in the workspace where the project was created:

| Identity/Group | Permission | Description |
| --- | --- | --- |
| **Workspace users** | CAN CREATE | All workspace users can view and create projects |
| **Project owner** | CAN MANAGE | The user who created the project has full control |
| **Workspace admins** | CAN MANAGE | All workspace admins have full control |

These default permissions ensure that the project creator and workspace admins have full control, while all workspace users can discover and create project resources. To grant access to others, you must explicitly grant CAN USE or CAN MANAGE permissions to specific users, groups, or service principals.

Note

**About workspace users and admins:**

- **Workspace users** are all users in the workspace, who are members of the `users` group. See [Default workspace permissions](<../../26_Security_compliance/default_permissions.md>).
- **Workspace admins** have elevated privileges and can manage all projects in the workspace. See [Create a workspace](<../../25_Administration/workspace.md>).
- Project permissions are scoped to the workspace where the project was created. Users from other workspaces don't automatically have access to your project.
