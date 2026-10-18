---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_cli_login"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-cli-login"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sign in with the Azure CLI

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-cli-login)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Azure CLI to sign in to Azure Databricks with a user account or service principal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-cli-login](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-cli-login); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to use the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) to sign in to Azure Databricks with either a user account or a Microsoft Entra ID service principal.

## Sign in as a user

Follow these steps to use the Azure CLI to sign in to Azure Databricks with a [user account](<../25_Administration/users/_index.md>).

1. Get your Azure subscription ID:

   - **Azure portal:** In your Azure Databricks workspace, click your username > **Azure Portal** > **Overview**. Copy the **Subscription ID**.
   - **Azure CLI:** Run the following command, replacing `adb-0000000000000000.0.azuredatabricks.net` with your workspace URL (without `https://`). The subscription ID appears after `/subscriptions/` in the output.

   ```bash
   az databricks workspace list --query "[?workspaceUrl==\`adb-0000000000000000.0.azuredatabricks.net\`].{id:id}" -o tsv

   # /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/my-rg/providers/Microsoft.Databricks/workspaces/my-ws
   ```

   If you see `The subscription of '<subscription-id>' doesn't exist in cloud 'AzureCloud'`, get your tenant ID by running `curl -v <per-workspace-URL>/aad/auth` (look for the ID in the `location` response) or see [Get subscription and tenant IDs](https://learn.microsoft.com/en-us/azure/azure-portal/get-subscription-tenant-id). Then sign in with: `az login -t <tenant-id>`
2. Sign in to Azure and follow the on-screen instructions:

   ```bash
   az login
   ```
3. Set the correct subscription:

   ```bash
   az account set -s <subscription-id>
   ```

## Sign in as a Microsoft Entra ID service principal

To sign in with a Microsoft Entra ID service principal, gather the following from your Microsoft Entra ID application:

- **Tenant ID:** Directory (tenant) ID
- **Client ID:** Application (client) ID
- **Client secret:** The secret value
- **Subscription ID:** Get this from Azure Portal (workspace **Overview** page) or through the CLI:

  ```bash
  az databricks workspace list --query "[?workspaceUrl==\`adb-0000000000000000.0.azuredatabricks.net\`].{id:id}" -o tsv

  # /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/my-rg/providers/Microsoft.Databricks/workspaces/my-ws
  ```

Use the values to sign in:

```bash
az login \
--service-principal \
-t <Tenant-ID> \
-u <Client-ID> \
-p <Client-secret>
```

Then set your subscription:

```bash
az account set -s <subscription-id>
```
