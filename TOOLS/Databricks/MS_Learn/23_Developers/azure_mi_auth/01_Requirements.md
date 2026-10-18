---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_mi_auth/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure managed identities with Azure Databricks - Requirements

[← overview](<_index.md>) · [Step 5: Create and log in to an Azure VM →](<02_Step_5_Create_and_log_in_to_an_Azu.md>) · section 1/3 of [Use Azure managed identities with Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to set up and use Azure managed identities authentication for Azure Databricks to authenticate managed identities for Azure resources with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Azure RBAC permissions](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identities-faq#which-azure-rbac-permissions-are-required-to-use-a-managed-identity-on-a-resource) to create and assign managed identities.
- Account or workspace admin role to assign managed identities to Azure Databricks. See [Assign account admin roles to a user](<../../25_Administration/users/_index.md>) and [Assign the workspace admin role to a user](<../../25_Administration/users/_index.md>).
- [Virtual Machine Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#virtual-machine-contributor) and [Managed Identity Operator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#managed-identity-operator) roles to create an Azure VM and assign the managed identity to it.

## Step 1: Create a user-assigned managed identity

Create a user-assigned managed identity for Azure resources. Azure supports both system-assigned and user-assigned managed identities. Databricks recommends using user-assigned managed identities for Azure managed identities authentication with Azure Databricks.

To create a user-assigned managed identity, follow the instructions in [Manage user-assigned managed identities using the Azure portal](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/manage-user-assigned-managed-identities-azure-portal#create-a-user-assigned-managed-identity).

After creating the managed identity, copy the **Client ID** value from the managed identity's overview page. You'll need this value in Steps 2, 3, and 7.

## Step 2: Assign the managed identity to your account

Assign your managed identity to your Azure Databricks account. Databricks treats managed identities as service principals. If you don't need account-level access, skip to Step 3.

Follow the instructions in  [Add service principals to your account](<../../25_Administration/manage_service_principals/_index.md>). Choose **Microsoft Entra ID managed** and paste the **Client ID** from Step 1 as the Microsoft Entra application ID.

## Step 3: Assign the managed identity to your workspace

Assign the managed identity to your Azure Databricks workspace. Databricks treats managed identities as service principals. Follow the instructions in [Assign a service principal to a workspace](<../../25_Administration/manage_service_principals/_index.md>).

When adding the service principal:

- **If your workspace is enabled for identity federation**: Select the service principal you created in Step 2.
- **If your workspace isn't enabled for identity federation**: Use the **Client ID** from Step 1 as the **ApplicationId**.

## Step 4: Get the Azure resource ID for your workspace

Get the resource ID that Azure assigns to your Azure Databricks workspace. You'll need this value in Step 7.

1. In your Azure Databricks workspace, click your username in the top bar and click **Azure Portal**.
2. On the side pane, in the **Settings** section, click **Properties**.
3. In the **Essentials** section, copy the **Id** value. It should look similar to the following:

   ```
   /subscriptions/<subscription-id>/resourceGroups/<resource-group-id>/providers/Microsoft.Databricks/workspaces/<workspace-id>
   ```
