---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_managed_disks_azure_d66570/02_Step_1_Create_a_Key_Vault"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure customer-managed keys for Azure managed disks - Step 1: Create a Key Vault

[← Requirements](<01_Requirements.md>) · [Step 2: Prepare a key →](<03_Step_2_Prepare_a_key.md>) · section 2/10 of [Configure customer-managed keys for Azure managed disks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn how to configure your own keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create a Key Vault in many ways including Azure portal, Azure CLI, Powershell, and optionally using ARM templates. The following sections provide procedures for using Azure CLI and Powershell. For other approaches, refer to the [Microsoft documentation](https://learn.microsoft.com/en-us/azure/key-vault/).

### Use Azure CLI

1. Create a Key Vault:

   ```bash
   az keyvault create --name <keyVaultName> --resource-group <resourceGroupName> --location <location> --sku <sku> --enable-purge-protection
   ```
2. Get the vault URI:

   ```bash
   az keyvault show --name <key-vault-name>
   ```

   Copy the `vaultUri` value from the response.

### Use Powershell

Create a new vault:

```powershell
$keyVault = New-AzKeyVault -Name <key-vault-name> -ResourceGroupName <resource-group-name> -Location <location> -Sku <sku> -EnablePurgeProtection
```

Get an existing Key Vault:

```powershell
$keyVault = Get-AzKeyVault -VaultName <key-vault-name>
```
