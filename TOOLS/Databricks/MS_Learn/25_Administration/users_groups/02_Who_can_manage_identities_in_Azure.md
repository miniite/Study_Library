---
id: "TOOLS/Databricks/MS_Learn/25_Administration/users_groups/02_Who_can_manage_identities_in_Azure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage users, service principals, and groups - Who can manage identities in Azure Databricks?

[← Azure Databricks identities](<01_Azure_Databricks_identities.md>) · [Identity management workflows →](<03_Identity_management_workflows.md>) · section 2/4 of [Manage users, service principals, and groups](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to manage users, groups, and service principals in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To manage identities in Azure Databricks, you must have one of the following roles:

| Role | Capabilities |
| --- | --- |
| Account admins | - Add, update, and delete users, service principals, and groups in the account. - Assign admin roles and grant users access to workspaces. - Automatically have the Manage permission on all groups and the service principal manager role on all service principals in the account. |
| Workspace admins | - Add users, service principals, and groups to the Azure Databricks account. - Cannot update or delete users or service principals in the account. - Grant users, service principals, and groups access to their workspaces. - Manage legacy [workspace-local groups](<../workspace_local_groups.md>). - Automatically have the Manage permission on groups they create and the service principal manager role on service principals they create. |
| Group managers | - Manage group membership and delete groups. - Assign the Manage and Assume permissions on the group to other principals. |
| Service principal managers | - Add, update, and remove roles on service principals. |

To establish your first account admin, see [Establish your first account admin](<../admin_concepts/_index.md>).
