---
id: "TOOLS/Databricks/MS_Learn/25_Administration/users_groups/03_Identity_management_workflows"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage users, service principals, and groups - Identity management workflows

[← Who can manage identities in Azure Databricks?](<02_Who_can_manage_identities_in_Azure.md>) · [Additional resources →](<04_Additional_resources.md>) · section 3/4 of [Manage users, service principals, and groups](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to manage users, groups, and service principals in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

All new workspaces are enabled for identity federation by default. Identity federation allows you to manage identities centrally at the account level and assign them to workspaces. This page assumes your workspace has identity federation enabled. If you have a legacy workspace without identity federation, use the instructions below to enable it.

### Identity federation

Azure Databricks enables identity federation by default for all new workspaces, and you cannot disable it.

In an identity federated workspace, when you add a user, service principal, or group in workspace admin settings, you can select from identities that exist in your account.

![Add user identity federation](<../../_media/identity_federation_add_user_from_worksp_718061.png>)

To provide Unity Catalog and other Azure Databricks features, Azure Databricks stores your [Azure Databricks identities](#identity-model) and their attributes in the United States and in each region you have a workspace. For more granular control over the regions in which your identities are present, create separate Azure Databricks accounts. Please contact [Support](https://learn.microsoft.com/en-us/azure/databricks/resources/support) for assistance if needed.

To check if your legacy workspace has identity federation enabled, look for **Identity federation: Enabled** on the workspace page in the account console. To enable identity federation for an older workspace, an account admin must enable the workspace for Unity Catalog by assigning a Unity Catalog metastore. See [Enable a workspace for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>).

### Sync identities from your identity provider

Databricks recommends syncing identities from Microsoft Entra ID to Azure Databricks using automatic identity management. Automatic identity management is enabled by default for accounts created after August 1, 2025.

Using automatic identity management, you can directly search for Microsoft Entra ID users, service principals, and groups in workspace admin settings and add them to your workspace and to the Azure Databricks account. Databricks uses Microsoft Entra ID as the source of record, so any changes to users or group memberships are respected in Azure Databricks. For detailed instructions, see [Automatic identity management](<../automatic_identity_management/_index.md>).

### Assign identities to workspaces

To enable a user, service principal, or group to work in an Azure Databricks workspace, an account admin or workspace admin assigns them to the workspace. You can assign workspace access to any user, service principal, or group that exists in the account.

Workspace admins can also add a new user, service principal, or group directly to a workspace. This action automatically adds the identity to the account and assigns it to that workspace.

![Account-level identity diagram](<../../_media/account_level_identity_diagram_35602a_1d4bfe.png>)

For detailed instructions, see:

- [Add users to a workspace](<../users/_index.md>)
- [Add service principals to a workspace](<../manage_service_principals/_index.md>)
- [Add groups to a workspace](<../manage_groups/_index.md>)

### Share dashboards with account users

Users can share published dashboards with other users in the Azure Databricks account, even if those users are not members of their workspace. Using automatic identity management, users can share dashboards with any user in Microsoft Entra ID, which adds the user to the Azure Databricks account upon login. Users in the Azure Databricks account who are not members of any workspace are the equivalent of view-only users in other tools. They can view objects that have been shared with them, but they cannot modify objects. Users in a Azure Databricks account do not have any default access to a workspace, data, or compute resources. For more information, see [User and group management](<../../16_Business_intelligence/admin/_index.md>).

## Authentication

### Single sign-on (SSO)

Single sign-on (SSO) in the form of Microsoft Entra ID-backed login is available in Azure Databricks for all customers by default for both the account console and workspaces. See [Single sign-on using Microsoft Entra ID](<../../26_Security_compliance/auth.md#sso>).

### Just-in-time provisioning

You can configure just-in-time (JIT) provisioning to automatically create new user accounts from Microsoft Entra ID upon their first login. See [Automatically provision users (JIT)](<../../26_Security_compliance/jit.md>).

## Access control

Admins can assign roles, entitlements, and permissions to users, service principals, and groups to control access to workspaces, data, and other securable objects. For more information, see [Access control overview](<../../26_Security_compliance/auth.md#acl>).

## Legacy workspaces without identity federation

For workspaces that aren't enabled for identity federation, workspace admins manage workspace users, service principals, and groups entirely within the scope of the workspace. Users and service principals added to non-identity federated workspaces are automatically added to the account. If the workspace user shares a username (that is, an email address) with an account user or admin that already exists, those users are merged into a single identity. Groups added to non-identity federated workspaces are legacy workspace-local groups that are not added to the account.

To enable identity federation for a legacy workspace, see [Identity federation](#enable-identity-federation).
