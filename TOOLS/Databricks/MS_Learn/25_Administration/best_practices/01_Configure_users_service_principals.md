---
id: "TOOLS/Databricks/MS_Learn/25_Administration/best_practices/01_Configure_users_service_principals"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Identity best practices - Configure users, service principals, and groups

[← overview](<_index.md>) · [Enable identity federation →](<02_Enable_identity_federation.md>) · section 1/4 of [Identity best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to migrate to identity federation, which enables you to manage all of your users, groups, and service principals in the Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are three types of Azure Databricks identity:

- **Users**: User identities recognized by Azure Databricks and represented by email addresses.
- **Service principals**: Identities for use with jobs, automated tools, and systems such as scripts, apps, and CI/CD platforms.
- **Groups**: Groups simplify identity management, making it easier to assign access to workspaces, data, and other securable objects.

Databricks recommends creating service principals to run production jobs or modify production data. If all processes that act on production data run using service principals, interactive users do not need any write, delete, or modify privileges in production. This eliminates the risk of a user overwriting production data by accident.

It is best practice to assign access to workspaces and access-control policies in Unity Catalog to groups, instead of to users individually. All Azure Databricks identities can be assigned as members of groups, and members inherit permissions that are assigned to their group.

The following are the administrative roles that can manage Azure Databricks identities:

- **Account admins** can add users, service principals, and groups to the account and assign them admin roles. They can give users access to workspaces, as long as those workspaces use identity federation.
- **Workspace admins** can add users, service principals to the Azure Databricks account. They can also add groups to the Azure Databricks account if their workspaces are enabled for identity federation. Workspace admins can grant users, service principals, and groups access to their workspaces.
- **Group managers** can manage group membership. They can also assign other users the group Manage and Assume permissions.
- **Service principal managers** can manage roles on a service principal.

Databricks recommends that there be a limited number of account admins per account and workspace admins in each workspace.

### Sync users and groups automatically from Microsoft Entra ID

Databricks recommends using automatic identity management to add users, service principals, and groups from Microsoft Entra ID into Azure Databricks without configuring an application in Microsoft Entra ID. When automatic identity management is enabled, you can directly search in identity federated workspaces for Microsoft Entra ID users, service principals, and groups and add them to your workspace. Azure Databricks uses Microsoft Entra ID as the source of truth, so any changes to users or group memberships are respected in Azure Databricks. Automatic identity management is enabled by default for accounts created after August 1, 2025.

Users can also share dashboards with any user, service principal, or group in Microsoft Entra ID. When shared, those users, service principals, and members of groups are automatically added to the Azure Databricks account upon login.

Automatic identity management is only supported in identity federated workspaces. For more information on identity federation, see [Automatic identity management](<../automatic_identity_management/_index.md>).
