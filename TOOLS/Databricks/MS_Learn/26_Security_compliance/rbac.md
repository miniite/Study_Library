---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/rbac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Role-based access control (RBAC)

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about role-based access control (RBAC) in Databricks, which lets users assume a role with scoped permissions for the duration of a session.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

An account admin must first enable the **Role-based access control (RBAC)** setting on the account [Previews page](<../25_Administration/manage_previews.md#account>). The same setting then becomes available on the workspace [Previews page](<../25_Administration/manage_previews.md#workspace>), where a workspace admin enables it for each workspace.

Role-based access control (RBAC) lets users **assume a role** in Azure Databricks, using only that role's permissions for the duration of the session. RBAC enables **exclusive access**: users must assume a role to access sensitive data, which prevents them from accessing that data when acting as their user identity and from mixing data across use cases, clinical trials, projects, or clients.

In Azure Databricks, a role is implemented as a group. You grant users, service principals, or other groups the **Assume** permission on a group, which when assumed behaves as a role. All members of a group automatically have Assume permission on that group. Non-members can also be granted Assume directly. Users can assume the role through several methods, including the role switcher in the Workspace UI, dedicated access mode clusters assigned to a group, the CLI, the API, and third-party BI tools. See [Switch roles](<switch_roles.md>).

![Diagram comparing group-member permission inheritance (left) with role assumption (right). When a user assumes a role, only the role's permissions apply for the session, replacing the user's inherited group permissions.](<../_media/rbac_member_versus_assumer_permissions_f_b735a3.png>)

## How it works

By default, an identity's permissions are the permissions granted to it directly plus the permissions it **inherits** from every group it is a member of. Someone in several groups can access everything those groups can access — their permissions accumulate as an ambient set that follows them everywhere. Assuming a role **replaces** that inherited set with only the assumed role's permissions for the session, which is what enables exclusive access. This applies to service principals and other identities, not just interactive users.

When a user assumes a role:

- The assumed role's permissions **replace** (not combine with) the user's own permissions. While acting as the role, the user cannot access data or assets through their user identity.
- A user can only act as one role at a time.
- To act as a different role or return to their user identity, they must switch again.
- All groups assigned to a workspace inherit permissions from the workspace's `users` system group. This means users acting as a role can still see catalogs, Unity Catalog entities, compute, and workspace assets shared with all workspace users, in addition to what the role has been granted directly.
- All actions taken as the role are attributed to the role. Audit logs record both `identity_metadata.run_by` (the user who assumed the role) and `identity_metadata.run_as` (the role).
- The role owns any Unity Catalog and workspace assets created while acting as the role (notebooks, SQL queries, SQL warehouses, jobs).

## Manage the Assume permission

The **Assume** permission lets users, service principals, or groups assume a role. Because a role is implemented as a group in Azure Databricks, you grant Assume on the underlying group. All members of a group automatically have Assume permission on that group, so you only need to grant Assume to users, service principals, or groups that are not members.

To grant or revoke Assume on a group using the account console, the workspace admin settings UI, or the Access Control API, see [Manage permissions on a group](<../25_Administration/manage_groups/_index.md>).

## In this section

| Topic | Description |
| --- | --- |
| [Switch roles](<switch_roles.md>) | Assume a role using the role switcher, dedicated access mode clusters, the CLI, the API, or third-party BI tools. |
| [Use RBAC with ABAC](<abac_interaction/_index.md>) | How RBAC and Unity Catalog ABAC interact, identity-function behavior when assuming a role, and combined-use patterns. |
| [Model exclusive access](<exclusive_access/_index.md>) | Use case: patterns for setting up exclusive access using either a Azure Databricks account-local group or a group synced from Microsoft Entra ID. Includes [Workspace asset sharing controls](<sharing_controls.md>) as a sub-topic. |
| [Role-based access control (RBAC) limitations](<limitations.md>) | Features that are not supported or only partially supported when assuming a role, plus other constraints. |

## Next steps

| Resource | Description |
| --- | --- |
| [Manage groups](<../25_Administration/manage_groups/_index.md>) | Create, edit, and assign groups to workspaces. |
| [Groups](<../25_Administration/groups.md>) | Understand how account groups, groups synced from Microsoft Entra ID, and workspace-local groups fit together. |
| [Dedicated compute group access](<../18_Compute/group_access.md>) | Run workloads on compute that is reserved for a group. |
