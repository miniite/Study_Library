---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_powershell_login"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-powershell-login"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Azure PowerShell

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-powershell-login)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up authentication for Azure Databricks by using Azure PowerShell.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-powershell-login](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-powershell-login); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to use [Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/install-azure-powershell) to sign in to Azure Databricks with either a user account or a Microsoft Entra ID service principal.

## Sign in as a user

To sign in with a [user account](<../25_Administration/users/_index.md>), run the [Connect-AzAccount](https://learn.microsoft.com/en-us/powershell/module/az.accounts/connect-azaccount) cmdlet and follow the on-screen instructions:

```bash
Connect-AzAccount
```

Note

If PowerShell doesn't recognize `Connect-AzAccount`, install it by running `Install-Module -Name Az -Repository PSGallery -Force`.

Verify your subscription by running:

```bash
Get-AzContext | Select-Object -ExpandProperty Subscription
```

To get the correct subscription ID:

- **Azure portal:** Click your username > **Azure Portal** > **Overview**. Copy the **Subscription ID**.
- **Account console:** Click your username > **Manage Account** > **Workspaces**, search for your workspace, and note the **Subscription** field.

Switch subscriptions if needed:

```bash
Set-AzContext -Name "<subscription-name>"
# Or
Set-AzContext -Subscription <subscription-id>
```

If you see `The subscription of '<subscription-id>' doesn't exist in cloud 'AzureCloud'`, get your tenant ID by running `curl -v <per-workspace-URL>/aad/auth`. Look for the ID in the `location` response header. See [Get subscription and tenant IDs](https://learn.microsoft.com/en-us/azure/azure-portal/get-subscription-tenant-id). Then reconnect:

```bash
Connect-AzAccount -Tenant <tenant-id> | Format-Table
```

## Sign in as a Microsoft Entra ID service principal

Important

Databricks recommends using [Azure Databricks managed service principals](<../25_Administration/service_principals.md>) for most use cases. Only use Microsoft Entra ID managed service principals when you need to access Azure resources, as they require additional Microsoft Entra ID permissions.

To sign in with a Microsoft Entra ID service principal, gather the following from your Microsoft Entra ID application:

- **Tenant ID:** Directory (tenant) ID
- **Client ID:** Application (client) ID
- **Client secret:** The secret value

Sign in by running the following commands one at a time:

```bash
$SecurePassword = ConvertTo-SecureString -String "<Client-secret>" -AsPlainText -Force
$TenantId = "<Tenant-ID>"
$ApplicationId = "<Client-ID>"
$Credential = New-Object -TypeName System.Management.Automation.PSCredential -ArgumentList $ApplicationId, $SecurePassword
Connect-AzAccount -ServicePrincipal -TenantId $TenantId -Credential $Credential
```

Note

If PowerShell doesn't recognize `Connect-AzAccount`, install it by running `Install-Module -Name Az -Repository PSGallery -Force`.

Verify your subscription and switch if needed by following the steps in [Sign in as a user](#sign-in-user).
