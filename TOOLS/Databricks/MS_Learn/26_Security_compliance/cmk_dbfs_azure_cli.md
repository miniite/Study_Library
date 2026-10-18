---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_dbfs_azure_cli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-azure-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure customer-managed keys for DBFS using the Azure CLI

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-azure-cli)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Azure CLI to configure your own encryption key to encrypt the DBFS storage account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-azure-cli](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-azure-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature is available only in the [Premium plan](https://databricks.com/product/pricing/platform-addons).

You can use the Azure CLI to configure your own encryption key to encrypt the workspace storage account. This article describes how to configure your own key from Azure Key Vault vaults. For instructions on using a key from Azure Key Vault Managed HSM, see [Configure HSM customer-managed keys for DBFS using the Azure CLI](<cmk_hsm_dbfs_azure_cli.md>).

For more information about customer-managed keys for DBFS, see [Customer-managed keys for DBFS root](<customer_managed_keys_dbfs.md>).

## Install the Azure Databricks CLI extension

1. [Install the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli).
2. Install the Azure Databricks CLI extension.

   ```bash
   az extension add --name databricks
   ```

## Prepare a new or existing Azure Databricks workspace for encryption

Replace the placeholder values in brackets with your own values. The `<workspace-name>` is the resource name as displayed in the Azure portal.

```bash
az login
az account set --subscription <subscription-id>
```

Prepare for encryption during workspace creation:

```bash
az databricks workspace create --name <workspace-name> --location <workspace-location> --resource-group <resource-group> --sku premium --prepare-encryption
```

Prepare an existing workspace for encryption:

```bash
az databricks workspace update --name <workspace-name> --resource-group <resource-group> --prepare-encryption
```

Note the `principalId` field in the `storageAccountIdentity` section of the command output. You will provide it as the managed identity value when you configure your Key Vault.

For more information about Azure CLI commands for Azure Databricks workspaces, see the [az databricks workspace command reference](https://learn.microsoft.com/en-us/cli/azure/ext/databricks/databricks/workspace).

## Create a new Key Vault

The Key Vault that you use to store customer-managed keys for DBFS root must have two key protection settings enabled, **Soft Delete** and **Purge Protection**. To create a new Key Vault with these settings enabled, run the following commands.

Important

The Key Vault must be in the same Azure tenant as your Azure Databricks workspace.

Replace the placeholder values in brackets with your own values.

```bash
az keyvault create \
        --name <key-vault> \
        --resource-group <resource-group> \
        --location <region> \
        --enable-soft-delete \
        --enable-purge-protection
```

For more information about enabling Soft Delete and Purge Protection using the Azure CLI, see [How to use Key Vault soft-delete with CLI](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-cli).

### Grant your workspace storage account access to the key vault

Grant the Key Vault Crypto Service Encryption User role to the workspace storage account identity on your key vault:

```bash
az keyvault role assignment create \
                        --role "Key Vault Crypto Service Encryption User"  \
                        --assignee <workspace-storage-account-identity-principal-id>
```

Note

If your key vault uses access policies instead of RBAC, use the following command:

```bash
az keyvault set-policy \
        --name <key-vault> \
        --resource-group <resource-group> \
        --object-id <workspace-storage-account-identity-principal-id>  \
        --key-permissions get unwrapKey wrapKey
```

## Create a new key

Create a key in the Key Vault using the [az keyvault key create](https://learn.microsoft.com/en-us/cli/azure/keyvault/key) command.

Replace the placeholder values in brackets with your own values.

```bash
az keyvault key create \
       --name <key> \
       --vault-name <key-vault>
```

DBFS root storage supports RSA and RSA-HSM keys of sizes 2048, 3072 and 4096. For more information about keys, see [About Key Vault keys](https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys).

## Configure DBFS encryption with customer-managed keys

Configure your Azure Databricks workspace to use the key you created in your Azure Key Vault.

Replace the placeholder values in brackets with your own values.

```bash
key_vault_uri=$(az keyvault show \
 --name <key-vault> \
 --resource-group <resource-group> \
 --query properties.vaultUri \
--output tsv)
```

```bash
key_version=$(az keyvault key list-versions \
 --name <key> \ --vault-name <key-vault> \
 --query [-1].kid \
--output tsv | cut -d '/' -f 6)
```

```bash
az databricks workspace update --name <workspace-name> --resource-group <resource-group> --key-source Microsoft.KeyVault --key-name <key> --key-vault $key_vault_uri --key-version $key_version
```

## Disable customer-managed keys

When you disable customer-managed keys, your storage account is once again encrypted with Microsoft-managed keys.

Replace the placeholder values in brackets with your own values and use the variables defined in the previous steps.

```bash
az databricks workspace update --name <workspace-name> --resource-group <resource-group> --key-source Default
```
