---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_project_permissions/03_Grant_project_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage project permissions - Grant project permissions

[← Default permissions](<02_Default_permissions.md>) · [Understanding permission levels →](<04_Understanding_permission_levels.md>) · section 3/4 of [Manage project permissions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Grant and manage permissions for Lakebase Postgres projects to control who can access and manage project resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To grant project permissions to other users, groups, or service principals:

1. Navigate to your project in the Lakebase App.
2. Click **Settings** in the left sidebar.
3. Scroll to the **Project permissions** section.
4. Click **Grant permission**.
5. Select the identity, group, or service principal you want to grant access to.
6. Choose the permission level: **CAN USE** or **CAN MANAGE**.
7. Click **Grant**.

![Grant project permission](<../../_media/grant_project_permissions_4eb333_b50ae5.png>)

Note

Only users with CAN MANAGE permission on the project can grant or modify permissions.

Important

**About permission enforcement:**

Project permissions are enforced through the API. If you attempt to perform an action you don't have permission for (such as creating a branch without CAN MANAGE), the operation will fail.

Currently, the Lakebase UI does not yet hide features or disable buttons based on your permission level. You may see options for actions you cannot perform. When you attempt these actions, you'll receive a permission error.

## Modify or revoke permissions

To modify or revoke permissions:

1. Navigate to your project's **Settings** in the Lakebase App.
2. In the **Project permissions** section, find the user, group, or service principal.
3. To modify permissions: Click ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) the edit icon next to the identity and select a different permission level.
4. To revoke access: Click the delete icon next to the identity and confirm the deletion.

Important

You cannot modify or remove permissions for workspace admins or the project owner. These permissions are set by default and cannot be changed.

To manage project permissions using the REST API, CLI, SDKs, or Terraform, see [Grant permissions programmatically](<../grant_permissions_programmatically.md>).

## Project permission capabilities

Each permission level (CAN CREATE, CAN USE, CAN MANAGE) allows different actions on project resources including projects, branches, snapshots, compute endpoints, and operations.

For a complete list of what actions each permission level allows, see [Lakebase project ACLs](<../../26_Security_compliance/access_control/_index.md>).
