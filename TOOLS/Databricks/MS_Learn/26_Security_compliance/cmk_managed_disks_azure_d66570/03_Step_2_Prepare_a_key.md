---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_managed_disks_azure_d66570/03_Step_2_Prepare_a_key"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure customer-managed keys for Azure managed disks - Step 2: Prepare a key

[← Step 1: Create a Key Vault](<02_Step_1_Create_a_Key_Vault.md>) · [Step 4: Create or update a workspace →](<04_Step_4_Create_or_update_a_workspac.md>) · section 3/10 of [Configure customer-managed keys for Azure managed disks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn how to configure your own keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create a key or retrieve an existing key stored in Azure Key Vault using Azure portal, Azure CLI, Powershell, and optionally using ARM templates. This section provides procedures for Azure CLI and Powershell. For other ways, see the [Azure keys documentation](https://learn.microsoft.com/en-us/azure/key-vault/keys/).

### Use Azure CLI

You can either create a key or retrieve an existing key.

Create a key:

1. Run the following command:

   ```bash
   az keyvault key create \
   --name <key-name> \
   --vault-name <key-vault-name> \
   --protection software
   ```
2. Make note of the following values from the output:

   - Key vault name: The name of your Key Vault
   - Key name: The name of your key
   - Key version: The version of your key.
   - Key vault resource group: The resource group of your Key Vault
3. Get key info:

   ```bash
   az keyvault key show --vault-name <keyVaultName> --name <keyName>
   ```

   Copy the value of the `kid` field, which is your key ID.

   The full key ID usually has the form `https://<key-vault-name>.vault.azure.net/keys/<key-name>/<key-version>`. Azure Key Vault keys that are in a non-public cloud have a different form.

Retrieve an existing key:

1. Run the following command:

   ```bash
   az keyvault key show --name <key-name> --vault-name <key-vault-name>
   ```
2. Make note of the following details for your existing key:

   - Key vault name: The name of your Key Vault.
   - Key name: The name of your key.
   - Key version: The version of your key.
   - Key vault resource group: The resource group of your Key Vault.
3. Get key info:

   ```bash
   az keyvault key show --vault-name <keyVaultName> --name <keyName>
   ```

   Copy the value of the `kid` field, which is your key ID.

   The full key ID usually has the form `https://<key-vault-name>.vault.azure.net/keys/<key-name>/<key-version>`. Azure Key Vault keys that are in a non-public cloud have a different form.
4. Confirm that your existing key is enabled before proceeding by running `az keyvault key show --name <key name>` again. The output displays `"enabled": true`.

### Use Powershell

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

## Step 3: Stop all compute resources

Terminate all compute resources (clusters, pools, and SQL warehouses) in your workspace.
