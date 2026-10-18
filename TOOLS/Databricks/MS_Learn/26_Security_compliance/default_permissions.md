---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/default_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/default-permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Default workspace permissions

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/auth/default-permissions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the default permissions for each new workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/default-permissions](https://learn.microsoft.com/en-us/azure/databricks/security/auth/default-permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes the workspace permissions granted by default when a new workspace is created. In a new workspace, your default permissions depend on whether you're a workspace admin or a non-admin user. For more information about users and groups, see [Manage users, service principals, and groups](<../25_Administration/users_groups/_index.md>).

Audit logs record all changes made to user permissions. The logs show the permission changed and the user who initiated the change. Default permissions are set by Azure Databricks and are shown as initiated by `System-User`.

## Users group

All workspace users are members of the `users` group. By default, the following permissions are granted to the `users` group. A workspace admin can modify the permissions granted to the `users` group.

| Resource | Permission |
| --- | --- |
| Databricks SQL objects | Databricks SQL access entitlement |
| Workspace objects | Workspace access entitlement |
| Directories | CAN MANAGE on the Shared directory |

## Admins group

All workspace admins are members of the `admins` group. The `admins` group always retains its default permissions.

| Resource | Permission |
| --- | --- |
| Tokens | CAN MANAGE |
| Clusters and pools | CAN MANAGE and create all clusters and pools |
| Databricks SQL objects | Databricks SQL access entitlement |
| Workspace objects | Workspace access entitlement |
| Jobs | CAN MANAGE on all jobs |
| Unity Catalog | Default permissions on many Unity Catalog objects when Unity Catalog is enabled by default. See [Workspace admin privileges when workspaces are enabled for Unity Catalog automatically](<../27_Unity_Catalog/admin_privileges/_index.md>) |
| Instance profiles | Use all instance profiles. Assign instance profile access to other users. |
| IAM Roles | Modify permissions on all IAM roles |
| Cluster policies | CAN USE on all IAM roles Assign permissions |
| Registered models | CAN MANAGE on all registered models |
| Directories | CAN MANAGE on the Workspace root directory |

Note

- The `admins` group is granted the Databricks SQL access entitlement by default, but this entitlement can be removed. However, because workspace admins retain entitlement management permissions, they can reassign it to themselves at any time.
- All individual users and service principals assigned to the workspace before the first login will get both the cluster creation entitlement and the instance pool creation entitlement.
