---
id: "TOOLS/Databricks/MS_Learn/25_Administration/best_practices/02_Enable_identity_federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Identity best practices - Enable identity federation

[← Configure users, service principals, and groups](<01_Configure_users_service_principals.md>) · [Upgrade to identity federation →](<03_Upgrade_to_identity_federation.md>) · section 2/4 of [Identity best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to migrate to identity federation, which enables you to manage all of your users, groups, and service principals in the Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Identity federation enables you to configure users, service principals, and groups in the account console, and then assign those identities access to specific workspaces. This simplifies Azure Databricks administration and data governance.

Azure Databricks enables identity federation by default for all new workspaces, and you cannot disable it.

With identity federation, you configure Azure Databricks users, service principals, and groups once in the account console, rather than repeating the configuration separately in each workspace. Once users, service principals, and groups are added to the account, you can assign them permissions on workspaces. You can only assign account-level identities access to workspaces that are enabled for identity federation.

![Account-level identity diagram](<../../_media/account_level_identity_diagram_35602a_1d4bfe.png>)

To enable a workspace for identity federation, see [Identity federation](<../users_groups/_index.md>). When the assignment is complete, identity federation is marked as **Enabled** on the workspace's Configuration tab in the account console.

Identity federation is enabled on the workspace-level, and you can have a combination of identity federated and non-identity federated workspaces. For those workspaces that are not enabled for identity federation, workspace admins manage their workspace users, service principals, and groups entirely within the scope of the workspace (the legacy model). They cannot use the account console or account-level APIs to assign users from the account to these workspaces, but they can use any of the workspace-level interfaces. Whenever a new user or service principal is added to a workspace using workspace-level interfaces, that user or service principal is synchronized to the account-level. This enables you to have one consistent set of users and service principals in your account.

However, when a group is added to a non-identity federated workspace using workspace-level interfaces, that group is a [workspace-local group](<../groups.md#sources>) and is not added to the account. You should aim to use account groups rather than workspace-local groups. Workspace-local groups cannot be granted access-control policies in Unity Catalog or permissions to other workspaces.
