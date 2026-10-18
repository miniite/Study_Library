---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_hsm_dbfs_powershell"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-hsm-dbfs-powershell"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure HSM customer-managed keys for DBFS using PowerShell

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-hsm-dbfs-powershell)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use PowerShell to configure your own encryption HSM key to encrypt the DBFS storage account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-hsm-dbfs-powershell](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-hsm-dbfs-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature is available only in the [Premium plan](https://databricks.com/product/pricing/platform-addons).

You can use PowerShell to configure your own encryption key to encrypt the workspace storage account. This article describes how to configure your own key from Azure Key Vault Managed HSM. For instructions on using a key from Azure Key Vault vaults, see [Configure customer-managed keys for DBFS using PowerShell](<cmk_dbfs_powershell.md>).

Important

The Key Vault must be in the same Azure tenant as your Azure Databricks workspace.

For more information about customer-managed keys for DBFS, see [Customer-managed keys for DBFS root](<customer_managed_keys_dbfs.md>).

## Install the Azure Databricks PowerShell module

1. [Install Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/install-az-ps).
2. [Install the Azure Databricks PowerShell module](https://www.powershellgallery.com/packages/Az.Databricks/0.1.1).

## Prepare a new or existing Azure Databricks workspace for encryption

Replace the placeholder values in brackets with your own values. The `<workspace-name>` is the resource name as displayed in the Azure portal.

Prepare encryption when you create a workspace:

```powershell
$workspace = New-AzDatabricksWorkspace -Name <workspace-name> -Location <workspace-location> -ResourceGroupName <resource-group> -Sku premium -PrepareEncryption
```

Prepare an existing workspace for encryption:

```powershell
$workspace = Update-AzDatabricksWorkspace -Name <workspace-name> -ResourceGroupName <resource-group> -PrepareEncryption
```

For more information about PowerShell cmdlets for Azure Databricks workspaces, see the [Az.Databricks reference](https://learn.microsoft.com/en-us/powershell/module/az.databricks).

## Create an Azure Key Vault Managed HSM and an HSM key

You can use an existing Azure Key Vault Managed HSM or create and activate a new one following [Quickstart: Provision and activate a Managed HSM using PowerShell](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/quick-create-powershell). The Azure Key Vault Managed HSM must have **Purge Protection** enabled.

To create an HSM key, follow [Create an HSM key](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/key-management).

## Configure the Managed HSM role assignment

Configure a role assignment for the Key Vault Managed HSM so that your Azure Databricks workspace has permission to access it. Replace the placeholder values in brackets with your own values.

```powershell
New-AzKeyVaultRoleAssignment -HsmName <hsm-name> `
    -RoleDefinitionName "Managed HSM Crypto Service Encryption User" `
    -ObjectId $workspace.StorageAccountIdentity.PrincipalId
```

## Configure DBFS encryption with customer-managed keys

Configure your Azure Databricks workspace to use the key you created in your Azure Key Vault. Replace the placeholder values in brackets with your own values.

```powershell
Update-AzDatabricksWorkspace -ResourceGroupName <resource-group> `
    -Name <workspace-name>
    -EncryptionKeySource Microsoft.Keyvault `
    -EncryptionKeyName <key-name> `
    -EncryptionKeyVersion <key-version> `
    -EncryptionKeyVaultUri <hsm-uri>
```

## Disable customer-managed keys

When you disable customer-managed keys, your storage account is once again encrypted with Microsoft-managed keys.

Replace the placeholder values in brackets with your own values and use the variables defined in the previous steps.

```powershell
Update-AzDatabricksWorkspace -Name <workspace-name> -ResourceGroupName <resource-group> -EncryptionKeySource Default
```
