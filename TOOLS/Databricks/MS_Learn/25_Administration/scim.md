---
id: "TOOLS/Databricks/MS_Learn/25_Administration/scim"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sync users and groups from Microsoft Entra ID using SCIM

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to provision users to Azure Databricks using SCIM-enabled IdPs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to configure your identity provider (IdP) and Azure Databricks to provision users and groups to Azure Databricks using [SCIM](http://www.simplecloud.info/), or System for Cross-domain Identity Management, an open standard that allows you to automate user provisioning.

You can also sync users and groups from Microsoft Entra ID using automatic identity management. Automatic identity management does not require you to configure an application in Microsoft Entra ID. It also supports syncing Microsoft Entra ID service principals and nested groups to Azure Databricks, which is not supported using SCIM provisioning. Automatic identity management is enabled by default for accounts created after August 1, 2025. For more information, see [Automatic identity management](<automatic_identity_management/_index.md>). To migrate from SCIM to automatic identity management, see [Migrate to automatic identity management with Microsoft Entra ID](<migrate_to_aim/_index.md>).

Note

The Microsoft Entra ID SCIM provisioning connector is not available in Azure China regions.

## About SCIM provisioning in Azure Databricks

SCIM lets you use an IdP to create users in Azure Databricks, give them the proper level of access, and remove access (deprovision them) when they leave your organization or no longer need access to Azure Databricks.

You can use a SCIM provisioning connector in your IdP or invoke the [SCIM Groups API](https://docs.databricks.com/api/workspace/groups) to manage provisioning. You can also use these APIs to manage identities in Azure Databricks directly, without an IdP.

### Account-level and workspace-level SCIM provisioning

Databricks recommends that you use **account-level SCIM provisioning** to create, update, and delete all users from the account. You manage the assignment of users and groups to workspaces within Azure Databricks. Your workspaces must be [enabled for identity federation](<users_groups/_index.md>) to manage users' workspace assignments.

![Account-level SCIM diagram](<../_media/account_level_scim_diagram_azure_19a405_83f9dd.png>)

**Workspace-level SCIM provisioning** is a legacy configuration that is in Public Preview. If you already have workspace-level SCIM provisioning set up for a workspace, Databricks recommends that you enable the workspace for identity federation, set up account-level SCIM provisioning, and turn off the workspace-level SCIM provisioner. See [Migrate workspace-level SCIM provisioning to the account level](#migrate). For more information on workspace-level SCIM provisioning, see [Provision identities to an Azure Databricks workspace (legacy)](https://learn.microsoft.com/en-us/azure/databricks/archive/workspace-level-scim/).

## Requirements

To provision users and groups to Azure Databricks using SCIM:

- Your Azure Databricks account must have the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- You must be an Azure Databricks account admin.

You can have a maximum of 10,000 combined users and service principals and 5000 groups in an account. Each workspace can have a maximum of 10,000 combined users and service principals and 5000 groups.

## Sync users and groups to your Azure Databricks account

You can sync account-level identities from your Microsoft Entra ID tenant to Azure Databricks using a SCIM provisioning connector.

Important

If you already have SCIM connectors that sync identities directly to your workspaces, you must disable those SCIM connectors when the account-level SCIM connector is enabled. See [Migrate workspace-level SCIM provisioning to the account level](#migrate).

For complete instructions, see [Configure SCIM provisioning using Microsoft Entra ID (Azure Active Directory)](<aad/_index.md>). After you configure account-level SCIM provisioning, Databricks recommends that you allow all users in Microsoft Entra ID to access the Azure Databricks account.

Note

When you remove a user from the account-level SCIM connector, that user is deactivated from the account and all of their workspaces, regardless of whether or not identity federation has been enabled. When you remove a group from the account-level SCIM connector, all users in that group are deactivated from the account and from any workspaces they had access to, (unless they are members of another group or have been directly granted access to the account-level SCIM connector).

### Rotate the account-level SCIM token

If the account-level SCIM token is compromised or if you have business requirements to rotate authentication tokens periodically, you can rotate the SCIM token.

1. As an Azure Databricks account admin, log in to the account console.
2. In the sidebar, click **Security**.
3. Click the **Identity provider setup** tab.
4. In the **Identity management** section, click **Regenerate token**. Make a note of the new token. The previous token will continue to work for 24 hours.
5. Within 24 hours, update your SCIM application to use the new SCIM token.

## Migrate workspace-level SCIM provisioning to the account level

If you are enabling account-level SCIM provisioning and you already have workspace-level SCIM provisioning set up for some workspaces, Databricks recommends that you turn off the workspace-level SCIM provisioner and instead sync users and group to the account level.

1. Create a group in Microsoft Entra ID that includes all of the users and groups that you are currently provisioning to Azure Databricks using your workspace-level SCIM connectors.

   Databricks recommends that this group include all users in all workspaces in your account.
2. Configure a new SCIM provisioning connector to provision users and groups to your account, using the instructions in [Sync users and groups to your Azure Databricks account](#provision-account).

   Use the group or groups that you created in step 1. If you add a user that shares a username (email address) with an existing account user, those users are merged. Existing groups in the account are not affected.
3. Confirm that the new SCIM provisioning connector is successfully provisioning users and groups to your account.
4. Shut down the old workspace-level SCIM connectors that were provisioning users and groups to your workspaces.

   Do not remove users and groups from the workspace-level SCIM connectors before shutting them down. Revoking access from a SCIM connector deactivates the user in the Azure Databricks workspace. For more information, see [Deactivate a user](<users/_index.md>).
5. Migrate workspace-local groups to account groups.

   If you have legacy groups in your workspaces, they are known as *workspace-local groups*. You cannot manage workspace-local groups using account-level interfaces. Databricks recommends that you convert them to account groups. See [Migrate workspace-local groups to account groups](<workspace_local_groups.md#migrate>)
