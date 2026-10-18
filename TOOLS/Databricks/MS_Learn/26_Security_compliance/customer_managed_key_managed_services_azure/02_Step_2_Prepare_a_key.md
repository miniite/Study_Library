---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/customer_managed_key_managed_services_azure/02_Step_2_Prepare_a_key"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable customer-managed keys for managed services - Step 2: Prepare a key

[← Requirements + Step 1: Set up a key vault](<01_Requirements_Step_1_Set_up_a_key_v.md>) · [Step 3: Add a key to a workspace →](<03_Step_3_Add_a_key_to_a_workspace.md>) · section 2/6 of [Enable customer-managed keys for managed services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to configure your own keys (customer-managed keys) for Azure Databricks managed services data in the control plane (notebooks, secrets, Databricks SQL queries, and Databricks SQL query history).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create a key or use an existing key. Use whatever tooling you prefer to use: Azure portal, Azure CLI, or other tooling.

### Use Azure CLI

Create a key under the key vault. The KeyType must be **RSA**.

To create the key in CLI, run this command:

```bash
az keyvault key create --name <key-name> \
                       --vault-name <key-vault-name> \
                       --protection software
```

Make note of the following values, which you can get from the key ID in the `kid` property in the response. You will use them in subsequent steps:

- Key vault URL: The beginning part of the key ID that includes the key vault name. It has the form `https://<key-vault-name>.vault.azure.net`.
- Key name: Name of your key.
- Key version: Version of the key.

The full key ID usually has the form `https://<key-vault-name>.vault.azure.net/keys/<key-name>/<key-version>`. Azure Key Vault keys that are in a non-public cloud have a different form.

To use an existing key instead of creating one, get and copy these values for your key so you can use them in the next steps. Check to confirm that your existing key is enabled before proceeding.

### Use Azure Powershell

1. You can either create a key or retrieve an existing key:

   - Create a key:

     ```powershell
     $key = Add-AzKeyVaultKey \
     -VaultName $keyVault.VaultName \
     -Name <key-name> \
     -Destination 'Software'
     ```
   - Retrieve an existing key:

     ```powershell
     $key = Get-AzKeyVaultKey \
     -VaultName $keyVault.VaultName \
     -Name <key-name>
     ```
2. Grant the Key Vault Crypto Service Encryption User role to your Azure Databricks workspace and your Azure Databricks storage account managed identity on the key vault:

   ```powershell
    $azureDatabricks = Get-AzureADServicePrincipal \
    -Filter "appId eq '2ff814a6-3304-4ab8-85cb-cd0e6f879c1d'"

    New-AzKeyVaultRoleAssignment -RoleDefinitionName "Key Vault Crypto Service Encryption User" -ObjectId $azureDatabricks.ObjectId

    New-AzKeyVaultRoleAssignment -RoleDefinitionName "Key Vault Crypto Service Encryption User" -ObjectId $managedService.ObjectId
   ```

Note

If your key vault is using access policies instead of RBAC, use the following command:

```powershell
$managedService = Get-AzureADServicePrincipal \
-Filter "appId eq '2ff814a6-3304-4ab8-85cb-cd0e6f879c1d'"

Set-AzKeyVaultAccessPolicy -VaultName $keyVault.VaultName \
-ObjectId $managedService.ObjectId \
-PermissionsToKeys wrapkey,unwrapkey,get
```
