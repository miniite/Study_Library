---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/auth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication and access control

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/auth/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage authentication and access control your Azure Databricks account and workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/](https://learn.microsoft.com/en-us/azure/databricks/security/auth/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article introduces authentication and access control in Azure Databricks. For information about securing access to your data, see [Data governance with Unity Catalog](<../27_Unity_Catalog/data_governance.md>).

## Identity provider setup

In the Azure Databricks account console, identity provider configuration lives on a single **Identity provider setup** page. As an account admin, go to **Security** > **Identity provider setup** to manage how users sign in and how identities sync to your account.

The page organizes these controls into the following sections:

- **Authentication**: Configure your sign-in method, such as single sign-on (SSO) with your identity provider, and set your multi-factor authentication (MFA) policy.
- **Identity management**: Manage how users and groups are provisioned to your account, including automatic identity management, SSO just-in-time (JIT) provisioning, and SCIM user provisioning. For eligible or preview accounts, this section also includes identity attributes and the domain access list.
- **Federation policies**: Create policies that let workloads authenticate to Azure Databricks using tokens issued by your identity provider.
- **Unified login**: Apply a single SSO configuration across your account and all Azure Databricks workspaces.

## Single sign-on using Microsoft Entra ID

Single sign-on in the form of Microsoft Entra ID-backed login is available in Azure Databricks account and workspaces by default. You use Microsoft Entra ID single sign-on for both the account console and workspaces. You can enable multi-factor authentication using Microsoft Entra ID.

You can configure just-in-time (JIT) provisioning to automatically create new user accounts from Microsoft Entra ID upon their first login. See [Automatically provision users (JIT)](<jit.md>).

## Sync users and groups from Microsoft Entra ID

Databricks recommends syncing identities from Microsoft Entra ID to Azure Databricks using automatic identity management. Automatic identity management is enabled by default for accounts created after August 1, 2025.

Using automatic identity management, you can directly search in identity federated workspaces for Microsoft Entra ID users, service principals, and groups and add them to your workspace and to the Azure Databricks account. Databricks uses Microsoft Entra ID as the source of record, so any changes to users or group memberships are respected in Azure Databricks. For detailed instructions, see [Automatic identity management](<../25_Administration/automatic_identity_management/_index.md>).

You can also use SCIM provisioning to sync users and groups from Microsoft Entra ID to Azure Databricks, see [Sync users and groups from Microsoft Entra ID using SCIM](<../25_Administration/scim.md>).

## Secure API authentication with OAuth

Azure Databricks OAuth supports secure credentials and access for resources and operations at the Azure Databricks workspace level and supports fine-grained permissions for authorization.

Databricks also supports personal access tokens (PATs), but recommends you use OAuth instead. To monitor and manage PATs, see [Monitor and revoke personal access tokens](<tokens/_index.md>) and [Manage personal access token permissions](<api_access_permissions.md>).

To reduce the need for long-lived service principal secrets, a user who manages a service principal can act as it using OAuth on-behalf-of (OBO), which uses the interactive user-to-machine (U2M) OAuth flow. See [Authenticate as a service principal using OAuth OBO](<../23_Developers/oauth_m2m/_index.md>).

See [Authorize access to Azure Databricks resources](<../23_Developers/auth.md>).

## Access control overview

In Azure Databricks, there are different access control systems for different securable objects. The table below shows which access control system governs which type of securable object.

| Securable object | Access control system |
| --- | --- |
| Workspace-level securable objects | Access control lists |
| Account-level securable objects | Account role based access control |
| Data securable objects | Unity Catalog |

Azure Databricks also provides admin roles and entitlements that are assigned directly to users, service principals, and groups.

For information about securing data, see [Data governance with Unity Catalog](<../27_Unity_Catalog/data_governance.md>).

### Access control lists

In Azure Databricks, you can use access control lists (ACLs) to configure permission to access workspace objects such as notebooks and SQL Warehouses. All workspace admin users can manage access control lists, as can users who have been given delegated permissions to manage access control lists. For more information on access control lists, see [Access control lists](<access_control/_index.md>).

### Account role based access control

You can use account role based access control to configure permission to use account-level objects such as service principals and groups. Account roles are defined once, in your account, and apply across all workspaces. All account admin users can manage account roles, as can users who have been given delegated permissions to manage them, such as group managers and service principal managers.

Follow these articles for more information on account roles on specific account-level objects:

- [Roles for managing service principals](<../25_Administration/service_principal_acl/_index.md>)
- [Manage permissions on a group](<../25_Administration/manage_groups/_index.md>)

### Admin roles and workspace entitlements

There are two main levels of admin privileges available on the Azure Databricks platform:

- Account admins: Manage the Azure Databricks account, including enabling Unity Catalog and user management.

- Workspace admins: Manage workspace identities, access control, settings, and features for individual workspaces in the account.

There are also feature-specific admin roles with a narrower set of privileges. To learn about the available roles, see [Databricks administration overview](<../25_Administration/admin_concepts/_index.md>).

An entitlement is a property that allows a user, service principal, or group to interact with Azure Databricks in a specified way. Workspace admins assign entitlements to users, service principals, and groups at the workspace-level. For more information, see [Manage entitlements](<entitlements.md>).
