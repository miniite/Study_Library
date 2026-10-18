---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_dbfs_powershell"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-powershell"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure customer-managed keys for DBFS using PowerShell

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-powershell)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use PowerShell to configure your own encryption key to encrypt the DBFS storage account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-powershell](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature is available only in the [Premium plan](https://databricks.com/product/pricing/platform-addons).

You can use PowerShell to configure your own encryption key to encrypt the workspace storage account. This article describes how to configure your own key from Azure Key Vault vaults. For instructions on using a key from Azure Key Vault Managed HSM, see [Configure HSM customer-managed keys for DBFS using PowerShell](<cmk_hsm_dbfs_powershell.md>).

For more information about customer-managed keys for DBFS, see [Customer-managed keys for DBFS root](<customer_managed_keys_dbfs.md>).

## Install the Azure Databricks PowerShell module

1. [Install Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/install-az-ps).
2. [Install the Azure Databricks PowerShell module](https://www.powershellgallery.com/packages/Az.Databricks/0.1.1).

## Prepare a new or existing Azure Databricks workspace for encryption

Replace the placeholder values in brackets with your own values. The `<workspace-name>` is the resource name as displayed in the Azure portal.

Prepare encryption when you create a workspace:

```powershell
$workSpace = New-AzDatabricksWorkspace -Name <workspace-name> -Location <workspace-location> -ResourceGroupName <resource-group> -Sku premium -PrepareEncryption
```

Prepare an existing workspace for encryption:

```powershell
$workSpace = Update-AzDatabricksWorkspace -Name <workspace-name> -ResourceGroupName <resource-group> -PrepareEncryption
```

For more information about PowerShell cmdlets for Azure Databricks workspaces, see the [Az.Databricks reference](https://learn.microsoft.com/en-us/powershell/module/az.databricks).

## Create a new key vault

The Azure Key Vault that you use to store customer-managed keys for default (root) DBFS must have two key protection settings enabled, **Soft Delete** and **Purge Protection**.

Important

The key vault must be in the same Azure tenant as your Azure Databricks workspace.

In version 2.0.0 and later of the `Az.KeyVault` module, soft delete is enabled by default when you create a new key vault.

The following example creates a new key vault with the soft delete and purge protection properties enabled. Replace the placeholder values in brackets with your own values.

```powershell
$keyVault = New-AzKeyVault -Name <key-vault> `
     -ResourceGroupName <resource-group> `
     -Location <location> `
     -EnablePurgeProtection
```

To learn how to enable soft delete and purge protection on an existing key vault with PowerShell, see [Azure Key Vault recovery management with soft delete and purge protection](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-powershell).

### Grant your workspace storage account access to the key vault

Grant the Key Vault Crypto Service Encryption User role to the workspace storage account identity on your key vault:

```powershell
New-AzKeyVaultRoleAssignment -RoleDefinitionName "Key Vault Crypto Service Encryption User" -ObjectId $workspace.StorageAccountIdentity.PrincipalId
```

Note

If your key vault is using access policies instead of RBAC, use the following command:

```powershell
Set-AzKeyVaultAccessPolicy `
      -VaultName $keyVault.VaultName `
      -ObjectId $workspace.StorageAccountIdentity.PrincipalId `
      -PermissionsToKeys wrapkey,unwrapkey,get
```

## Create a new key

Create a new key in the key vault using the [Add-AzKeyVaultKey](https://learn.microsoft.com/en-us/powershell/module/az.keyvault/add-azkeyvaultkey) cmdlet. Replace the placeholder values in brackets with your own values.

```powershell
$key = Add-AzKeyVaultKey -VaultName $keyVault.VaultName -Name <key> -Destination 'Software'
```

DBFS root storage supports RSA and RSA-HSM keys of sizes 2048, 3072 and 4096. For more information about keys, see [About Key Vault keys](https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys).

## Configure DBFS encryption with customer-managed keys

Configure your Azure Databricks workspace to use the key you created in your Azure Key Vault. Replace the placeholder values in brackets with your own values.

```powershell
Update-AzDatabricksWorkspace -ResourceGroupName <resource-group> `
      -Name <workspace-name>
     -EncryptionKeySource Microsoft.Keyvault `
     -EncryptionKeyName $key.Name `
     -EncryptionKeyVersion $key.Version `
     -EncryptionKeyVaultUri $keyVault.VaultUri
```

## Disable customer-managed keys

When you disable customer-managed keys, your storage account is once again encrypted with Microsoft-managed keys.

Replace the placeholder values in brackets with your own values and use the variables defined in the previous steps.

```powershell
Update-AzDatabricksWorkspace -Name <workspace-name> -ResourceGroupName <resource-group> -EncryptionKeySource Default
```
